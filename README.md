# auction

# Auction Platform MVP - Technical Blueprint

**Target Users:** Farmers (Sellers) and Buyers  
**Tech Stack:** Next.js 16, Supabase (Postgres + Storage + Auth), TypeScript, Socket.io, Stripe  
**Goal:** Validate core auction concept with minimal, secure, functional platform

---

## 1. High-Level Architecture

### Architecture Diagram (Textual)

\`\`\`
┌─────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                         │
│  Next.js App (Vercel) - SSR/SSG + Client Components         │
│  - Auth Pages  - Dashboards  - Auction Pages                │
└──────────────┬──────────────────────────────┬───────────────┘
               │                              │
               │ HTTP/REST                    │ WebSocket
               │                              │
┌──────────────▼──────────────┐    ┌─────────▼──────────────┐
│   Next.js API Routes        │    │  Socket.io Server      │
│   (Vercel Serverless)       │    │  (Railway/Render)      │
│   - Auth verification       │    │  - Real-time bids      │
│   - CRUD operations         │    │  - Notifications       │
│   - Stripe webhooks         │    │  - Auction updates     │
└──────────────┬──────────────┘    └─────────┬──────────────┘
               │                              │
               │                              │
┌──────────────▼──────────────────────────────▼───────────────┐
│                    SUPABASE LAYER                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐      │
│  │  Postgres DB │  │   Storage    │  │     Auth     │      │
│  │  - Tables    │  │  - Images    │  │  - Sessions  │      │
│  │  - RLS       │  │  - Files     │  │  - Users     │      │
│  └──────────────┘  └──────────────┘  └──────────────┘      │
└──────────────────────────────────────────────────────────────┘
               │
               │
┌──────────────▼──────────────┐
│      STRIPE API             │
│  - Payment Intents          │
│  - Connect (Payouts)        │
│  - Webhooks                 │
└─────────────────────────────┘
\`\`\`

### Key Data Flows

**1. Create Auction Flow:**
\`\`\`
Farmer → Next.js UI → Upload images to Supabase Storage → 
Create auction record in Postgres → Redirect to auction page
\`\`\`

**2. Place Bid Flow:**
\`\`\`
Buyer → Next.js API (POST /api/bids) → 
Atomic DB transaction (lock, validate, insert) → 
Emit Socket.io event "bid:placed" → 
All connected clients receive update → UI updates
\`\`\`

**3. Auction Close Flow:**
\`\`\`
Cron job (every minute) → Check expired auctions → 
Mark as ended → Determine winner → 
Create Stripe PaymentIntent → 
Emit "auction:ended" event → 
Send notifications (email + in-app) → 
Schedule payout after 24h hold
\`\`\`

**4. Payment Flow:**
\`\`\`
Auction ends → Create PaymentIntent for winner → 
Winner completes payment → Stripe webhook confirms → 
Update payment status → After 24h hold → 
Transfer to farmer's Stripe Connect account → 
Update payout status
\`\`\`

---

## 2. Supabase / Postgres Schema

### Core Tables

\`\`\`sql
-- Enable UUID extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- User roles enum
CREATE TYPE user_role AS ENUM ('farmer', 'buyer', 'admin');

-- Auction status enum
CREATE TYPE auction_status AS ENUM ('draft', 'active', 'ended', 'cancelled');

-- Bid status enum
CREATE TYPE bid_status AS ENUM ('active', 'outbid', 'won', 'lost');

-- Payment status enum
CREATE TYPE payment_status AS ENUM ('pending', 'authorized', 'captured', 'failed', 'refunded');

-- Payout status enum
CREATE TYPE payout_status AS ENUM ('pending', 'processing', 'completed', 'failed');

-- ============================================
-- USERS & PROFILES
-- ============================================

-- Extends Supabase auth.users
CREATE TABLE profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  role user_role NOT NULL DEFAULT 'buyer',
  full_name TEXT NOT NULL,
  phone TEXT,
  location TEXT,
  avatar_url TEXT,
  stripe_customer_id TEXT, -- For buyers
  stripe_connect_account_id TEXT, -- For farmers
  stripe_onboarding_complete BOOLEAN DEFAULT FALSE,
  email_verified BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_profiles_role ON profiles(role);
CREATE INDEX idx_profiles_stripe_customer ON profiles(stripe_customer_id);
CREATE INDEX idx_profiles_stripe_connect ON profiles(stripe_connect_account_id);

-- ============================================
-- CATEGORIES & LOCATIONS
-- ============================================

CREATE TABLE categories (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name TEXT NOT NULL UNIQUE,
  slug TEXT NOT NULL UNIQUE,
  description TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE locations (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name TEXT NOT NULL,
  state TEXT NOT NULL,
  country TEXT NOT NULL DEFAULT 'USA',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_locations_state ON locations(state);

-- ============================================
-- AUCTIONS
-- ============================================

CREATE TABLE auctions (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  farmer_id UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  category_id UUID REFERENCES categories(id),
  location_id UUID REFERENCES locations(id),
  
  title TEXT NOT NULL,
  description TEXT NOT NULL,
  
  -- Pricing
  starting_price DECIMAL(10, 2) NOT NULL CHECK (starting_price >= 0),
  reserve_price DECIMAL(10, 2) CHECK (reserve_price >= starting_price),
  current_price DECIMAL(10, 2) NOT NULL DEFAULT 0,
  min_bid_increment DECIMAL(10, 2) NOT NULL DEFAULT 5.00,
  
  -- Timing
  start_time TIMESTAMPTZ NOT NULL,
  end_time TIMESTAMPTZ NOT NULL CHECK (end_time > start_time),
  
  -- Status
  status auction_status NOT NULL DEFAULT 'draft',
  
  -- Metadata
  quantity DECIMAL(10, 2), -- e.g., 100 bushels, 50 lbs
  unit TEXT, -- e.g., 'bushels', 'lbs', 'tons'
  
  -- Images (array of URLs)
  images TEXT[] DEFAULT '{}',
  
  -- Winner tracking
  winner_id UUID REFERENCES profiles(id),
  winning_bid_id UUID,
  
  -- Counts
  bid_count INTEGER DEFAULT 0,
  view_count INTEGER DEFAULT 0,
  
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_auctions_farmer ON auctions(farmer_id);
CREATE INDEX idx_auctions_status ON auctions(status);
CREATE INDEX idx_auctions_end_time ON auctions(end_time);
CREATE INDEX idx_auctions_category ON auctions(category_id);
CREATE INDEX idx_auctions_location ON auctions(location_id);
CREATE INDEX idx_auctions_active ON auctions(status, end_time) WHERE status = 'active';

-- ============================================
-- BIDS
-- ============================================

CREATE TABLE bids (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  auction_id UUID NOT NULL REFERENCES auctions(id) ON DELETE CASCADE,
  bidder_id UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  
  amount DECIMAL(10, 2) NOT NULL CHECK (amount > 0),
  status bid_status NOT NULL DEFAULT 'active',
  
  -- For optimistic locking / race condition detection
  previous_highest_bid_id UUID REFERENCES bids(id),
  
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_bids_auction ON bids(auction_id, created_at DESC);
CREATE INDEX idx_bids_bidder ON bids(bidder_id, created_at DESC);
CREATE INDEX idx_bids_auction_amount ON bids(auction_id, amount DESC);

-- ============================================
-- NOTIFICATIONS
-- ============================================

CREATE TYPE notification_type AS ENUM (
  'bid_placed',
  'outbid',
  'auction_won',
  'auction_lost',
  'auction_ended',
  'payment_required',
  'payment_received',
  'payout_processed'
);

CREATE TABLE notifications (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID NOT NULL REFERENCES profiles(id) ON DELETE CASCADE,
  type notification_type NOT NULL,
  
  title TEXT NOT NULL,
  message TEXT NOT NULL,
  
  -- Related entities
  auction_id UUID REFERENCES auctions(id) ON DELETE CASCADE,
  bid_id UUID REFERENCES bids(id) ON DELETE SET NULL,
  
  read BOOLEAN DEFAULT FALSE,
  
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_notifications_user ON notifications(user_id, created_at DESC);
CREATE INDEX idx_notifications_unread ON notifications(user_id, read) WHERE read = FALSE;

-- ============================================
-- PAYMENTS
-- ============================================

CREATE TABLE payments (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  auction_id UUID NOT NULL REFERENCES auctions(id),
  buyer_id UUID NOT NULL REFERENCES profiles(id),
  farmer_id UUID NOT NULL REFERENCES profiles(id),
  
  amount DECIMAL(10, 2) NOT NULL CHECK (amount > 0),
  platform_fee DECIMAL(10, 2) NOT NULL DEFAULT 0,
  farmer_amount DECIMAL(10, 2) NOT NULL,
  
  status payment_status NOT NULL DEFAULT 'pending',
  
  -- Stripe IDs
  stripe_payment_intent_id TEXT UNIQUE,
  stripe_charge_id TEXT,
  
  -- Metadata
  payment_method TEXT,
  error_message TEXT,
  
  paid_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_payments_auction ON payments(auction_id);
CREATE INDEX idx_payments_buyer ON payments(buyer_id);
CREATE INDEX idx_payments_farmer ON payments(farmer_id);
CREATE INDEX idx_payments_status ON payments(status);
CREATE INDEX idx_payments_stripe_intent ON payments(stripe_payment_intent_id);

-- ============================================
-- PAYOUTS
-- ============================================

CREATE TABLE payouts (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  payment_id UUID NOT NULL REFERENCES payments(id),
  farmer_id UUID NOT NULL REFERENCES profiles(id),
  
  amount DECIMAL(10, 2) NOT NULL CHECK (amount > 0),
  status payout_status NOT NULL DEFAULT 'pending',
  
  -- Stripe IDs
  stripe_transfer_id TEXT UNIQUE,
  stripe_connect_account_id TEXT NOT NULL,
  
  -- Timing
  scheduled_for TIMESTAMPTZ NOT NULL, -- 24h after payment
  processed_at TIMESTAMPTZ,
  
  error_message TEXT,
  
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_payouts_payment ON payouts(payment_id);
CREATE INDEX idx_payouts_farmer ON payouts(farmer_id);
CREATE INDEX idx_payouts_status ON payouts(status);
CREATE INDEX idx_payouts_scheduled ON payouts(scheduled_for) WHERE status = 'pending';

-- ============================================
-- FUNCTIONS & TRIGGERS
-- ============================================

-- Update updated_at timestamp
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER update_profiles_updated_at BEFORE UPDATE ON profiles
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_auctions_updated_at BEFORE UPDATE ON auctions
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_payments_updated_at BEFORE UPDATE ON payments
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_payouts_updated_at BEFORE UPDATE ON payouts
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
\`\`\`

### Sample Data Migration

\`\`\`sql
-- Insert sample categories
INSERT INTO categories (name, slug, description) VALUES
  ('Grains', 'grains', 'Wheat, corn, barley, oats'),
  ('Vegetables', 'vegetables', 'Fresh produce'),
  ('Fruits', 'fruits', 'Seasonal fruits'),
  ('Livestock', 'livestock', 'Cattle, pigs, poultry'),
  ('Dairy', 'dairy', 'Milk, cheese, butter');

-- Insert sample locations
INSERT INTO locations (name, state, country) VALUES
  ('Des Moines', 'Iowa', 'USA'),
  ('Lincoln', 'Nebraska', 'USA'),
  ('Topeka', 'Kansas', 'USA'),
  ('Springfield', 'Illinois', 'USA');
\`\`\`

---

## 3. TypeScript Types & Interfaces

\`\`\`typescript
// types/database.ts

export type UserRole = 'farmer' | 'buyer' | 'admin';
export type AuctionStatus = 'draft' | 'active' | 'ended' | 'cancelled';
export type BidStatus = 'active' | 'outbid' | 'won' | 'lost';
export type PaymentStatus = 'pending' | 'authorized' | 'captured' | 'failed' | 'refunded';
export type PayoutStatus = 'pending' | 'processing' | 'completed' | 'failed';
export type NotificationType = 
  | 'bid_placed'
  | 'outbid'
  | 'auction_won'
  | 'auction_lost'
  | 'auction_ended'
  | 'payment_required'
  | 'payment_received'
  | 'payout_processed';

export interface Profile {
  id: string;
  role: UserRole;
  full_name: string;
  phone?: string;
  location?: string;
  avatar_url?: string;
  stripe_customer_id?: string;
  stripe_connect_account_id?: string;
  stripe_onboarding_complete: boolean;
  email_verified: boolean;
  created_at: string;
  updated_at: string;
}

export interface Category {
  id: string;
  name: string;
  slug: string;
  description?: string;
  created_at: string;
}

export interface Location {
  id: string;
  name: string;
  state: string;
  country: string;
  created_at: string;
}

export interface Auction {
  id: string;
  farmer_id: string;
  category_id?: string;
  location_id?: string;
  title: string;
  description: string;
  starting_price: number;
  reserve_price?: number;
  current_price: number;
  min_bid_increment: number;
  start_time: string;
  end_time: string;
  status: AuctionStatus;
  quantity?: number;
  unit?: string;
  images: string[];
  winner_id?: string;
  winning_bid_id?: string;
  bid_count: number;
  view_count: number;
  created_at: string;
  updated_at: string;
  
  // Joined data (optional)
  farmer?: Profile;
  category?: Category;
  location?: Location;
  winner?: Profile;
}

export interface Bid {
  id: string;
  auction_id: string;
  bidder_id: string;
  amount: number;
  status: BidStatus;
  previous_highest_bid_id?: string;
  created_at: string;
  
  // Joined data (optional)
  bidder?: Profile;
  auction?: Auction;
}

export interface Notification {
  id: string;
  user_id: string;
  type: NotificationType;
  title: string;
  message: string;
  auction_id?: string;
  bid_id?: string;
  read: boolean;
  created_at: string;
  
  // Joined data (optional)
  auction?: Auction;
}

export interface Payment {
  id: string;
  auction_id: string;
  buyer_id: string;
  farmer_id: string;
  amount: number;
  platform_fee: number;
  farmer_amount: number;
  status: PaymentStatus;
  stripe_payment_intent_id?: string;
  stripe_charge_id?: string;
  payment_method?: string;
  error_message?: string;
  paid_at?: string;
  created_at: string;
  updated_at: string;
}

export interface Payout {
  id: string;
  payment_id: string;
  farmer_id: string;
  amount: number;
  status: PayoutStatus;
  stripe_transfer_id?: string;
  stripe_connect_account_id: string;
  scheduled_for: string;
  processed_at?: string;
  error_message?: string;
  created_at: string;
  updated_at: string;
}

// API Request/Response types
export interface CreateAuctionRequest {
  title: string;
  description: string;
  category_id?: string;
  location_id?: string;
  starting_price: number;
  reserve_price?: number;
  min_bid_increment: number;
  start_time: string;
  end_time: string;
  quantity?: number;
  unit?: string;
  images: string[];
}

export interface PlaceBidRequest {
  auction_id: string;
  amount: number;
}

export interface PlaceBidResponse {
  success: boolean;
  bid?: Bid;
  error?: string;
  current_price: number;
}

export interface AuctionFilters {
  category?: string;
  location?: string;
  status?: AuctionStatus;
  min_price?: number;
  max_price?: number;
  search?: string;
  sort?: 'ending_soon' | 'newly_listed' | 'price_low' | 'price_high';
  page?: number;
  limit?: number;
}
\`\`\`

---

## 4. Next.js App Structure (App Router)

### Recommended File Structure

\`\`\`
auction-platform/
├── app/
│   ├── (auth)/
│   │   ├── login/
│   │   │   └── page.tsx              # Login page
│   │   ├── signup/
│   │   │   └── page.tsx              # Signup with role selection
│   │   ├── verify-email/
│   │   │   └── page.tsx              # Email verification
│   │   └── layout.tsx                # Auth layout (centered, no nav)
│   │
│   ├── (dashboard)/
│   │   ├── farmer/
│   │   │   ├── page.tsx              # Farmer dashboard
│   │   │   ├── auctions/
│   │   │   │   ├── page.tsx          # My auctions list
│   │   │   │   ├── new/
│   │   │   │   │   └── page.tsx      # Create auction
│   │   │   │   └── [id]/
│   │   │   │       ├── page.tsx      # View my auction
│   │   │   │       └── edit/
│   │   │   │           └── page.tsx  # Edit auction
│   │   │   ├── earnings/
│   │   │   │   └── page.tsx          # Earnings & payouts
│   │   │   └── settings/
│   │   │       └── page.tsx          # Stripe Connect onboarding
│   │   │
│   │   ├── buyer/
│   │   │   ├── page.tsx              # Buyer dashboard
│   │   │   ├── bids/
│   │   │   │   └── page.tsx          # My bids & watchlist
│   │   │   ├── won/
│   │   │   │   └── page.tsx          # Won auctions
│   │   │   └── settings/
│   │   │       └── page.tsx          # Payment methods
│   │   │
│   │   └── layout.tsx                # Dashboard layout (with nav)
│   │
│   ├── auctions/
│   │   ├── page.tsx                  # Browse all auctions (public)
│   │   └── [id]/
│   │       └── page.tsx              # Auction detail with bidding
│   │
│   ├── api/
│   │   ├── auth/
│   │   │   └── callback/
│   │   │       └── route.ts          # Supabase auth callback
│   │   │
│   │   ├── auctions/
│   │   │   ├── route.ts              # GET (list), POST (create)
│   │   │   └── [id]/
│   │   │       └── route.ts          # GET, PATCH, DELETE
│   │   │
│   │   ├── bids/
│   │   │   ├── route.ts              # POST (place bid)
│   │   │   └── [id]/
│   │   │       └── route.ts          # GET bid details
│   │   │
│   │   ├── notifications/
│   │   │   ├── route.ts              # GET (list), PATCH (mark read)
│   │   │   └── unread-count/
│   │   │       └── route.ts          # GET unread count
│   │   │
│   │   ├── payments/
│   │   │   ├── create-intent/
│   │   │   │   └── route.ts          # POST create payment intent
│   │   │   └── confirm/
│   │   │       └── route.ts          # POST confirm payment
│   │   │
│   │   ├── stripe/
│   │   │   ├── webhook/
│   │   │   │   └── route.ts          # POST Stripe webhooks
│   │   │   ├── connect/
│   │   │   │   ├── onboard/
│   │   │   │   │   └── route.ts      # POST create Connect account
│   │   │   │   └── status/
│   │   │   │       └── route.ts      # GET Connect status
│   │   │
│   │   └── upload/
│   │       └── route.ts              # POST get signed upload URL
│   │
│   ├── layout.tsx                    # Root layout
│   ├── page.tsx                      # Homepage
│   └── globals.css                   # Global styles
│
├── components/
│   ├── auctions/
│   │   ├── auction-card.tsx          # Auction preview card
│   │   ├── auction-form.tsx          # Create/edit form
│   │   ├── auction-grid.tsx          # Grid of auctions
│   │   ├── bid-form.tsx              # Bidding interface
│   │   ├── bid-history.tsx           # List of bids
│   │   └── auction-filters.tsx       # Filter sidebar
│   │
│   ├── dashboard/
│   │   ├── stats-card.tsx            # Dashboard stat cards
│   │   ├── recent-activity.tsx       # Activity feed
│   │   └── earnings-chart.tsx        # Earnings visualization
│   │
│   ├── notifications/
│   │   ├── notification-bell.tsx     # Bell icon with badge
│   │   ├── notification-list.tsx     # Dropdown list
│   │   └── notification-item.tsx     # Single notification
│   │
│   ├── payments/
│   │   ├── payment-form.tsx          # Stripe payment form
│   │   └── connect-onboarding.tsx    # Stripe Connect flow
│   │
│   ├── ui/                           # shadcn/ui components
│   │   ├── button.tsx
│   │   ├── card.tsx
│   │   ├── input.tsx
│   │   ├── badge.tsx
│   │   └── ...
│   │
│   └── layout/
│       ├── header.tsx                # Main navigation
│       ├── footer.tsx                # Footer
│       └── sidebar.tsx               # Dashboard sidebar
│
├── lib/
│   ├── supabase/
│   │   ├── client.ts                 # Browser client
│   │   ├── server.ts                 # Server client
│   │   └── middleware.ts             # Auth middleware
│   │
│   ├── stripe/
│   │   ├── client.ts                 # Stripe client setup
│   │   └── helpers.ts                # Stripe utilities
│   │
│   ├── socket/
│   │   └── client.ts                 # Socket.io client
│   │
│   └── utils.ts                      # Utility functions
│
├── hooks/
│   ├── use-auction.ts                # Auction data hook
│   ├── use-bids.ts                   # Bids data hook
│   ├── use-notifications.ts          # Notifications hook
│   └── use-socket.ts                 # Socket.io hook
│
├── types/
│   ├── database.ts                   # Database types (from section 3)
│   └── socket.ts                     # Socket event types
│
├── middleware.ts                     # Next.js middleware (auth)
├── next.config.js
├── package.json
└── tsconfig.json
\`\`\`

### Key Page Skeletons

**app/(auth)/signup/page.tsx:**
- Role selection (Farmer/Buyer)
- Email, password, full name, phone
- Location selection
- Submit → Create Supabase auth user + profile record

**app/(dashboard)/farmer/page.tsx:**
- Stats: Active auctions, total bids, pending payouts
- Recent activity feed
- Quick actions: Create auction, view earnings
- List of active auctions with current bid

**app/(dashboard)/farmer/auctions/new/page.tsx:**
- Multi-step form: Basic info → Pricing → Images → Review
- Image upload to Supabase Storage
- Date/time pickers for start/end
- Submit → Create auction (draft or active)

**app/auctions/[id]/page.tsx:**
- Auction details (title, description, images, farmer info)
- Current price, bid count, time remaining (live countdown)
- Bid history (real-time updates)
- Bid form (for buyers only)
- Reserve price indicator (met/not met)

**app/(dashboard)/buyer/page.tsx:**
- Stats: Active bids, won auctions, total spent
- Watchlist of auctions
- Notifications feed
- Quick actions: Browse auctions, view won items

**app/auctions/page.tsx:**
- Filter sidebar (category, location, price range)
- Search bar
- Sort options (ending soon, newly listed, price)
- Grid of auction cards
- Pagination

---

## 5. API Design

### Authentication Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/auth/signup` | None | Create user account + profile |
| POST | `/api/auth/login` | None | Login (handled by Supabase client) |
| GET | `/api/auth/callback` | None | OAuth callback handler |
| POST | `/api/auth/logout` | User | Logout |
| GET | `/api/auth/session` | User | Get current session |

**POST /api/auth/signup:**
\`\`\`typescript
// Request
{
  email: string;
  password: string;
  full_name: string;
  role: 'farmer' | 'buyer';
  phone?: string;
  location?: string;
}

// Response
{
  success: boolean;
  user?: { id: string; email: string };
  error?: string;
}

// Logic:
// 1. Validate input
// 2. Create Supabase auth user
// 3. Create profile record with role
// 4. Send verification email
// 5. Return user data
\`\`\`

### Auction Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/auctions` | None | List auctions (with filters) |
| POST | `/api/auctions` | Farmer | Create auction |
| GET | `/api/auctions/[id]` | None | Get auction details |
| PATCH | `/api/auctions/[id]` | Farmer (owner) | Update auction |
| DELETE | `/api/auctions/[id]` | Farmer (owner) | Delete/cancel auction |

**GET /api/auctions:**
\`\`\`typescript
// Query params: category, location, status, min_price, max_price, search, sort, page, limit

// Response
{
  auctions: Auction[];
  total: number;
  page: number;
  limit: number;
}

// Logic:
// 1. Parse query params
// 2. Build Supabase query with filters
// 3. Join farmer, category, location
// 4. Apply pagination
// 5. Return results
\`\`\`

**POST /api/auctions:**
\`\`\`typescript
// Request: CreateAuctionRequest (see types)

// Response
{
  success: boolean;
  auction?: Auction;
  error?: string;
}

// Logic:
// 1. Verify user is farmer
// 2. Validate all fields (prices, dates, images)
// 3. Check start_time < end_time
// 4. Insert auction record
// 5. Return created auction
\`\`\`

**PATCH /api/auctions/[id]:**
\`\`\`typescript
// Request: Partial<CreateAuctionRequest>

// Response
{
  success: boolean;
  auction?: Auction;
  error?: string;
}

// Logic:
// 1. Verify user owns auction
// 2. Check auction is not active (or only allow certain fields)
// 3. Validate changes
// 4. Update auction
// 5. Return updated auction
\`\`\`

### Bid Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/bids` | Buyer | Place bid (atomic) |
| GET | `/api/bids` | User | Get user's bids |
| GET | `/api/auctions/[id]/bids` | None | Get auction bids |

**POST /api/bids:**
\`\`\`typescript
// Request
{
  auction_id: string;
  amount: number;
}

// Response: PlaceBidResponse

// Logic (CRITICAL - see section 7 for full transaction):
// 1. Verify user is buyer
// 2. Begin transaction
// 3. Lock auction row (SELECT FOR UPDATE)
// 4. Validate:
//    - Auction is active
//    - Auction hasn't ended
//    - Amount >= current_price + min_bid_increment
//    - User is not auction owner
//    - User is not current highest bidder
// 5. Insert bid record
// 6. Update auction current_price, bid_count
// 7. Mark previous highest bid as 'outbid'
// 8. Commit transaction
// 9. Emit Socket.io event "bid:placed"
// 10. Create notifications (outbid, new bid)
// 11. Return success
\`\`\`

### Notification Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/api/notifications` | User | List user notifications |
| PATCH | `/api/notifications` | User | Mark as read (bulk) |
| GET | `/api/notifications/unread-count` | User | Get unread count |

### Payment Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/payments/create-intent` | Buyer | Create PaymentIntent for won auction |
| POST | `/api/payments/confirm` | Buyer | Confirm payment completed |
| POST | `/api/stripe/webhook` | None (Stripe) | Handle Stripe webhooks |

**POST /api/payments/create-intent:**
\`\`\`typescript
// Request
{
  auction_id: string;
}

// Response
{
  success: boolean;
  client_secret?: string;
  error?: string;
}

// Logic:
// 1. Verify user won the auction
// 2. Check payment doesn't already exist
// 3. Calculate platform fee (e.g., 5%)
// 4. Create Stripe PaymentIntent
// 5. Create payment record (status: pending)
// 6. Return client_secret for Stripe Elements
\`\`\`

**POST /api/stripe/webhook:**
\`\`\`typescript
// Handles events:
// - payment_intent.succeeded
// - payment_intent.payment_failed
// - transfer.created
// - transfer.failed

// Logic:
// 1. Verify Stripe signature
// 2. Parse event type
// 3. Update payment/payout status
// 4. Create notifications
// 5. Return 200 OK
\`\`\`

### Stripe Connect Endpoints

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/stripe/connect/onboard` | Farmer | Create Connect account + onboarding link |
| GET | `/api/stripe/connect/status` | Farmer | Check onboarding status |

### Upload Endpoint

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/api/upload` | User | Get signed upload URL for Supabase Storage |

\`\`\`typescript
// Request
{
  filename: string;
  content_type: string;
}

// Response
{
  upload_url: string;
  public_url: string;
}

// Logic:
// 1. Verify user is authenticated
// 2. Generate unique filename
// 3. Create signed upload URL (Supabase Storage)
// 4. Return URLs
\`\`\`

---

## 6. Real-Time Design (Socket.io)

### Architecture

**Socket.io Server (Separate Node.js Service on Railway/Render):**

\`\`\`typescript
// socket-server/index.ts

import express from 'express';
import { createServer } from 'http';
import { Server } from 'socket.io';
import { createClient } from '@supabase/supabase-js';

const app = express();
const httpServer = createServer(app);
const io = new Server(httpServer, {
  cors: {
    origin: process.env.NEXT_PUBLIC_APP_URL,
    credentials: true
  }
});

const supabase = createClient(
  process.env.SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_KEY!
);

// Middleware: Authenticate socket connections
io.use(async (socket, next) => {
  const token = socket.handshake.auth.token;
  if (!token) return next(new Error('Authentication required'));
  
  const { data: { user }, error } = await supabase.auth.getUser(token);
  if (error || !user) return next(new Error('Invalid token'));
  
  socket.data.userId = user.id;
  next();
});

io.on('connection', (socket) => {
  console.log('User connected:', socket.data.userId);
  
  // Join user's personal room for notifications
  socket.join(`user:${socket.data.userId}`);
  
  // Subscribe to specific auction
  socket.on('auction:subscribe', (auctionId: string) => {
    socket.join(`auction:${auctionId}`);
    console.log(`User ${socket.data.userId} subscribed to auction ${auctionId}`);
  });
  
  // Unsubscribe from auction
  socket.on('auction:unsubscribe', (auctionId: string) => {
    socket.leave(`auction:${auctionId}`);
  });
  
  socket.on('disconnect', () => {
    console.log('User disconnected:', socket.data.userId);
  });
});

// Export io for use in other modules
export { io };

httpServer.listen(process.env.PORT || 3001);
\`\`\`

### Socket Events

**Client → Server:**
- `auction:subscribe` - Join auction room for updates
- `auction:unsubscribe` - Leave auction room

**Server → Client:**
- `bid:placed` - New bid on subscribed auction
- `auction:ended` - Auction has ended
- `auction:updated` - Auction details changed
- `notification:new` - New notification for user
- `user:outbid` - User was outbid

### Event Payloads

\`\`\`typescript
// types/socket.ts

export interface BidPlacedEvent {
  auction_id: string;
  bid: Bid;
  current_price: number;
  bid_count: number;
}

export interface AuctionEndedEvent {
  auction_id: string;
  winner_id?: string;
  final_price: number;
}

export interface AuctionUpdatedEvent {
  auction_id: string;
  updates: Partial<Auction>;
}

export interface NotificationEvent {
  notification: Notification;
}

export interface UserOutbidEvent {
  auction_id: string;
  new_highest_bid: number;
  your_bid: number;
}
\`\`\`

### Emitting Events from Next.js API

\`\`\`typescript
// lib/socket/emit.ts

import { io } from 'socket.io-client';

// Connect to Socket.io server
const socket = io(process.env.SOCKET_SERVER_URL!, {
  auth: {
    token: process.env.SOCKET_SERVER_SECRET // Server-to-server auth
  }
});

export async function emitBidPlaced(data: BidPlacedEvent) {
  socket.emit('server:bid:placed', data);
}

export async function emitAuctionEnded(data: AuctionEndedEvent) {
  socket.emit('server:auction:ended', data);
}

export async function emitNotification(userId: string, notification: Notification) {
  socket.emit('server:notification', { userId, notification });
}
\`\`\`

**Socket Server Handler:**
\`\`\`typescript
// socket-server/index.ts (continued)

// Server-to-server events (from Next.js API)
io.on('connection', (socket) => {
  
  socket.on('server:bid:placed', (data: BidPlacedEvent) => {
    // Broadcast to all users watching this auction
    io.to(`auction:${data.auction_id}`).emit('bid:placed', data);
  });
  
  socket.on('server:auction:ended', (data: AuctionEndedEvent) => {
    io.to(`auction:${data.auction_id}`).emit('auction:ended', data);
  });
  
  socket.on('server:notification', ({ userId, notification }) => {
    io.to(`user:${userId}`).emit('notification:new', { notification });
  });
});
\`\`\`

### Client-Side Hook

\`\`\`typescript
// hooks/use-socket.ts

import { useEffect, useState } from 'react';
import { io, Socket } from 'socket.io-client';
import { useAuth } from './use-auth';

export function useSocket() {
  const [socket, setSocket] = useState<Socket | null>(null);
  const { session } = useAuth();
  
  useEffect(() => {
    if (!session?.access_token) return;
    
    const socketInstance = io(process.env.NEXT_PUBLIC_SOCKET_URL!, {
      auth: { token: session.access_token }
    });
    
    socketInstance.on('connect', () => {
      console.log('Socket connected');
    });
    
    setSocket(socketInstance);
    
    return () => {
      socketInstance.disconnect();
    };
  }, [session]);
  
  return socket;
}

// hooks/use-auction-updates.ts

import { useEffect, useState } from 'react';
import { useSocket } from './use-socket';
import { BidPlacedEvent, AuctionEndedEvent } from '@/types/socket';

export function useAuctionUpdates(auctionId: string) {
  const socket = useSocket();
  const [currentPrice, setCurrentPrice] = useState<number>(0);
  const [bidCount, setBidCount] = useState<number>(0);
  const [ended, setEnded] = useState(false);
  
  useEffect(() => {
    if (!socket) return;
    
    socket.emit('auction:subscribe', auctionId);
    
    socket.on('bid:placed', (data: BidPlacedEvent) => {
      if (data.auction_id === auctionId) {
        setCurrentPrice(data.current_price);
        setBidCount(data.bid_count);
      }
    });
    
    socket.on('auction:ended', (data: AuctionEndedEvent) => {
      if (data.auction_id === auctionId) {
        setEnded(true);
      }
    });
    
    return () => {
      socket.emit('auction:unsubscribe', auctionId);
      socket.off('bid:placed');
      socket.off('auction:ended');
    };
  }, [socket, auctionId]);
  
  return { currentPrice, bidCount, ended };
}
\`\`\`

### Fallback Strategy

**Polling for Missed Events:**
- Client tracks last received event timestamp
- On reconnect, fetch missed bids via REST API
- Compare local state with server state
- Update UI if discrepancies found

\`\`\`typescript
// In auction detail page
useEffect(() => {
  const interval = setInterval(async () => {
    // Fallback: poll every 10 seconds if socket disconnected
    if (!socket?.connected) {
      const response = await fetch(`/api/auctions/${auctionId}`);
      const data = await response.json();
      setCurrentPrice(data.current_price);
      setBidCount(data.bid_count);
    }
  }, 10000);
  
  return () => clearInterval(interval);
}, [socket, auctionId]);
\`\`\`

---

## 7. Concurrency & Data Integrity for Bidding

### Critical Requirements

1. **Atomicity:** Bid placement must be all-or-nothing
2. **Isolation:** Concurrent bids must not interfere
3. **Validation:** Enforce min increment, reserve price, timing
4. **Consistency:** Auction current_price always matches highest bid

### Transaction Pattern (PostgreSQL)

\`\`\`typescript
// app/api/bids/route.ts

import { createServerClient } from '@/lib/supabase/server';
import { NextRequest, NextResponse } from 'next/server';

export async function POST(request: NextRequest) {
  const supabase = createServerClient();
  
  // 1. Authenticate user
  const { data: { user }, error: authError } = await supabase.auth.getUser();
  if (authError || !user) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }
  
  // 2. Verify user is a buyer
  const { data: profile } = await supabase
    .from('profiles')
    .select('role')
    .eq('id', user.id)
    .single();
  
  if (profile?.role !== 'buyer') {
    return NextResponse.json({ error: 'Only buyers can bid' }, { status: 403 });
  }
  
  // 3. Parse request
  const { auction_id, amount } = await request.json();
  
  // 4. Execute atomic bid transaction
  try {
    const result = await placeBidTransaction(supabase, {
      auction_id,
      bidder_id: user.id,
      amount
    });
    
    return NextResponse.json(result);
  } catch (error: any) {
    return NextResponse.json(
      { error: error.message },
      { status: 400 }
    );
  }
}

async function placeBidTransaction(
  supabase: any,
  params: { auction_id: string; bidder_id: string; amount: number }
) {
  const { auction_id, bidder_id, amount } = params;
  
  // Use Supabase RPC for transaction (or direct Postgres client)
  const { data, error } = await supabase.rpc('place_bid_atomic', {
    p_auction_id: auction_id,
    p_bidder_id: bidder_id,
    p_amount: amount
  });
  
  if (error) throw new Error(error.message);
  return data;
}
\`\`\`

### PostgreSQL Function (Atomic Bid Placement)

\`\`\`sql
-- Create function for atomic bid placement
CREATE OR REPLACE FUNCTION place_bid_atomic(
  p_auction_id UUID,
  p_bidder_id UUID,
  p_amount DECIMAL(10, 2)
)
RETURNS JSON
LANGUAGE plpgsql
AS $$
DECLARE
  v_auction RECORD;
  v_highest_bid RECORD;
  v_new_bid_id UUID;
  v_result JSON;
BEGIN
  -- 1. Lock auction row for update (prevents concurrent modifications)
  SELECT * INTO v_auction
  FROM auctions
  WHERE id = p_auction_id
  FOR UPDATE;
  
  -- 2. Validate auction exists
  IF NOT FOUND THEN
    RAISE EXCEPTION 'Auction not found';
  END IF;
  
  -- 3. Validate auction is active
  IF v_auction.status != 'active' THEN
    RAISE EXCEPTION 'Auction is not active';
  END IF;
  
  -- 4. Validate auction hasn't ended
  IF v_auction.end_time <= NOW() THEN
    RAISE EXCEPTION 'Auction has ended';
  END IF;
  
  -- 5. Validate bidder is not the farmer
  IF v_auction.farmer_id = p_bidder_id THEN
    RAISE EXCEPTION 'Cannot bid on your own auction';
  END IF;
  
  -- 6. Get current highest bid
  SELECT * INTO v_highest_bid
  FROM bids
  WHERE auction_id = p_auction_id
  ORDER BY amount DESC
  LIMIT 1;
  
  -- 7. Validate bidder is not current highest bidder
  IF v_highest_bid.bidder_id = p_bidder_id THEN
    RAISE EXCEPTION 'You are already the highest bidder';
  END IF;
  
  -- 8. Validate bid amount meets minimum increment
  IF p_amount < v_auction.current_price + v_auction.min_bid_increment THEN
    RAISE EXCEPTION 'Bid must be at least % (current price + minimum increment)',
      v_auction.current_price + v_auction.min_bid_increment;
  END IF;
  
  -- 9. Insert new bid
  INSERT INTO bids (auction_id, bidder_id, amount, status, previous_highest_bid_id)
  VALUES (p_auction_id, p_bidder_id, p_amount, 'active', v_highest_bid.id)
  RETURNING id INTO v_new_bid_id;
  
  -- 10. Update previous highest bid status
  IF v_highest_bid.id IS NOT NULL THEN
    UPDATE bids
    SET status = 'outbid'
    WHERE id = v_highest_bid.id;
  END IF;
  
  -- 11. Update auction current price and bid count
  UPDATE auctions
  SET 
    current_price = p_amount,
    bid_count = bid_count + 1,
    updated_at = NOW()
  WHERE id = p_auction_id;
  
  -- 12. Create notification for outbid user
  IF v_highest_bid.bidder_id IS NOT NULL THEN
    INSERT INTO notifications (user_id, type, title, message, auction_id, bid_id)
    VALUES (
      v_highest_bid.bidder_id,
      'outbid',
      'You have been outbid',
      'Someone placed a higher bid on ' || v_auction.title,
      p_auction_id,
      v_new_bid_id
    );
  END IF;
  
  -- 13. Create notification for farmer
  INSERT INTO notifications (user_id, type, title, message, auction_id, bid_id)
  VALUES (
    v_auction.farmer_id,
    'bid_placed',
    'New bid on your auction',
    'New bid of $' || p_amount || ' on ' || v_auction.title,
    p_auction_id,
    v_new_bid_id
  );
  
  -- 14. Return success result
  v_result := json_build_object(
    'success', true,
    'bid_id', v_new_bid_id,
    'current_price', p_amount,
    'bid_count', v_auction.bid_count + 1
  );
  
  RETURN v_result;
  
EXCEPTION
  WHEN OTHERS THEN
    -- Rollback happens automatically
    RAISE;
END;
$$;
\`\`\`

### After Transaction: Emit Events

\`\`\`typescript
// After successful bid transaction
if (result.success) {
  // Emit Socket.io event
  await emitBidPlaced({
    auction_id,
    bid: {
      id: result.bid_id,
      auction_id,
      bidder_id,
      amount,
      status: 'active',
      created_at: new Date().toISOString()
    },
    current_price: result.current_price,
    bid_count: result.bid_count
  });
  
  // Optionally: Send push notification, email, etc.
}
\`\`\`

### Key Concurrency Protections

1. **SELECT FOR UPDATE:** Locks auction row, preventing concurrent modifications
2. **Transaction isolation:** All validations and updates are atomic
3. **Optimistic locking:** Store previous_highest_bid_id to detect races
4. **Validation order:** Check all conditions before any writes
5. **Single commit point:** All changes succeed or fail together

---

## 8. Auction Lifecycle & End-of-Auction Processing

### Scheduling Options

**Option 1: Cron Job (Recommended for MVP)**
- Use Vercel Cron Jobs (free tier: 1 per day, paid: unlimited)
- Run every minute: `* * * * *`
- Pros: Simple, built-in, no extra infrastructure
- Cons: Limited to 1-minute granularity

**Option 2: Supabase Edge Function with pg_cron**
- Use Supabase's built-in cron
- Pros: Runs in Supabase environment, direct DB access
- Cons: Requires Supabase Pro plan

**Option 3: Separate Worker Service**
- Node.js service on Railway/Render
- Pros: Full control, can run more frequently
- Cons: Extra infrastructure to manage

**MVP Choice: Vercel Cron Job**

### Implementation

\`\`\`typescript
// app/api/cron/close-auctions/route.ts

import { createServerClient } from '@/lib/supabase/server';
import { NextRequest, NextResponse } from 'next/server';

export async function GET(request: NextRequest) {
  // Verify cron secret (security)
  const authHeader = request.headers.get('authorization');
  if (authHeader !== `Bearer ${process.env.CRON_SECRET}`) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }
  
  const supabase = createServerClient();
  
  try {
    // 1. Find all active auctions that have ended
    const { data: expiredAuctions, error } = await supabase
      .from('auctions')
      .select('*, bids(*, bidder:profiles(*))')
      .eq('status', 'active')
      .lte('end_time', new Date().toISOString())
      .order('end_time', { ascending: true });
    
    if (error) throw error;
    
    const results = [];
    
    // 2. Process each expired auction
    for (const auction of expiredAuctions || []) {
      try {
        const result = await closeAuction(supabase, auction);
        results.push(result);
      } catch (err: any) {
        console.error(`Failed to close auction ${auction.id}:`, err);
        results.push({ auction_id: auction.id, error: err.message });
      }
    }
    
    return NextResponse.json({
      success: true,
      processed: results.length,
      results
    });
  } catch (error: any) {
    console.error('Cron job error:', error);
    return NextResponse.json(
      { error: error.message },
      { status: 500 }
    );
  }
}

async function closeAuction(supabase: any, auction: any) {
  // 1. Get highest bid
  const { data: highestBid } = await supabase
    .from('bids')
    .select('*, bidder:profiles(*)')
    .eq('auction_id', auction.id)
    .order('amount', { ascending: false })
    .limit(1)
    .single();
  
  // 2. Check if reserve price met
  const reserveMet = !auction.reserve_price || 
    (highestBid && highestBid.amount >= auction.reserve_price);
  
  // 3. Update auction status
  const updateData: any = {
    status: 'ended',
    updated_at: new Date().toISOString()
  };
  
  if (reserveMet && highestBid) {
    updateData.winner_id = highestBid.bidder_id;
    updateData.winning_bid_id = highestBid.id;
    
    // Update winning bid status
    await supabase
      .from('bids')
      .update({ status: 'won' })
      .eq('id', highestBid.id);
    
    // Update losing bids
    await supabase
      .from('bids')
      .update({ status: 'lost' })
      .eq('auction_id', auction.id)
      .neq('id', highestBid.id);
  } else {
    // No winner (reserve not met or no bids)
    await supabase
      .from('bids')
      .update({ status: 'lost' })
      .eq('auction_id', auction.id);
  }
  
  await supabase
    .from('auctions')
    .update(updateData)
    .eq('id', auction.id);
  
  // 4. Create payment if there's a winner
  if (reserveMet && highestBid) {
    await createPaymentForWinner(supabase, auction, highestBid);
  }
  
  // 5. Send notifications
  await sendAuctionEndedNotifications(supabase, auction, highestBid, reserveMet);
  
  // 6. Emit Socket.io event
  await emitAuctionEnded({
    auction_id: auction.id,
    winner_id: highestBid?.bidder_id,
    final_price: highestBid?.amount || 0
  });
  
  return {
    auction_id: auction.id,
    winner_id: highestBid?.bidder_id,
    final_price: highestBid?.amount,
    reserve_met: reserveMet
  };
}

async function createPaymentForWinner(
  supabase: any,
  auction: any,
  winningBid: any
) {
  const platformFeePercent = 0.05; // 5%
  const amount = winningBid.amount;
  const platformFee = amount * platformFeePercent;
  const farmerAmount = amount - platformFee;
  
  // Create payment record
  const { data: payment, error } = await supabase
    .from('payments')
    .insert({
      auction_id: auction.id,
      buyer_id: winningBid.bidder_id,
      farmer_id: auction.farmer_id,
      amount,
      platform_fee: platformFee,
      farmer_amount: farmerAmount,
      status: 'pending'
    })
    .select()
    .single();
  
  if (error) throw error;
  
  // Create notification for winner to pay
  await supabase
    .from('notifications')
    .insert({
      user_id: winningBid.bidder_id,
      type: 'payment_required',
      title: 'Payment Required',
      message: `You won "${auction.title}"! Please complete payment of $${amount}.`,
      auction_id: auction.id
    });
  
  return payment;
}

async function sendAuctionEndedNotifications(
  supabase: any,
  auction: any,
  winningBid: any,
  reserveMet: boolean
) {
  // Notify farmer
  await supabase
    .from('notifications')
    .insert({
      user_id: auction.farmer_id,
      type: 'auction_ended',
      title: 'Auction Ended',
      message: reserveMet && winningBid
        ? `Your auction "${auction.title}" sold for $${winningBid.amount}!`
        : `Your auction "${auction.title}" ended without meeting reserve price.`,
      auction_id: auction.id
    });
  
  // Notify winner
  if (reserveMet && winningBid) {
    await supabase
      .from('notifications')
      .insert({
        user_id: winningBid.bidder_id,
        type: 'auction_won',
        title: 'You Won!',
        message: `Congratulations! You won "${auction.title}" for $${winningBid.amount}.`,
        auction_id: auction.id
      });
  }
  
  // Notify all other bidders they lost
  const { data: otherBidders } = await supabase
    .from('bids')
    .select('bidder_id')
    .eq('auction_id', auction.id)
    .neq('id', winningBid?.id || '');
  
  const uniqueBidders = [...new Set(otherBidders?.map(b => b.bidder_id) || [])];
  
  for (const bidderId of uniqueBidders) {
    await supabase
      .from('notifications')
      .insert({
        user_id: bidderId,
        type: 'auction_lost',
        title: 'Auction Ended',
        message: `The auction for "${auction.title}" has ended. You were outbid.`,
        auction_id: auction.id
      });
  }
}
\`\`\`

### Vercel Cron Configuration

\`\`\`json
// vercel.json
{
  "crons": [
    {
      "path": "/api/cron/close-auctions",
      "schedule": "* * * * *"
    },
    {
      "path": "/api/cron/process-payouts",
      "schedule": "*/5 * * * *"
    }
  ]
}
\`\`\`

### Failure Handling

1. **Idempotency:** Check if auction already processed before closing
2. **Retry logic:** If payment creation fails, mark for retry
3. **Dead letter queue:** Log failed closures for manual review
4. **Monitoring:** Alert on repeated failures

\`\`\`typescript
// Add to auction table
ALTER TABLE auctions ADD COLUMN close_attempted_at TIMESTAMPTZ;
ALTER TABLE auctions ADD COLUMN close_error TEXT;

// In closeAuction function, wrap in try-catch:
try {
  // ... closing logic ...
} catch (error) {
  await supabase
    .from('auctions')
    .update({
      close_attempted_at: new Date().toISOString(),
      close_error: error.message
    })
    .eq('id', auction.id);
  
  throw error; // Re-throw for logging
}
\`\`\`

---

## 9. Payments & Payouts (Stripe Integration)

### Stripe Setup (MVP Recommendation)

**Use Stripe Connect Express Accounts:**
- Faster onboarding for farmers
- Stripe handles KYC/compliance
- Platform collects payment, transfers to farmer
- 5% platform fee + Stripe fees

**Alternative:** Stripe Connect Custom (more control, more complexity)

### Flow Diagram

\`\`\`
1. Auction Ends → Winner Determined
2. Create Payment Record (status: pending)
3. Winner receives notification to pay
4. Winner clicks "Pay Now" → Redirect to payment page
5. Create Stripe PaymentIntent (amount = winning bid)
6. Winner completes payment (Stripe Elements)
7. Stripe webhook: payment_intent.succeeded
8. Update payment status → captured
9. Create payout record (scheduled_for = now + 24h)
10. After 24h, cron job processes payout
11. Create Stripe Transfer to farmer's Connect account
12. Stripe webhook: transfer.created
13. Update payout status → completed
14. Notify farmer of payout
\`\`\`

### Stripe Connect Onboarding

\`\`\`typescript
// app/api/stripe/connect/onboard/route.ts

import Stripe from 'stripe';
import { createServerClient } from '@/lib/supabase/server';
import { NextRequest, NextResponse } from 'next/server';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2024-11-20.acacia'
});

export async function POST(request: NextRequest) {
  const supabase = createServerClient();
  
  const { data: { user } } = await supabase.auth.getUser();
  if (!user) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }
  
  const { data: profile } = await supabase
    .from('profiles')
    .select('*')
    .eq('id', user.id)
    .single();
  
  if (profile?.role !== 'farmer') {
    return NextResponse.json({ error: 'Only farmers can onboard' }, { status: 403 });
  }
  
  try {
    let accountId = profile.stripe_connect_account_id;
    
    // Create Connect account if doesn't exist
    if (!accountId) {
      const account = await stripe.accounts.create({
        type: 'express',
        email: user.email,
        capabilities: {
          transfers: { requested: true }
        },
        business_type: 'individual',
        metadata: {
          user_id: user.id
        }
      });
      
      accountId = account.id;
      
      // Save to profile
      await supabase
        .from('profiles')
        .update({ stripe_connect_account_id: accountId })
        .eq('id', user.id);
    }
    
    // Create account link for onboarding
    const accountLink = await stripe.accountLinks.create({
      account: accountId,
      refresh_url: `${process.env.NEXT_PUBLIC_APP_URL}/farmer/settings?refresh=true`,
      return_url: `${process.env.NEXT_PUBLIC_APP_URL}/farmer/settings?success=true`,
      type: 'account_onboarding'
    });
    
    return NextResponse.json({ url: accountLink.url });
  } catch (error: any) {
    return NextResponse.json({ error: error.message }, { status: 500 });
  }
}
\`\`\`

### Payment Intent Creation

\`\`\`typescript
// app/api/payments/create-intent/route.ts

import Stripe from 'stripe';
import { createServerClient } from '@/lib/supabase/server';
import { NextRequest, NextResponse } from 'next/server';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2024-11-20.acacia'
});

export async function POST(request: NextRequest) {
  const supabase = createServerClient();
  
  const { data: { user } } = await supabase.auth.getUser();
  if (!user) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }
  
  const { auction_id } = await request.json();
  
  // Verify user won the auction
  const { data: auction } = await supabase
    .from('auctions')
    .select('*')
    .eq('id', auction_id)
    .eq('winner_id', user.id)
    .eq('status', 'ended')
    .single();
  
  if (!auction) {
    return NextResponse.json({ error: 'Auction not found or not won' }, { status: 404 });
  }
  
  // Check if payment already exists
  const { data: existingPayment } = await supabase
    .from('payments')
    .select('*')
    .eq('auction_id', auction_id)
    .single();
  
  if (existingPayment?.stripe_payment_intent_id) {
    // Return existing intent
    const intent = await stripe.paymentIntents.retrieve(
      existingPayment.stripe_payment_intent_id
    );
    return NextResponse.json({ client_secret: intent.client_secret });
  }
  
  // Get or create Stripe customer
  const { data: profile } = await supabase
    .from('profiles')
    .select('*')
    .eq('id', user.id)
    .single();
  
  let customerId = profile?.stripe_customer_id;
  
  if (!customerId) {
    const customer = await stripe.customers.create({
      email: user.email,
      metadata: { user_id: user.id }
    });
    customerId = customer.id;
    
    await supabase
      .from('profiles')
      .update({ stripe_customer_id: customerId })
      .eq('id', user.id);
  }
  
  // Calculate amounts
  const amount = auction.current_price;
  const platformFeePercent = 0.05;
  const platformFee = amount * platformFeePercent;
  const farmerAmount = amount - platformFee;
  
  // Create PaymentIntent
  const paymentIntent = await stripe.paymentIntents.create({
    amount: Math.round(amount * 100), // Convert to cents
    currency: 'usd',
    customer: customerId,
    metadata: {
      auction_id: auction.id,
      buyer_id: user.id,
      farmer_id: auction.farmer_id
    },
    automatic_payment_methods: {
      enabled: true
    }
  });
  
  // Create or update payment record
  if (existingPayment) {
    await supabase
      .from('payments')
      .update({
        stripe_payment_intent_id: paymentIntent.id,
        status: 'pending'
      })
      .eq('id', existingPayment.id);
  } else {
    await supabase
      .from('payments')
      .insert({
        auction_id: auction.id,
        buyer_id: user.id,
        farmer_id: auction.farmer_id,
        amount,
        platform_fee: platformFee,
        farmer_amount: farmerAmount,
        status: 'pending',
        stripe_payment_intent_id: paymentIntent.id
      });
  }
  
  return NextResponse.json({ client_secret: paymentIntent.client_secret });
}
\`\`\`

### Stripe Webhook Handler

\`\`\`typescript
// app/api/stripe/webhook/route.ts

import Stripe from 'stripe';
import { createServerClient } from '@/lib/supabase/server';
import { NextRequest, NextResponse } from 'next/server';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2024-11-20.acacia'
});

export async function POST(request: NextRequest) {
  const body = await request.text();
  const signature = request.headers.get('stripe-signature')!;
  
  let event: Stripe.Event;
  
  try {
    event = stripe.webhooks.constructEvent(
      body,
      signature,
      process.env.STRIPE_WEBHOOK_SECRET!
    );
  } catch (err: any) {
    return NextResponse.json({ error: err.message }, { status: 400 });
  }
  
  const supabase = createServerClient();
  
  switch (event.type) {
    case 'payment_intent.succeeded':
      await handlePaymentSucceeded(supabase, event.data.object as Stripe.PaymentIntent);
      break;
    
    case 'payment_intent.payment_failed':
      await handlePaymentFailed(supabase, event.data.object as Stripe.PaymentIntent);
      break;
    
    case 'transfer.created':
      await handleTransferCreated(supabase, event.data.object as Stripe.Transfer);
      break;
    
    case 'transfer.failed':
      await handleTransferFailed(supabase, event.data.object as Stripe.Transfer);
      break;
  }
  
  return NextResponse.json({ received: true });
}

async function handlePaymentSucceeded(supabase: any, paymentIntent: Stripe.PaymentIntent) {
  const { data: payment } = await supabase
    .from('payments')
    .update({
      status: 'captured',
      stripe_charge_id: paymentIntent.latest_charge,
      paid_at: new Date().toISOString()
    })
    .eq('stripe_payment_intent_id', paymentIntent.id)
    .select()
    .single();
  
  if (!payment) return;
  
  // Create payout record (scheduled for 24h from now)
  const scheduledFor = new Date();
  scheduledFor.setHours(scheduledFor.getHours() + 24);
  
  const { data: farmer } = await supabase
    .from('profiles')
    .select('stripe_connect_account_id')
    .eq('id', payment.farmer_id)
    .single();
  
  await supabase
    .from('payouts')
    .insert({
      payment_id: payment.id,
      farmer_id: payment.farmer_id,
      amount: payment.farmer_amount,
      status: 'pending',
      stripe_connect_account_id: farmer.stripe_connect_account_id,
      scheduled_for: scheduledFor.toISOString()
    });
  
  // Notify buyer
  await supabase
    .from('notifications')
    .insert({
      user_id: payment.buyer_id,
      type: 'payment_received',
      title: 'Payment Successful',
      message: 'Your payment has been processed successfully.',
      auction_id: payment.auction_id
    });
  
  // Notify farmer
  await supabase
    .from('notifications')
    .insert({
      user_id: payment.farmer_id,
      type: 'payment_received',
      title: 'Payment Received',
      message: `Payment of $${payment.amount} received. Payout will be processed in 24 hours.`,
      auction_id: payment.auction_id
    });
}

async function handlePaymentFailed(supabase: any, paymentIntent: Stripe.PaymentIntent) {
  await supabase
    .from('payments')
    .update({
      status: 'failed',
      error_message: paymentIntent.last_payment_error?.message
    })
    .eq('stripe_payment_intent_id', paymentIntent.id);
}

async function handleTransferCreated(supabase: any, transfer: Stripe.Transfer) {
  await supabase
    .from('payouts')
    .update({
      status: 'completed',
      stripe_transfer_id: transfer.id,
      processed_at: new Date().toISOString()
    })
    .eq('stripe_connect_account_id', transfer.destination);
}

async function handleTransferFailed(supabase: any, transfer: Stripe.Transfer) {
  await supabase
    .from('payouts')
    .update({
      status: 'failed',
      error_message: transfer.failure_message
    })
    .eq('stripe_connect_account_id', transfer.destination);
}
\`\`\`

### Payout Processing (Cron Job)

\`\`\`typescript
// app/api/cron/process-payouts/route.ts

import Stripe from 'stripe';
import { createServerClient } from '@/lib/supabase/server';
import { NextRequest, NextResponse } from 'next/server';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2024-11-20.acacia'
});

export async function GET(request: NextRequest) {
  const authHeader = request.headers.get('authorization');
  if (authHeader !== `Bearer ${process.env.CRON_SECRET}`) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }
  
  const supabase = createServerClient();
  
  // Find pending payouts scheduled for now or earlier
  const { data: pendingPayouts } = await supabase
    .from('payouts')
    .select('*')
    .eq('status', 'pending')
    .lte('scheduled_for', new Date().toISOString());
  
  const results = [];
  
  for (const payout of pendingPayouts || []) {
    try {
      // Create Stripe transfer
      const transfer = await stripe.transfers.create({
        amount: Math.round(payout.amount * 100),
        currency: 'usd',
        destination: payout.stripe_connect_account_id,
        metadata: {
          payout_id: payout.id,
          farmer_id: payout.farmer_id
        }
      });
      
      // Update payout status
      await supabase
        .from('payouts')
        .update({
          status: 'processing',
          stripe_transfer_id: transfer.id
        })
        .eq('id', payout.id);
      
      // Notify farmer
      await supabase
        .from('notifications')
        .insert({
          user_id: payout.farmer_id,
          type: 'payout_processed',
          title: 'Payout Processed',
          message: `Payout of $${payout.amount} has been sent to your account.`
        });
      
      results.push({ payout_id: payout.id, success: true });
    } catch (error: any) {
      await supabase
        .from('payouts')
        .update({
          status: 'failed',
          error_message: error.message
        })
        .eq('id', payout.id);
      
      results.push({ payout_id: payout.id, error: error.message });
    }
  }
  
  return NextResponse.json({ processed: results.length, results });
}
\`\`\`

### Required Database Fields

**profiles:**
- `stripe_customer_id` (buyers)
- `stripe_connect_account_id` (farmers)
- `stripe_onboarding_complete` (farmers)

**payments:**
- `stripe_payment_intent_id`
- `stripe_charge_id`

**payouts:**
- `stripe_transfer_id`
- `stripe_connect_account_id`

### Security & Compliance

1. **KYC:** Handled by Stripe Connect onboarding
2. **PCI Compliance:** Stripe handles card data, never touches your server
3. **Webhook verification:** Always verify Stripe signature
4. **Idempotency:** Use Stripe's idempotency keys for retries
5. **Refunds:** Implement refund flow for disputes (post-MVP)

---

## 10. Notifications (Email + In-App)

### Notification Events

| Event | Trigger | Recipients | Channels |
|-------|---------|------------|----------|
| `bid_placed` | New bid on auction | Farmer (auction owner) | In-app, Email |
| `outbid` | User's bid is outbid | Previous highest bidder | In-app, Email, Socket |
| `auction_won` | User wins auction | Winner | In-app, Email |
| `auction_lost` | User loses auction | All other bidders | In-app |
| `auction_ended` | Auction closes | Farmer | In-app, Email |
| `payment_required` | Winner needs to pay | Winner | In-app, Email |
| `payment_received` | Payment successful | Buyer, Farmer | In-app, Email |
| `payout_processed` | Payout sent to farmer | Farmer | In-app, Email |

### In-App Notifications

Already covered in database schema (notifications table).

**Real-time delivery via Socket.io:**
\`\`\`typescript
// When creating notification in DB
await supabase.from('notifications').insert(notification);

// Emit to user's Socket.io room
await emitNotification(userId, notification);
\`\`\`

### Email Notifications

**Option 1: Supabase Auth SMTP (Simple)**
- Use Supabase's built-in email templates
- Limited customization
- Good for MVP

**Option 2: SendGrid (Recommended)**
- Full control over templates
- Better deliverability
- Analytics

**Implementation with SendGrid:**

\`\`\`typescript
// lib/email/sendgrid.ts

import sgMail from '@sendgrid/mail';

sgMail.setApiKey(process.env.SENDGRID_API_KEY!);

export async function sendEmail(params: {
  to: string;
  subject: string;
  html: string;
  text?: string;
}) {
  try {
    await sgMail.send({
      to: params.to,
      from: process.env.SENDGRID_FROM_EMAIL!,
      subject: params.subject,
      html: params.html,
      text: params.text || params.html.replace(/<[^>]*>/g, '')
    });
  } catch (error) {
    console.error('Email send error:', error);
    throw error;
  }
}

// Email templates
export const emailTemplates = {
  outbid: (data: { userName: string; auctionTitle: string; newBid: number; auctionUrl: string }) => ({
    subject: `You've been outbid on ${data.auctionTitle}`,
    html: `
      <h2>You've been outbid!</h2>
      <p>Hi ${data.userName},</p>
      <p>Someone placed a higher bid of <strong>$${data.newBid}</strong> on "${data.auctionTitle}".</p>
      <p><a href="${data.auctionUrl}">Place a new bid</a></p>
    `
  }),
  
  auctionWon: (data: { userName: string; auctionTitle: string; finalPrice: number; paymentUrl: string }) => ({
    subject: `Congratulations! You won ${data.auctionTitle}`,
    html: `
      <h2>You won the auction!</h2>
      <p>Hi ${data.userName},</p>
      <p>Congratulations! You won "${data.auctionTitle}" for <strong>$${data.finalPrice}</strong>.</p>
      <p><a href="${data.paymentUrl}">Complete payment now</a></p>
    `
  }),
  
  paymentReceived: (data: { userName: string; amount: number }) => ({
    subject: 'Payment received',
    html: `
      <h2>Payment Successful</h2>
      <p>Hi ${data.userName},</p>
      <p>Your payment of <strong>$${data.amount}</strong> has been processed successfully.</p>
    `
  })
};
\`\`\`

**Usage in notification creation:**

\`\`\`typescript
// After creating in-app notification
const { data: user } = await supabase
  .from('profiles')
  .select('full_name')
  .eq('id', userId)
  .single();

const { data: userAuth } = await supabase.auth.admin.getUserById(userId);

if (userAuth?.email) {
  const template = emailTemplates.outbid({
    userName: user.full_name,
    auctionTitle: auction.title,
    newBid: bid.amount,
    auctionUrl: `${process.env.NEXT_PUBLIC_APP_URL}/auctions/${auction.id}`
  });
  
  await sendEmail({
    to: userAuth.email,
    subject: template.subject,
    html: template.html
  });
}
\`\`\`

### Notification Preferences (Post-MVP)

Add to profiles table:
\`\`\`sql
ALTER TABLE profiles ADD COLUMN notification_preferences JSONB DEFAULT '{
  "email": {
    "bid_placed": true,
    "outbid": true,
    "auction_won": true,
    "payment_required": true
  },
  "push": {
    "outbid": true,
    "auction_won": true
  }
}'::jsonb;
\`\`\`

---

## 11. File Uploads (Auction Images)

### Supabase Storage Setup

**Bucket Configuration:**
- Bucket name: `auction-images`
- Public: Yes (for viewing)
- File size limit: 5MB per image
- Allowed types: `image/jpeg`, `image/png`, `image/webp`

**Storage Policies (RLS):**

\`\`\`sql
-- Allow authenticated users to upload
CREATE POLICY "Authenticated users can upload images"
ON storage.objects FOR INSERT
TO authenticated
WITH CHECK (bucket_id = 'auction-images');

-- Allow public read access
CREATE POLICY "Public can view images"
ON storage.objects FOR SELECT
TO public
USING (bucket_id = 'auction-images');

-- Allow users to delete their own images
CREATE POLICY "Users can delete own images"
ON storage.objects FOR DELETE
TO authenticated
USING (
  bucket_id = 'auction-images' AND
  auth.uid()::text = (storage.foldername(name))[1]
);
\`\`\`

### Upload Flow

**Client-side (React component):**

\`\`\`typescript
// components/auctions/image-upload.tsx

'use client';

import { useState } from 'react';
import { createBrowserClient } from '@/lib/supabase/client';

export function ImageUpload({ onUpload }: { onUpload: (url: string) => void }) {
  const [uploading, setUploading] = useState(false);
  const supabase = createBrowserClient();
  
  async function handleUpload(event: React.ChangeEvent<HTMLInputElement>) {
    const file = event.target.files?.[0];
    if (!file) return;
    
    // Validate file
    if (!file.type.startsWith('image/')) {
      alert('Please upload an image file');
      return;
    }
    
    if (file.size > 5 * 1024 * 1024) {
      alert('Image must be less than 5MB');
      return;
    }
    
    setUploading(true);
    
    try {
      const { data: { user } } = await supabase.auth.getUser();
      if (!user) throw new Error('Not authenticated');
      
      // Generate unique filename
      const fileExt = file.name.split('.').pop();
      const fileName = `${user.id}/${Date.now()}.${fileExt}`;
      
      // Upload to Supabase Storage
      const { data, error } = await supabase.storage
        .from('auction-images')
        .upload(fileName, file, {
          cacheControl: '3600',
          upsert: false
        });
      
      if (error) throw error;
      
      // Get public URL
      const { data: { publicUrl } } = supabase.storage
        .from('auction-images')
        .getPublicUrl(data.path);
      
      onUpload(publicUrl);
    } catch (error: any) {
      alert(error.message);
    } finally {
      setUploading(false);
    }
  }
  
  return (
    <div>
      <input
        type="file"
        accept="image/*"
        onChange={handleUpload}
        disabled={uploading}
      />
      {uploading && <p>Uploading...</p>}
    </div>
  );
}
\`\`\`

### Image Optimization (Optional for MVP)

**Option 1: Client-side compression (browser-image-compression)**
\`\`\`typescript
import imageCompression from 'browser-image-compression';

const options = {
  maxSizeMB: 1,
  maxWidthOrHeight: 1920,
  useWebWorker: true
};

const compressedFile = await imageCompression(file, options);
\`\`\`

**Option 2: Supabase Edge Function for server-side processing**
\`\`\`typescript
// supabase/functions/resize-image/index.ts

import { serve } from 'https://deno.land/std@0.168.0/http/server.ts';
import { createClient } from 'https://esm.sh/@supabase/supabase-js@2';

serve(async (req) => {
  const { imagePath } = await req.json();
  
  // Download original
  const supabase = createClient(
    Deno.env.get('SUPABASE_URL')!,
    Deno.env.get('SUPABASE_SERVICE_ROLE_KEY')!
  );
  
  const { data } = await supabase.storage
    .from('auction-images')
    .download(imagePath);
  
  // Resize using Deno image library
  // ... resize logic ...
  
  // Upload thumbnail
  await supabase.storage
    .from('auction-images')
    .upload(`thumbnails/${imagePath}`, resizedBlob);
  
  return new Response(JSON.stringify({ success: true }));
});
\`\`\`

**MVP Recommendation:** Use client-side compression for simplicity.

### Storing Image URLs

Store as array in auction record:
\`\`\`typescript
// When creating auction
const images = [
  'https://...supabase.co/storage/v1/object/public/auction-images/user1/123.jpg',
  'https://...supabase.co/storage/v1/object/public/auction-images/user1/124.jpg'
];

await supabase.from('auctions').insert({
  // ... other fields ...
  images
});
\`\`\`

---

## 12. Security, Roles & Authorization

### Role-Based Access Control

**Farmers can:**
- Create, edit, delete their own auctions (only if no bids)
- View all bids on their auctions
- View bidder information for their auctions
- Access earnings and payout history
- Complete Stripe Connect onboarding

**Buyers can:**
- Browse and search all active auctions
- Place bids on auctions (not their own)
- View their bid history
- Complete payment for won auctions
- View won auction details

**Both can:**
- Update their profile
- View notifications
- Upload images

### Supabase Row Level Security (RLS)

**Enable RLS on all tables:**
\`\`\`sql
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE auctions ENABLE ROW LEVEL SECURITY;
ALTER TABLE bids ENABLE ROW LEVEL SECURITY;
ALTER TABLE notifications ENABLE ROW LEVEL SECURITY;
ALTER TABLE payments ENABLE ROW LEVEL SECURITY;
ALTER TABLE payouts ENABLE ROW LEVEL SECURITY;
\`\`\`

**RLS Policies:**

\`\`\`sql
-- PROFILES: Users can read all profiles, update only their own
CREATE POLICY "Public profiles are viewable by everyone"
ON profiles FOR SELECT
TO authenticated
USING (true);

CREATE POLICY "Users can update own profile"
ON profiles FOR UPDATE
TO authenticated
USING (auth.uid() = id);

-- AUCTIONS: Public read, farmers can create/update own
CREATE POLICY "Auctions are viewable by everyone"
ON auctions FOR SELECT
TO authenticated
USING (true);

CREATE POLICY "Farmers can create auctions"
ON auctions FOR INSERT
TO authenticated
WITH CHECK (
  EXISTS (
    SELECT 1 FROM profiles
    WHERE id = auth.uid() AND role = 'farmer'
  )
);

CREATE POLICY "Farmers can update own auctions"
ON auctions FOR UPDATE
TO authenticated
USING (
  farmer_id = auth.uid() AND
  EXISTS (
    SELECT 1 FROM profiles
    WHERE id = auth.uid() AND role = 'farmer'
  )
);

CREATE POLICY "Farmers can delete own auctions with no bids"
ON auctions FOR DELETE
TO authenticated
USING (
  farmer_id = auth.uid() AND
  bid_count = 0
);

-- BIDS: Users can view bids on auctions they're involved in
CREATE POLICY "Users can view bids on their auctions"
ON bids FOR SELECT
TO authenticated
USING (
  bidder_id = auth.uid() OR
  EXISTS (
    SELECT 1 FROM auctions
    WHERE auctions.id = bids.auction_id
    AND auctions.farmer_id = auth.uid()
  )
);

CREATE POLICY "Buyers can create bids"
ON bids FOR INSERT
TO authenticated
WITH CHECK (
  bidder_id = auth.uid() AND
  EXISTS (
    SELECT 1 FROM profiles
    WHERE id = auth.uid() AND role = 'buyer'
  )
);

-- NOTIFICATIONS: Users can only see their own
CREATE POLICY "Users can view own notifications"
ON notifications FOR SELECT
TO authenticated
USING (user_id = auth.uid());

CREATE POLICY "Users can update own notifications"
ON notifications FOR UPDATE
TO authenticated
USING (user_id = auth.uid());

-- PAYMENTS: Users can view payments they're involved in
CREATE POLICY "Users can view own payments"
ON payments FOR SELECT
TO authenticated
USING (buyer_id = auth.uid() OR farmer_id = auth.uid());

-- PAYOUTS: Farmers can view their own payouts
CREATE POLICY "Farmers can view own payouts"
ON payouts FOR SELECT
TO authenticated
USING (farmer_id = auth.uid());
\`\`\`

### Input Validation

**Server-side validation (Zod):**

\`\`\`typescript
// lib/validation.ts

import { z } from 'zod';

export const createAuctionSchema = z.object({
  title: z.string().min(5).max(100),
  description: z.string().min(20).max(2000),
  category_id: z.string().uuid().optional(),
  location_id: z.string().uuid().optional(),
  starting_price: z.number().min(0).max(1000000),
  reserve_price: z.number().min(0).max(1000000).optional(),
  min_bid_increment: z.number().min(1).max(10000),
  start_time: z.string().datetime(),
  end_time: z.string().datetime(),
  quantity: z.number().positive().optional(),
  unit: z.string().max(50).optional(),
  images: z.array(z.string().url()).min(1).max(10)
}).refine(
  (data) => new Date(data.end_time) > new Date(data.start_time),
  { message: 'End time must be after start time' }
).refine(
  (data) => !data.reserve_price || data.reserve_price >= data.starting_price,
  { message: 'Reserve price must be >= starting price' }
);

export const placeBidSchema = z.object({
  auction_id: z.string().uuid(),
  amount: z.number().positive().max(1000000)
});
\`\`\`

**Usage in API routes:**
\`\`\`typescript
const result = createAuctionSchema.safeParse(await request.json());
if (!result.success) {
  return NextResponse.json(
    { error: result.error.flatten() },
    { status: 400 }
  );
}
\`\`\`

### Rate Limiting

**Option 1: Vercel Edge Config + Middleware**
\`\`\`typescript
// middleware.ts

import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

const rateLimits = new Map<string, { count: number; resetAt: number }>();

export function middleware(request: NextRequest) {
  const ip = request.ip || 'unknown';
  const now = Date.now();
  
  const limit = rateLimits.get(ip);
  
  if (limit && limit.resetAt > now) {
    if (limit.count >= 100) {
      return NextResponse.json(
        { error: 'Rate limit exceeded' },
        { status: 429 }
      );
    }
    limit.count++;
  } else {
    rateLimits.set(ip, { count: 1, resetAt: now + 60000 }); // 1 minute
  }
  
  return NextResponse.next();
}

export const config = {
  matcher: '/api/:path*'
};
\`\`\`

**Option 2: Upstash Rate Limit (Recommended)**
\`\`\`typescript
import { Ratelimit } from '@upstash/ratelimit';
import { Redis } from '@upstash/redis';

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(10, '10 s'),
  analytics: true
});

// In API route
const { success } = await ratelimit.limit(ip);
if (!success) {
  return NextResponse.json({ error: 'Rate limit exceeded' }, { status: 429 });
}
\`\`\`

### File Upload Validation

\`\`\`typescript
// Validate file type and size
const allowedTypes = ['image/jpeg', 'image/png', 'image/webp'];
const maxSize = 5 * 1024 * 1024; // 5MB

if (!allowedTypes.includes(file.type)) {
  throw new Error('Invalid file type');
}

if (file.size > maxSize) {
  throw new Error('File too large');
}
\`\`\`

### Anti-Fraud Measures

1. **Email verification required** before bidding
2. **Phone verification** for high-value auctions (post-MVP)
3. **Bid history analysis:** Flag users with suspicious patterns
4. **Payment verification:** Require payment method on file before bidding
5. **Auction monitoring:** Admin dashboard to review flagged auctions

---

## 13. Testing & QA

### Test Strategy

**Unit Tests (Vitest):**
- Utility functions
- Validation schemas
- Business logic helpers

**Integration Tests (Vitest + Supabase Test Client):**
- API routes
- Database operations
- Bid placement transaction
- Auction closing logic

**E2E Tests (Playwright):**
- User registration and login
- Create auction flow
- Place bid flow
- Payment flow
- Real-time updates

### Critical Tests for MVP

**1. Bid Placement Race Condition Test:**

\`\`\`typescript
// tests/integration/bids.test.ts

import { describe, it, expect } from 'vitest';
import { createClient } from '@supabase/supabase-js';

describe('Bid Placement Concurrency', () => {
  it('should handle concurrent bids correctly', async () => {
    const supabase = createClient(
      process.env.SUPABASE_URL!,
      process.env.SUPABASE_SERVICE_KEY!
    );
    
    // Create test auction
    const { data: auction } = await supabase
      .from('auctions')
      .insert({
        farmer_id: 'test-farmer-id',
        title: 'Test Auction',
        starting_price: 100,
        current_price: 100,
        min_bid_increment: 10,
        start_time: new Date().toISOString(),
        end_time: new Date(Date.now() + 3600000).toISOString(),
        status: 'active'
      })
      .select()
      .single();
    
    // Simulate 10 concurrent bids
    const bidPromises = Array.from({ length: 10 }, (_, i) =>
      supabase.rpc('place_bid_atomic', {
        p_auction_id: auction.id,
        p_bidder_id: `buyer-${i}`,
        p_amount: 110 + (i * 10)
      })
    );
    
    const results = await Promise.allSettled(bidPromises);
    
    // Only one bid should succeed (the highest)
    const successful = results.filter(r => r.status === 'fulfilled');
    expect(successful.length).toBe(1);
    
    // Verify final auction state
    const { data: finalAuction } = await supabase
      .from('auctions')
      .select('current_price, bid_count')
      .eq('id', auction.id)
      .single();
    
    expect(finalAuction.current_price).toBe(200); // Highest bid
    expect(finalAuction.bid_count).toBe(1);
  });
});
\`\`\`

**2. Auction Close Test:**

\`\`\`typescript
// tests/integration/auction-close.test.ts

describe('Auction Closing', () => {
  it('should close auction and create payment', async () => {
    // Create expired auction with bids
    const { data: auction } = await createTestAuction({
      end_time: new Date(Date.now() - 1000).toISOString()
    });
    
    await createTestBid({ auction_id: auction.id, amount: 150 });
    
    // Run close auction logic
    await closeAuction(supabase, auction);
    
    // Verify auction status
    const { data: closedAuction } = await supabase
      .from('auctions')
      .select('status, winner_id')
      .eq('id', auction.id)
      .single();
    
    expect(closedAuction.status).toBe('ended');
    expect(closedAuction.winner_id).toBeTruthy();
    
    // Verify payment created
    const { data: payment } = await supabase
      .from('payments')
      .select('*')
      .eq('auction_id', auction.id)
      .single();
    
    expect(payment).toBeTruthy();
    expect(payment.status).toBe('pending');
  });
});
\`\`\`

**3. Stripe Payment Flow Test:**

\`\`\`typescript
// tests/integration/payments.test.ts

describe('Stripe Payment Flow', () => {
  it('should create payment intent and process payment', async () => {
    // Use Stripe test mode
    const stripe = new Stripe(process.env.STRIPE_TEST_SECRET_KEY!);
    
    // Create test auction and winner
    const { auction, winner } = await createTestAuctionWithWinner();
    
    // Create payment intent
    const response = await fetch('/api/payments/create-intent', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${winner.token}`
      },
      body: JSON.stringify({ auction_id: auction.id })
    });
    
    const { client_secret } = await response.json();
    expect(client_secret).toBeTruthy();
    
    // Simulate successful payment
    const paymentIntent = await stripe.paymentIntents.retrieve(
      client_secret.split('_secret_')[0]
    );
    
    await stripe.paymentIntents.confirm(paymentIntent.id, {
      payment_method: 'pm_card_visa' // Test card
    });
    
    // Wait for webhook processing
    await new Promise(resolve => setTimeout(resolve, 2000));
    
    // Verify payment status updated
    const { data: payment } = await supabase
      .from('payments')
      .select('status')
      .eq('auction_id', auction.id)
      .single();
    
    expect(payment.status).toBe('captured');
  });
});
\`\`\`

**4. E2E Bid Flow Test:**

\`\`\`typescript
// tests/e2e/bidding.spec.ts

import { test, expect } from '@playwright/test';

test('complete bidding flow', async ({ page, context }) => {
  // Login as buyer
  await page.goto('/login');
  await page.fill('[name="email"]', 'buyer@test.com');
  await page.fill('[name="password"]', 'password123');
  await page.click('button[type="submit"]');
  
  // Navigate to auction
  await page.goto('/auctions');
  await page.click('text=Test Auction');
  
  // Place bid
  const currentPrice = await page.textContent('[data-testid="current-price"]');
  const bidAmount = parseFloat(currentPrice.replace('$', '')) + 10;
  
  await page.fill('[name="bid-amount"]', bidAmount.toString());
  await page.click('button:has-text("Place Bid")');
  
  // Verify success message
  await expect(page.locator('text=Bid placed successfully')).toBeVisible();
  
  // Verify price updated
  await expect(page.locator('[data-testid="current-price"]'))
    .toHaveText(`$${bidAmount}`);
  
  // Open second browser as another buyer
  const page2 = await context.newPage();
  await page2.goto('/login');
  await page2.fill('[name="email"]', 'buyer2@test.com');
  await page2.fill('[name="password"]', 'password123');
  await page2.click('button[type="submit"]');
  
  await page2.goto(page.url());
  
  // Place higher bid from second buyer
  await page2.fill('[name="bid-amount"]', (bidAmount + 10).toString());
  await page2.click('button:has-text("Place Bid")');
  
  // Verify first buyer sees "outbid" notification
  await expect(page.locator('[data-testid="notification-badge"]'))
    .toHaveText('1');
  
  await page.click('[data-testid="notification-bell"]');
  await expect(page.locator('text=You have been outbid')).toBeVisible();
});
\`\`\`

### Test Coverage Goals

- **Unit tests:** 80%+ coverage of utility functions
- **Integration tests:** All critical API endpoints
- **E2E tests:** Happy paths for core user journeys

### CI/CD Pipeline

\`\`\`yaml
# .github/workflows/test.yml

name: Test

on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_PASSWORD: postgres
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
    
    steps:
      - uses: actions/checkout@v3
      
      - uses: actions/setup-node@v3
        with:
          node-version: '20'
      
      - run: npm ci
      
      - name: Run unit tests
        run: npm run test:unit
      
      - name: Run integration tests
        run: npm run test:integration
        env:
          SUPABASE_URL: ${{ secrets.SUPABASE_TEST_URL }}
          SUPABASE_SERVICE_KEY: ${{ secrets.SUPABASE_TEST_KEY }}
      
      - name: Run E2E tests
        run: npx playwright test
        env:
          BASE_URL: http://localhost:3000
\`\`\`

---

## 14. DevOps & Deployment

### Component Deployment

| Component | Platform | Reason |
|-----------|----------|--------|
| Next.js App | Vercel | Native Next.js support, edge functions, cron jobs |
| Supabase | Supabase Cloud | Managed Postgres, Auth, Storage |
| Socket.io Server | Railway | Easy Node.js deployment, WebSocket support |
| Stripe | Stripe Cloud | Managed payment processing |

### Environment Variables

**Next.js (Vercel):**
\`\`\`bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=eyJxxx...
SUPABASE_SERVICE_KEY=eyJxxx... # Server-only

# Stripe
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_xxx
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx

# Socket.io
NEXT_PUBLIC_SOCKET_URL=https://socket.railway.app
SOCKET_SERVER_SECRET=xxx # For server-to-server auth

# App
NEXT_PUBLIC_APP_URL=https://auction-platform.vercel.app

# Cron
CRON_SECRET=xxx # For securing cron endpoints

# Email
SENDGRID_API_KEY=SG.xxx
SENDGRID_FROM_EMAIL=noreply@auction-platform.com
\`\`\`

**Socket.io Server (Railway):**
\`\`\`bash
SUPABASE_URL=https://xxx.supabase.co
SUPABASE_SERVICE_KEY=eyJxxx...
SOCKET_SERVER_SECRET=xxx
PORT=3001
\`\`\`

### Deployment Steps

**1. Supabase Setup:**
\`\`\`bash
# Create project on supabase.com
# Run migrations
npx supabase db push

# Create storage bucket
# Set up RLS policies
# Configure auth providers
\`\`\`

**2. Vercel Deployment:**
\`\`\`bash
# Install Vercel CLI
npm i -g vercel

# Link project
vercel link

# Set environment variables
vercel env add NEXT_PUBLIC_SUPABASE_URL
vercel env add SUPABASE_SERVICE_KEY
# ... etc

# Deploy
vercel --prod
\`\`\`

**3. Socket.io Server (Railway):**
\`\`\`bash
# Create Railway project
railway init

# Set environment variables
railway variables set SUPABASE_URL=xxx
railway variables set SUPABASE_SERVICE_KEY=xxx

# Deploy
railway up
\`\`\`

**4. Stripe Setup:**
\`\`\`bash
# Create Stripe account
# Enable Connect
# Set up webhook endpoint: https://your-app.vercel.app/api/stripe/webhook
# Copy webhook secret
# Add to Vercel env vars
\`\`\`

### CI/CD Pipeline

\`\`\`yaml
# .github/workflows/deploy.yml

name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v3
      
      - uses: actions/setup-node@v3
        with:
          node-version: '20'
      
      - run: npm ci
      
      - name: Run tests
        run: npm test
      
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}
          vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}
          vercel-args: '--prod'
\`\`\`

### Monitoring & Logging

**Vercel:**
- Built-in analytics
- Function logs
- Error tracking

**Supabase:**
- Database logs
- Auth logs
- Storage logs

**Sentry (Recommended):**
\`\`\`typescript
// lib/sentry.ts
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 1.0
});
\`\`\`

### Database Backups

**Supabase:**
- Automatic daily backups (Pro plan)
- Point-in-time recovery
- Manual backups via CLI:
  \`\`\`bash
  npx supabase db dump -f backup.sql
  \`\`\`

---

## 15. Minimum Viable UI & Acceptance Criteria

### Required Pages

1. **Homepage**
   - Hero section with CTA
   - Featured auctions
   - How it works section
   - Sign up buttons

2. **Auth Pages**
   - Login
   - Signup (with role selection)
   - Email verification

3. **Browse Auctions**
   - Grid of active auctions
   - Filters (category, location, price)
   - Search
   - Sort options

4. **Auction Detail**
   - Image gallery
   - Auction info (title, description, farmer)
   - Current price, bid count, time remaining
   - Bid history
   - Bid form (for buyers)

5. **Farmer Dashboard**
   - Stats cards (active auctions, total bids, pending payouts)
   - My auctions list
   - Create auction button
   - Recent activity

6. **Create/Edit Auction**
   - Multi-step form
   - Image upload
   - Date/time pickers
   - Preview

7. **Buyer Dashboard**
   - Stats cards (active bids, won auctions)
   - My bids list
   - Watchlist
   - Won auctions (pending payment)

8. **Payment Page**
   - Auction summary
   - Stripe payment form
   - Payment confirmation

9. **Settings**
   - Profile edit
   - Stripe Connect onboarding (farmers)
   - Payment methods (buyers)
   - Notification preferences

### Acceptance Criteria

**User Registration & Auth:**
- [ ] User can sign up as Farmer or Buyer
- [ ] User receives verification email
- [ ] User can log in and log out
- [ ] Session persists across page refreshes

**Auction Creation (Farmer):**
- [ ] Farmer can upload 1-10 images
- [ ] Farmer can set all auction parameters
- [ ] Farmer can preview auction before publishing
- [ ] Farmer can edit draft auctions
- [ ] Farmer cannot edit active auctions with bids

**Browsing & Search:**
- [ ] Anyone can browse active auctions
- [ ] Filters work correctly (category, location, price)
- [ ] Search returns relevant results
- [ ] Pagination works

**Bidding (Buyer):**
- [ ] Buyer can place bid on active auction
- [ ] Bid must meet minimum increment
- [ ] Buyer cannot bid on own auction
- [ ] Buyer cannot bid if already highest bidder
- [ ] Current price updates immediately after bid

**Real-Time Updates:**
- [ ] New bids appear in real-time for all viewers
- [ ] Countdown timer updates every second
- [ ] Outbid notification appears immediately
- [ ] Auction ends automatically when time expires

**Auction Closing:**
- [ ] Auction status changes to "ended" at end time
- [ ] Winner is determined correctly
- [ ] Reserve price is respected
- [ ] Winner receives notification
- [ ] Payment record is created

**Payments:**
- [ ] Winner can access payment page
- [ ] Stripe payment form loads correctly
- [ ] Payment processes successfully
- [ ] Payment status updates in database
- [ ] Payout is scheduled for 24h later

**Payouts:**
- [ ] Farmer completes Stripe Connect onboarding
- [ ] Payout processes after 24h hold
- [ ] Farmer receives notification
- [ ] Payout appears in earnings dashboard

**Notifications:**
- [ ] In-app notifications appear in real-time
- [ ] Email notifications are sent
- [ ] Notification badge shows unread count
- [ ] User can mark notifications as read

---

## 16. Implementation Plan & Timeline

### Team Size: 2-3 Developers

**Roles:**
- **Dev 1:** Full-stack (Next.js, API routes, Supabase)
- **Dev 2:** Frontend + Real-time (React, Socket.io, UI)
- **Dev 3 (Optional):** Backend + Payments (Stripe, cron jobs, testing)

### Milestones

**Sprint 1: Foundation (Week 1-2) - 10 days**

*Goal: Basic auth, skeleton UI, database setup*

- [ ] Set up Next.js project with TypeScript
- [ ] Configure Supabase (database, auth, storage)
- [ ] Create database schema and migrations
- [ ] Implement auth pages (login, signup)
- [ ] Create basic layout (header, footer, navigation)
- [ ] Set up RLS policies
- [ ] Create profile management
- [ ] Deploy to Vercel (staging)

**Estimated effort:** 40-50 person-hours

---

**Sprint 2: Auctions CRUD (Week 2-3) - 7 days**

*Goal: Farmers can create auctions, anyone can browse*

- [ ] Create auction form with validation
- [ ] Implement image upload to Supabase Storage
- [ ] Build auction list page with filters
- [ ] Create auction detail page (read-only)
- [ ] Implement farmer dashboard
- [ ] Add edit/delete auction functionality
- [ ] Create categories and locations seed data

**Estimated effort:** 35-45 person-hours

---

**Sprint 3: Bidding + Real-Time (Week 3-4) - 10 days**

*Goal: Buyers can bid, real-time updates work*

- [ ] Implement atomic bid placement function
- [ ] Create bid form UI
- [ ] Build bid history component
- [ ] Set up Socket.io server on Railway
- [ ] Implement Socket.io client hooks
- [ ] Add real-time bid updates
- [ ] Create countdown timer
- [ ] Implement buyer dashboard
- [ ] Add bid validation and error handling

**Estimated effort:** 50-60 person-hours

---

**Sprint 4: Auction Lifecycle (Week 4-5) - 7 days**

*Goal: Auctions close automatically, winners determined*

- [ ] Implement auction close cron job
- [ ] Create auction closing logic
- [ ] Determine winner and update statuses
- [ ] Create in-app notifications system
- [ ] Implement notification UI (bell, dropdown)
- [ ] Add email notifications (SendGrid)
- [ ] Test auction end-to-end flow

**Estimated effort:** 35-45 person-hours

---

**Sprint 5: Payments + Payouts (Week 5-6) - 10 days**

*Goal: Winners can pay, farmers receive payouts*

- [ ] Set up Stripe account and Connect
- [ ] Implement Stripe Connect onboarding
- [ ] Create payment intent API
- [ ] Build payment page with Stripe Elements
- [ ] Implement Stripe webhook handler
- [ ] Create payout processing cron job
- [ ] Add earnings dashboard for farmers
- [ ] Test payment flow end-to-end

**Estimated effort:** 50-60 person-hours

---

**Sprint 6: Polish + Testing (Week 6-7) - 7 days**

*Goal: Bug fixes, testing, production-ready*

- [ ] Write integration tests for critical flows
- [ ] Write E2E tests with Playwright
- [ ] Fix bugs from testing
- [ ] Add loading states and error handling
- [ ] Improve UI/UX based on feedback
- [ ] Add rate limiting
- [ ] Security audit
- [ ] Performance optimization
- [ ] Deploy to production

**Estimated effort:** 35-45 person-hours

---

### Total Timeline: 6-7 weeks

**Total effort:** 245-315 person-hours

**With 2 devs:** ~6-8 weeks  
**With 3 devs:** ~4-5 weeks

### Risk Buffer

Add 20% buffer for:
- Unexpected bugs
- Scope creep
- Learning curve with new tools
- Integration issues

**Realistic timeline: 7-9 weeks for 2-3 devs**

---

## 17. Potential Risks & Mitigations

### Technical Risks

**1. Race Conditions in Bidding**
- **Risk:** Concurrent bids cause data inconsistency
- **Mitigation:** Use SELECT FOR UPDATE, atomic transactions, comprehensive testing
- **Severity:** High
- **Likelihood:** Medium

**2. Socket.io Scaling**
- **Risk:** Socket.io server can't handle many concurrent connections
- **Mitigation:** Start with single instance, monitor, add Redis adapter for horizontal scaling post-MVP
- **Severity:** Medium
- **Likelihood:** Low (for MVP scale)

**3. Stripe Integration Complexity**
- **Risk:** Payment flows are complex, many edge cases
- **Mitigation:** Use Stripe test mode extensively, implement comprehensive error handling, follow Stripe best practices
- **Severity:** High
- **Likelihood:** Medium

**4. Auction Close Timing**
- **Risk:** Cron job misses auctions or runs late
- **Mitigation:** Run every minute, implement idempotency, add monitoring/alerts
- **Severity:** Medium
- **Likelihood:** Low

### Business Risks

**5. Payment Disputes**
- **Risk:** Buyers claim they didn't receive goods
- **Mitigation:** 24h hold period, clear terms of service, dispute resolution process
- **Severity:** High
- **Likelihood:** Medium

**6. Fraud (Fake Bids)**
- **Risk:** Users place bids with no intent to pay
- **Mitigation:** Email verification, payment method on file, bid history analysis, ban repeat offenders
- **Severity:** High
- **Likelihood:** High

**7. Low Liquidity**
- **Risk:** Not enough buyers or sellers
- **Mitigation:** Focus on specific niche (e.g., one state), seed with real auctions, marketing
- **Severity:** High
- **Likelihood:** High

**8. Regulatory Compliance**
- **Risk:** Auction laws vary by state/country
- **Mitigation:** Consult legal counsel, start in one jurisdiction, clear terms of service
- **Severity:** High
- **Likelihood:** Medium

### Operational Risks

**9. Data Loss**
- **Risk:** Database corruption or accidental deletion
- **Mitigation:** Supabase automatic backups, test restore process, implement soft deletes
- **Severity:** High
- **Likelihood:** Low

**10. Downtime**
- **Risk:** Service outages affect auctions
- **Mitigation:** Use reliable platforms (Vercel, Supabase), implement health checks, have incident response plan
- **Severity:** Medium
- **Likelihood:** Low

---

## 18. Post-MVP Improvements

### Phase 2 Features (3-6 months)

**1. Advanced Search & Recommendations**
- Elasticsearch integration
- Personalized auction recommendations
- Saved searches with alerts

**2. Mobile Apps**
- React Native apps for iOS/Android
- Push notifications
- Mobile-optimized bidding

**3. Enhanced Real-Time**
- Redis adapter for Socket.io (horizontal scaling)
- Presence indicators (who's viewing)
- Live chat between buyer and farmer

**4. Analytics Dashboard**
- Farmer analytics (views, bid patterns, conversion)
- Platform analytics (GMV, user growth, retention)
- A/B testing framework

**5. Advanced Payment Features**
- Escrow service
- Installment payments
- Multiple payment methods (ACH, crypto)

**6. Auction Types**
- Dutch auctions (descending price)
- Buy-it-now option
- Reserve price visibility toggle

**7. Social Features**
- User profiles with ratings/reviews
- Follow favorite farmers
- Share auctions on social media

**8. Compliance & Trust**
- Identity verification (KYC)
- Insurance options
- Dispute resolution system
- Refund/return policies

### Technical Improvements

**9. Performance Optimization**
- Image CDN (Cloudflare)
- Database query optimization
- Caching layer (Redis)
- Code splitting and lazy loading

**10. Monitoring & Observability**
- APM (Application Performance Monitoring)
- Error tracking (Sentry)
- Custom dashboards (Grafana)
- Alerting (PagerDuty)

**11. Testing & QA**
- Increase test coverage to 90%+
- Load testing (k6)
- Chaos engineering
- Automated security scanning

**12. DevOps**
- Infrastructure as Code (Terraform)
- Automated deployments
- Feature flags (LaunchDarkly)
- Blue-green deployments

---

## Clarifying Questions for Product Owner

Before starting implementation, I would ask:

1. **Target Market & Scale:**
   - What's the expected number of concurrent auctions in the first 3 months?
   - What's the target geographic region (single state, nationwide, international)?
   - What's the expected average auction value?

2. **Business Model:**
   - What's the platform fee structure (5% of sale price, flat fee, tiered)?
   - Who pays the Stripe fees (buyer, farmer, or split)?
   - Are there any subscription plans for farmers (e.g., unlimited listings)?

3. **Auction Rules:**
   - Should auctions have automatic extension if bid placed in last X minutes (anti-snipe)?
   - Can farmers cancel auctions after bids are placed?
   - What happens if winner doesn't pay (re-auction, offer to second-highest bidder)?

4. **Compliance & Legal:**
   - Have you consulted with a lawyer about auction regulations in your target market?
   - What are the terms of service regarding disputes, refunds, and liability?
   - Are there any specific agricultural regulations we need to comply with?

5. **MVP Scope Validation:**
   - Is the 6-7 week timeline acceptable, or do we need to cut features?
   - What's the minimum feature set you'd be comfortable launching with?
   - What's the budget for third-party services (Vercel, Supabase, Stripe, SendGrid)?

---

## Summary

This blueprint provides a complete, implementation-ready plan for an auction platform MVP. Key decisions:

- **Next.js App Router** for modern React patterns
- **Supabase** for database, auth, and storage (all-in-one)
- **Socket.io** on separate server for real-time (proven, reliable)
- **Stripe Connect Express** for payments (fastest onboarding)
- **Vercel Cron** for auction closing (simplest for MVP)
- **PostgreSQL transactions** for bid concurrency (rock-solid)

The plan prioritizes **correctness** (especially for bidding and payments) and **simplicity** (minimal infrastructure) while remaining **scalable** (clear paths to scale each component).

Total implementation time: **6-7 weeks with 2-3 developers**, with clear milestones and acceptance criteria for each sprint.
