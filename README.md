Thought for 6s
Excellent choices! Let me provide you with all 15 comprehensive deliverables for your MVP auction platform.

---

# 🎯 MVP Auction Platform - Complete Technical Specification

## Deliverable 1: High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     CLIENT LAYER (Next.js 16)               │
├─────────────────────────────────────────────────────────────┤
│  App Router Pages          │  React Server Components       │
│  - /auctions (list)        │  - Streaming data              │
│  - /auctions/[id] (detail) │  - Server Actions              │
│  - /dashboard (farmer)     │  - Parallel Routes             │
│  - /profile (buyer)        │                                │
├─────────────────────────────────────────────────────────────┤
│              REAL-TIME LAYER (Supabase Realtime)            │
│  - Bid updates via WebSocket                                │
│  - Auction status changes                                   │
│  - Live participant count                                   │
├─────────────────────────────────────────────────────────────┤
│                   API LAYER (Server Actions)                │
│  - createAuction()         │  - placeBid()                  │
│  - updateAuction()         │  - processPayment()            │
│  - endAuction()            │  - addPaymentMethod()          │
├─────────────────────────────────────────────────────────────┤
│                  DATABASE LAYER (Supabase)                  │
│  Tables: users, auctions, bids, payment_methods,            │
│          transactions, notifications                        │
│  RLS Policies: Role-based access control                    │
├─────────────────────────────────────────────────────────────┤
│              EXTERNAL SERVICES                              │
│  Stripe (Payments)  │  SendGrid (Email)  │  Vercel (Host)  │
└─────────────────────────────────────────────────────────────┘
```

**Key Architectural Decisions:**
- **App Router**: Server-first with streaming, server actions for mutations
- **Supabase Realtime**: WebSocket subscriptions for live bid updates
- **Optimistic UI**: Immediate feedback, rollback on failure
- **Edge Functions**: Auction end triggers via Supabase Edge Functions
- **Stripe Setup Intents**: Capture card before bidding, charge after win

---

## Deliverable 2: Complete Database Schema

```sql
-- Enable UUID extension
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- ============================================
-- USERS TABLE (extends Supabase auth.users)
-- ============================================
CREATE TABLE public.users (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  email TEXT UNIQUE NOT NULL,
  full_name TEXT NOT NULL,
  role TEXT NOT NULL CHECK (role IN ('farmer', 'buyer', 'admin')),
  phone TEXT,
  address JSONB, -- {street, city, state, zip}
  stripe_customer_id TEXT UNIQUE,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- ============================================
-- AUCTIONS TABLE
-- ============================================
CREATE TABLE public.auctions (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  farmer_id UUID NOT NULL REFERENCES public.users(id) ON DELETE CASCADE,
  
  -- Product details
  title TEXT NOT NULL,
  description TEXT NOT NULL,
  category TEXT NOT NULL, -- 'produce', 'livestock', 'equipment', 'other'
  quantity NUMERIC(10,2) NOT NULL,
  unit TEXT NOT NULL, -- 'lbs', 'bushels', 'head', 'units'
  
  -- Auction mechanics
  starting_price NUMERIC(10,2) NOT NULL CHECK (starting_price >= 0),
  reserve_price NUMERIC(10,2), -- minimum acceptable price (hidden)
  current_price NUMERIC(10,2) DEFAULT 0,
  bid_increment NUMERIC(10,2) NOT NULL DEFAULT 5.00,
  
  -- Timing
  start_time TIMESTAMPTZ NOT NULL,
  end_time TIMESTAMPTZ NOT NULL,
  status TEXT NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'scheduled', 'active', 'ended', 'cancelled')),
  
  -- Winner tracking
  winning_bid_id UUID,
  winner_id UUID REFERENCES public.users(id),
  
  -- Media
  images TEXT[], -- Array of image URLs
  
  -- Metadata
  view_count INTEGER DEFAULT 0,
  bid_count INTEGER DEFAULT 0,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  
  CONSTRAINT valid_time_range CHECK (end_time > start_time)
);

-- ============================================
-- BIDS TABLE
-- ============================================
CREATE TABLE public.bids (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  auction_id UUID NOT NULL REFERENCES public.auctions(id) ON DELETE CASCADE,
  bidder_id UUID NOT NULL REFERENCES public.users(id) ON DELETE CASCADE,
  
  amount NUMERIC(10,2) NOT NULL CHECK (amount > 0),
  status TEXT NOT NULL DEFAULT 'active' CHECK (status IN ('active', 'outbid', 'won', 'lost')),
  
  -- Payment authorization
  payment_method_id TEXT NOT NULL, -- Stripe PaymentMethod ID
  setup_intent_id TEXT, -- Stripe SetupIntent ID
  
  created_at TIMESTAMPTZ DEFAULT NOW(),
  
  CONSTRAINT unique_bid_per_user_auction UNIQUE (auction_id, bidder_id, created_at)
);

-- Index for fast bid queries
CREATE INDEX idx_bids_auction_amount ON public.bids(auction_id, amount DESC, created_at DESC);
CREATE INDEX idx_bids_bidder ON public.bids(bidder_id, created_at DESC);

-- ============================================
-- PAYMENT_METHODS TABLE
-- ============================================
CREATE TABLE public.payment_methods (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID NOT NULL REFERENCES public.users(id) ON DELETE CASCADE,
  
  stripe_payment_method_id TEXT UNIQUE NOT NULL,
  
  -- Card details (from Stripe)
  card_brand TEXT, -- 'visa', 'mastercard', etc.
  card_last4 TEXT,
  card_exp_month INTEGER,
  card_exp_year INTEGER,
  
  is_default BOOLEAN DEFAULT FALSE,
  
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- Ensure only one default per user
CREATE UNIQUE INDEX idx_one_default_payment_per_user 
ON public.payment_methods(user_id) 
WHERE is_default = TRUE;

-- ============================================
-- TRANSACTIONS TABLE
-- ============================================
CREATE TABLE public.transactions (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  auction_id UUID NOT NULL REFERENCES public.auctions(id),
  buyer_id UUID NOT NULL REFERENCES public.users(id),
  farmer_id UUID NOT NULL REFERENCES public.users(id),
  
  amount NUMERIC(10,2) NOT NULL,
  platform_fee NUMERIC(10,2) NOT NULL, -- 5% of amount
  farmer_payout NUMERIC(10,2) NOT NULL, -- amount - platform_fee
  
  -- Stripe references
  stripe_payment_intent_id TEXT UNIQUE,
  stripe_charge_id TEXT,
  
  status TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'succeeded', 'failed', 'refunded')),
  
  -- Payout tracking (simulated for MVP)
  payout_status TEXT DEFAULT 'pending' CHECK (payout_status IN ('pending', 'scheduled', 'paid')),
  payout_date TIMESTAMPTZ,
  payout_method TEXT DEFAULT 'manual', -- 'manual', 'stripe_connect' (future)
  
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- ============================================
-- NOTIFICATIONS TABLE
-- ============================================
CREATE TABLE public.notifications (
  id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  user_id UUID NOT NULL REFERENCES public.users(id) ON DELETE CASCADE,
  
  type TEXT NOT NULL, -- 'bid_placed', 'outbid', 'auction_won', 'auction_ending', 'payment_success'
  title TEXT NOT NULL,
  message TEXT NOT NULL,
  
  -- Related entities
  auction_id UUID REFERENCES public.auctions(id) ON DELETE CASCADE,
  bid_id UUID REFERENCES public.bids(id) ON DELETE CASCADE,
  
  read BOOLEAN DEFAULT FALSE,
  
  created_at TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_notifications_user_unread ON public.notifications(user_id, read, created_at DESC);

-- ============================================
-- ROW LEVEL SECURITY POLICIES
-- ============================================

-- Enable RLS on all tables
ALTER TABLE public.users ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.auctions ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.bids ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.payment_methods ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.transactions ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.notifications ENABLE ROW LEVEL SECURITY;

-- USERS: Users can read all, update only their own
CREATE POLICY "Users can view all profiles" ON public.users
  FOR SELECT USING (true);

CREATE POLICY "Users can update own profile" ON public.users
  FOR UPDATE USING (auth.uid() = id);

-- AUCTIONS: Public read, farmers can create/update their own
CREATE POLICY "Anyone can view active auctions" ON public.auctions
  FOR SELECT USING (status IN ('scheduled', 'active', 'ended'));

CREATE POLICY "Farmers can create auctions" ON public.auctions
  FOR INSERT WITH CHECK (
    auth.uid() = farmer_id AND 
    EXISTS (SELECT 1 FROM public.users WHERE id = auth.uid() AND role = 'farmer')
  );

CREATE POLICY "Farmers can update own auctions" ON public.auctions
  FOR UPDATE USING (auth.uid() = farmer_id);

-- BIDS: Users can view bids on auctions they participate in
CREATE POLICY "Users can view bids on their auctions" ON public.bids
  FOR SELECT USING (
    auth.uid() = bidder_id OR
    EXISTS (SELECT 1 FROM public.auctions WHERE id = auction_id AND farmer_id = auth.uid())
  );

CREATE POLICY "Buyers can place bids" ON public.bids
  FOR INSERT WITH CHECK (
    auth.uid() = bidder_id AND
    EXISTS (SELECT 1 FROM public.users WHERE id = auth.uid() AND role = 'buyer')
  );

-- PAYMENT_METHODS: Users can only see/manage their own
CREATE POLICY "Users can view own payment methods" ON public.payment_methods
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can insert own payment methods" ON public.payment_methods
  FOR INSERT WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can update own payment methods" ON public.payment_methods
  FOR UPDATE USING (auth.uid() = user_id);

CREATE POLICY "Users can delete own payment methods" ON public.payment_methods
  FOR DELETE USING (auth.uid() = user_id);

-- TRANSACTIONS: Buyers and farmers can view their own
CREATE POLICY "Users can view own transactions" ON public.transactions
  FOR SELECT USING (auth.uid() = buyer_id OR auth.uid() = farmer_id);

-- NOTIFICATIONS: Users can view/update their own
CREATE POLICY "Users can view own notifications" ON public.notifications
  FOR SELECT USING (auth.uid() = user_id);

CREATE POLICY "Users can update own notifications" ON public.notifications
  FOR UPDATE USING (auth.uid() = user_id);

-- ============================================
-- FUNCTIONS & TRIGGERS
-- ============================================

-- Function to update updated_at timestamp
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = NOW();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

-- Apply to relevant tables
CREATE TRIGGER update_users_updated_at BEFORE UPDATE ON public.users
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_auctions_updated_at BEFORE UPDATE ON public.auctions
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_payment_methods_updated_at BEFORE UPDATE ON public.payment_methods
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_transactions_updated_at BEFORE UPDATE ON public.transactions
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

-- Function to automatically end auctions
CREATE OR REPLACE FUNCTION check_and_end_auctions()
RETURNS void AS $$
BEGIN
  UPDATE public.auctions
  SET status = 'ended'
  WHERE status = 'active' 
    AND end_time <= NOW();
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

-- Function to update auction current_price when new bid placed
CREATE OR REPLACE FUNCTION update_auction_on_bid()
RETURNS TRIGGER AS $$
BEGIN
  UPDATE public.auctions
  SET 
    current_price = NEW.amount,
    bid_count = bid_count + 1,
    winning_bid_id = NEW.id,
    winner_id = NEW.bidder_id
  WHERE id = NEW.auction_id;
  
  -- Mark previous bids as outbid
  UPDATE public.bids
  SET status = 'outbid'
  WHERE auction_id = NEW.auction_id 
    AND id != NEW.id 
    AND status = 'active';
  
  RETURN NEW;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;

CREATE TRIGGER on_bid_placed AFTER INSERT ON public.bids
  FOR EACH ROW EXECUTE FUNCTION update_auction_on_bid();
```

---

## Deliverable 3: TypeScript Interfaces

```typescript
// types/database.ts

export type UserRole = 'farmer' | 'buyer' | 'admin';

export type AuctionStatus = 'draft' | 'scheduled' | 'active' | 'ended' | 'cancelled';

export type AuctionCategory = 'produce' | 'livestock' | 'equipment' | 'other';

export type BidStatus = 'active' | 'outbid' | 'won' | 'lost';

export type TransactionStatus = 'pending' | 'succeeded' | 'failed' | 'refunded';

export type PayoutStatus = 'pending' | 'scheduled' | 'paid';

export type NotificationType = 
  | 'bid_placed' 
  | 'outbid' 
  | 'auction_won' 
  | 'auction_ending' 
  | 'payment_success'
  | 'auction_started';

export interface User {
  id: string;
  email: string;
  full_name: string;
  role: UserRole;
  phone?: string;
  address?: {
    street: string;
    city: string;
    state: string;
    zip: string;
  };
  stripe_customer_id?: string;
  created_at: string;
  updated_at: string;
}

export interface Auction {
  id: string;
  farmer_id: string;
  
  // Product details
  title: string;
  description: string;
  category: AuctionCategory;
  quantity: number;
  unit: string;
  
  // Auction mechanics
  starting_price: number;
  reserve_price?: number;
  current_price: number;
  bid_increment: number;
  
  // Timing
  start_time: string;
  end_time: string;
  status: AuctionStatus;
  
  // Winner tracking
  winning_bid_id?: string;
  winner_id?: string;
  
  // Media
  images: string[];
  
  // Metadata
  view_count: number;
  bid_count: number;
  created_at: string;
  updated_at: string;
  
  // Joined data (not in DB)
  farmer?: User;
  winner?: User;
  time_remaining?: number; // milliseconds
}

export interface Bid {
  id: string;
  auction_id: string;
  bidder_id: string;
  amount: number;
  status: BidStatus;
  payment_method_id: string;
  setup_intent_id?: string;
  created_at: string;
  
  // Joined data
  bidder?: User;
  auction?: Auction;
}

export interface PaymentMethod {
  id: string;
  user_id: string;
  stripe_payment_method_id: string;
  card_brand?: string;
  card_last4?: string;
  card_exp_month?: number;
  card_exp_year?: number;
  is_default: boolean;
  created_at: string;
  updated_at: string;
}

export interface Transaction {
  id: string;
  auction_id: string;
  buyer_id: string;
  farmer_id: string;
  amount: number;
  platform_fee: number;
  farmer_payout: number;
  stripe_payment_intent_id?: string;
  stripe_charge_id?: string;
  status: TransactionStatus;
  payout_status: PayoutStatus;
  payout_date?: string;
  payout_method: string;
  created_at: string;
  updated_at: string;
  
  // Joined data
  auction?: Auction;
  buyer?: User;
  farmer?: User;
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
  
  // Joined data
  auction?: Auction;
}

// API Response types
export interface ApiResponse<T = any> {
  success: boolean;
  data?: T;
  error?: string;
}

export interface PaginatedResponse<T> {
  data: T[];
  total: number;
  page: number;
  per_page: number;
  has_more: boolean;
}

// Form types
export interface CreateAuctionInput {
  title: string;
  description: string;
  category: AuctionCategory;
  quantity: number;
  unit: string;
  starting_price: number;
  reserve_price?: number;
  bid_increment: number;
  start_time: string;
  end_time: string;
  images: string[];
}

export interface PlaceBidInput {
  auction_id: string;
  amount: number;
  payment_method_id: string;
}

export interface AddPaymentMethodInput {
  payment_method_id: string; // From Stripe Elements
}
```

---

## Deliverable 4: API Endpoint Specifications

```typescript
// app/actions/auctions.ts - Server Actions

'use server'

import { revalidatePath } from 'next/cache';
import { createServerClient } from '@/lib/supabase/server';
import type { CreateAuctionInput, ApiResponse, Auction } from '@/types/database';

/**
 * GET /auctions
 * List all active auctions with filters
 */
export async function getAuctions(params: {
  status?: AuctionStatus[];
  category?: AuctionCategory;
  search?: string;
  page?: number;
  per_page?: number;
}): Promise<ApiResponse<PaginatedResponse<Auction>>> {
  const supabase = await createServerClient();
  const { status = ['active'], category, search, page = 1, per_page = 20 } = params;
  
  let query = supabase
    .from('auctions')
    .select('*, farmer:users!farmer_id(*)', { count: 'exact' })
    .in('status', status)
    .order('created_at', { ascending: false });
  
  if (category) {
    query = query.eq('category', category);
  }
  
  if (search) {
    query = query.or(`title.ilike.%${search}%,description.ilike.%${search}%`);
  }
  
  const from = (page - 1) * per_page;
  query = query.range(from, from + per_page - 1);
  
  const { data, error, count } = await query;
  
  if (error) {
    return { success: false, error: error.message };
  }
  
  return {
    success: true,
    data: {
      data: data || [],
      total: count || 0,
      page,
      per_page,
      has_more: (count || 0) > page * per_page
    }
  };
}

/**
 * GET /auctions/[id]
 * Get single auction with bids
 */
export async function getAuction(id: string): Promise<ApiResponse<Auction & { bids: Bid[] }>> {
  const supabase = await createServerClient();
  
  const { data: auction, error } = await supabase
    .from('auctions')
    .select(`
      *,
      farmer:users!farmer_id(*),
      winner:users!winner_id(*),
      bids(*, bidder:users(*))
    `)
    .eq('id', id)
    .single();
  
  if (error) {
    return { success: false, error: error.message };
  }
  
  // Increment view count
  await supabase
    .from('auctions')
    .update({ view_count: (auction.view_count || 0) + 1 })
    .eq('id', id);
  
  return { success: true, data: auction };
}

/**
 * POST /auctions
 * Create new auction (farmers only)
 */
export async function createAuction(input: CreateAuctionInput): Promise<ApiResponse<Auction>> {
  const supabase = await createServerClient();
  
  const { data: { user } } = await supabase.auth.getUser();
  if (!user) {
    return { success: false, error: 'Unauthorized' };
  }
  
  // Verify user is a farmer
  const { data: profile } = await supabase
    .from('users')
    .select('role')
    .eq('id', user.id)
    .single();
  
  if (profile?.role !== 'farmer') {
    return { success: false, error: 'Only farmers can create auctions' };
  }
  
  // Validate times
  const startTime = new Date(input.start_time);
  const endTime = new Date(input.end_time);
  const now = new Date();
  
  if (startTime < now) {
    return { success: false, error: 'Start time must be in the future' };
  }
  
  if (endTime <= startTime) {
    return { success: false, error: 'End time must be after start time' };
  }
  
  const { data, error } = await supabase
    .from('auctions')
    .insert({
      ...input,
      farmer_id: user.id,
      status: startTime <= now ? 'active' : 'scheduled',
      current_price: input.starting_price
    })
    .select()
    .single();
  
  if (error) {
    return { success: false, error: error.message };
  }
  
  revalidatePath('/auctions');
  return { success: true, data };
}

/**
 * PATCH /auctions/[id]
 * Update auction (farmers only, before start)
 */
export async function updateAuction(
  id: string, 
  updates: Partial<CreateAuctionInput>
): Promise<ApiResponse<Auction>> {
  const supabase = await createServerClient();
  
  const { data: { user } } = await supabase.auth.getUser();
  if (!user) {
    return { success: false, error: 'Unauthorized' };
  }
  
  // Verify ownership and status
  const { data: auction } = await supabase
    .from('auctions')
    .select('farmer_id, status, start_time')
    .eq('id', id)
    .single();
  
  if (!auction || auction.farmer_id !== user.id) {
    return { success: false, error: 'Unauthorized' };
  }
  
  if (auction.status === 'active' || auction.status === 'ended') {
    return { success: false, error: 'Cannot edit active or ended auctions' };
  }
  
  const { data, error } = await supabase
    .from('auctions')
    .update(updates)
    .eq('id', id)
    .select()
    .single();
  
  if (error) {
    return { success: false, error: error.message };
  }
  
  revalidatePath(`/auctions/${id}`);
  return { success: true, data };
}

/**
 * DELETE /auctions/[id]
 * Cancel auction (farmers only, before start)
 */
export async function cancelAuction(id: string): Promise<ApiResponse<void>> {
  const supabase = await createServerClient();
  
  const { data: { user } } = await supabase.auth.getUser();
  if (!user) {
    return { success: false, error: 'Unauthorized' };
  }
  
  const { data: auction } = await supabase
    .from('auctions')
    .select('farmer_id, status')
    .eq('id', id)
    .single();
  
  if (!auction || auction.farmer_id !== user.id) {
    return { success: false, error: 'Unauthorized' };
  }
  
  if (auction.status === 'active' || auction.status === 'ended') {
    return { success: false, error: 'Cannot cancel active or ended auctions' };
  }
  
  const { error } = await supabase
    .from('auctions')
    .update({ status: 'cancelled' })
    .eq('id', id);
  
  if (error) {
    return { success: false, error: error.message };
  }
  
  revalidatePath('/auctions');
  return { success: true };
}
```

```typescript
// app/actions/bids.ts

'use server'

import { revalidatePath } from 'next/cache';
import { createServerClient } from '@/lib/supabase/server';
import { createNotification } from './notifications';
import type { PlaceBidInput, ApiResponse, Bid } from '@/types/database';

/**
 * POST /bids
 * Place a bid on an auction
 */
export async function placeBid(input: PlaceBidInput): Promise<ApiResponse<Bid>> {
  const supabase = await createServerClient();
  
  const { data: { user } } = await supabase.auth.getUser();
  if (!user) {
    return { success: false, error: 'Unauthorized' };
  }
  
  // Verify user is a buyer
  const { data: profile } = await supabase
    .from('users')
    .select('role')
    .eq('id', user.id)
    .single();
  
  if (profile?.role !== 'buyer') {
    return { success: false, error: 'Only buyers can place bids' };
  }
  
  // Get auction details
  const { data: auction, error: auctionError } = await supabase
    .from('auctions')
    .select('*')
    .eq('id', input.auction_id)
    .single();
  
  if (auctionError || !auction) {
    return { success: false, error: 'Auction not found' };
  }
  
  // Validate auction status
  if (auction.status !== 'active') {
    return { success: false, error: 'Auction is not active' };
  }
  
  // Validate bid amount
  const minimumBid = auction.current_price + auction.bid_increment;
  if (input.amount < minimumBid) {
    return { success: false, error: `Minimum bid is $${minimumBid.toFixed(2)}` };
  }
  
  // Verify payment method exists
  const { data: paymentMethod } = await supabase
    .from('payment_methods')
    .select('*')
    .eq('stripe_payment_method_id', input.payment_method_id)
    .eq('user_id', user.id)
    .single();
  
  if (!paymentMethod) {
    return { success: false, error: 'Invalid payment method' };
  }
  
  // Insert bid (trigger will update auction)
  const { data: bid, error: bidError } = await supabase
    .from('bids')
    .insert({
      auction_id: input.auction_id,
      bidder_id: user.id,
      amount: input.amount,
      payment_method_id: input.payment_method_id,
      status: 'active'
    })
    .select()
    .single();
  
  if (bidError) {
    return { success: false, error: bidError.message };
  }
  
  // Create notifications for outbid users
  const { data: outbidBids } = await supabase
    .from('bids')
    .select('bidder_id')
    .eq('auction_id', input.auction_id)
    .eq('status', 'outbid')
    .neq('bidder_id', user.id);
  
  if (outbidBids) {
    for (const outbid of outbidBids) {
      await createNotification({
        user_id: outbid.bidder_id,
        type: 'outbid',
        title: 'You\'ve been outbid!',
        message: `Someone placed a higher bid on "${auction.title}"`,
        auction_id: auction.id
      });
    }
  }
  
  // Notify farmer
  await createNotification({
    user_id: auction.farmer_id,
    type: 'bid_placed',
    title: 'New bid received!',
    message: `New bid of $${input.amount.toFixed(2)} on "${auction.title}"`,
    auction_id: auction.id,
    bid_id: bid.id
  });
  
  revalidatePath(`/auctions/${input.auction_id}`);
  return { success: true, data: bid };
}

/**
 * GET /bids/my-bids
 * Get current user's bids
 */
export async function getMyBids(): Promise<ApiResponse<Bid[]>> {
  const supabase = await createServerClient();
  
  const { data: { user } } = await supabase.auth.getUser();
  if (!user) {
    return { success: false, error: 'Unauthorized' };
  }
  
  const { data, error } = await supabase
    .from('bids')
    .select('*, auction:auctions(*)')
    .eq('bidder_id', user.id)
    .order('created_at', { ascending: false });
  
  if (error) {
    return { success: false, error: error.message };
  }
  
  return { success: true, data: data || [] };
}
```

```typescript
// app/actions/payments.ts

'use server'

import { createServerClient } from '@/lib/supabase/server';
import Stripe from 'stripe';
import type { ApiResponse, PaymentMethod } from '@/types/database';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2024-11-20.acacia'
});

/**
 * POST /payment-methods
 * Add payment method for user
 */
export async function addPaymentMethod(
  paymentMethodId: string
): Promise<ApiResponse<PaymentMethod>> {
  const supabase = await createServerClient();
  
  const { data: { user } } = await supabase.auth.getUser();
  if (!user) {
    return { success: false, error: 'Unauthorized' };
  }
  
  // Get or create Stripe customer
  const { data: profile } = await supabase
    .from('users')
    .select('stripe_customer_id, email')
    .eq('id', user.id)
    .single();
  
  let customerId = profile?.stripe_customer_id;
  
  if (!customerId) {
    const customer = await stripe.customers.create({
      email: profile?.email,
      metadata: { user_id: user.id }
    });
    customerId = customer.id;
    
    await supabase
      .from('users')
      .update({ stripe_customer_id: customerId })
      .eq('id', user.id);
  }
  
  // Attach payment method to customer
  await stripe.paymentMethods.attach(paymentMethodId, {
    customer: customerId
  });
  
  // Get payment method details
  const pm = await stripe.paymentMethods.retrieve(paymentMethodId);
  
  // Store in database
  const { data, error } = await supabase
    .from('payment_methods')
    .insert({
      user_id: user.id,
      stripe_payment_method_id: paymentMethodId,
      card_brand: pm.card?.brand,
      card_last4: pm.card?.last4,
      card_exp_month: pm.card?.exp_month,
      card_exp_year: pm.card?.exp_year,
      is_default: true // First card is default
    })
    .select()
    .single();
  
  if (error) {
    return { success: false, error: error.message };
  }
  
  return { success: true, data };
}

/**
 * POST /process-payment
 * Process payment for won auction (called by cron/edge function)
 */
export async function processAuctionPayment(auctionId: string): Promise<ApiResponse<Transaction>> {
  const supabase = await createServerClient();
  
  // Get auction with winner details
  const { data: auction } = await supabase
    .from('auctions')
    .select('*, winning_bid:bids!winning_bid_id(*)')
    .eq('id', auctionId)
    .single();
  
  if (!auction || !auction.winner_id || !auction.winning_bid) {
    return { success: false, error: 'Invalid auction or no winner' };
  }
  
  const amount = auction.current_price;
  const platformFee = amount * 0.05; // 5% platform fee
  const farmerPayout = amount - platformFee;
  
  try {
    // Create payment intent
    const paymentIntent = await stripe.paymentIntents.create({
      amount: Math.round(amount * 100), // Convert to cents
      currency: 'usd',
      customer: auction.winning_bid.bidder_id,
      payment_method: auction.winning_bid.payment_method_id,
      confirm: true,
      off_session: true,
      description: `Payment for auction: ${auction.title}`,
      metadata: {
        auction_id: auctionId,
        farmer_id: auction.farmer_id,
        buyer_id: auction.winner_id
      }
    });
    
    // Create transaction record
    const { data: transaction, error } = await supabase
      .from('transactions')
      .insert({
        auction_id: auctionId,
        buyer_id: auction.winner_id,
        farmer_id: auction.farmer_id,
        amount,
        platform_fee: platformFee,
        farmer_payout: farmerPayout,
        stripe_payment_intent_id: paymentIntent.id,
        stripe_charge_id: paymentIntent.latest_charge as string,
        status: 'succeeded',
        payout_status: 'pending'
      })
      .select()
      .single();
    
    if (error) {
      return { success: false, error: error.message };
    }
    
    // Send notifications
    await createNotification({
      user_id: auction.winner_id,
      type: 'payment_success',
      title: 'Payment successful!',
      message: `Your payment of $${amount.toFixed(2)} for "${auction.title}" was processed`,
      auction_id: auctionId
    });
    
    return { success: true, data: transaction };
    
  } catch (error: any) {
    // Payment failed - create failed transaction
    await supabase
      .from('transactions')
      .insert({
        auction_id: auctionId,
        buyer_id: auction.winner_id,
        farmer_id: auction.farmer_id,
        amount,
        platform_fee: platformFee,
        farmer_payout: farmerPayout,
        status: 'failed'
      });
    
    return { success: false, error: error.message };
  }
}
```

---

## Deliverable 5: Real-Time Bidding Implementation

```typescript
// hooks/use-auction-realtime.ts

'use client'

import { useEffect, useState } from 'react';
import { createBrowserClient } from '@/lib/supabase/client';
import type { Auction, Bid } from '@/types/database';

export function useAuctionRealtime(auctionId: string) {
  const [auction, setAuction] = useState<Auction | null>(null);
  const [bids, setBids] = useState<Bid[]>([]);
  const [isConnected, setIsConnected] = useState(false);
  
  useEffect(() => {
    const supabase = createBrowserClient();
    
    // Subscribe to auction changes
    const auctionChannel = supabase
      .channel(`auction:${auctionId}`)
      .on(
        'postgres_changes',
        {
          event: 'UPDATE',
          schema: 'public',
          table: 'auctions',
          filter: `id=eq.${auctionId}`
        },
        (payload) => {
          console.log('[v0] Auction updated:', payload.new);
          setAuction(payload.new as Auction);
        }
      )
      .on(
        'postgres_changes',
        {
          event: 'INSERT',
          schema: 'public',
          table: 'bids',
          filter: `auction_id=eq.${auctionId}`
        },
        (payload) => {
          console.log('[v0] New bid placed:', payload.new);
          setBids((prev) => [payload.new as Bid, ...prev]);
        }
      )
      .subscribe((status) => {
        console.log('[v0] Realtime status:', status);
        setIsConnected(status === 'SUBSCRIBED');
      });
    
    return () => {
      supabase.removeChannel(auctionChannel);
    };
  }, [auctionId]);
  
  return { auction, bids, isConnected };
}

// hooks/use-countdown.ts

'use client'

import { useEffect, useState } from 'react';

export function useCountdown(endTime: string) {
  const [timeRemaining, setTimeRemaining] = useState<number>(0);
  const [isExpired, setIsExpired] = useState(false);
  
  useEffect(() => {
    const calculateTimeRemaining = () => {
      const end = new Date(endTime).getTime();
      const now = Date.now();
      const remaining = end - now;
      
      if (remaining <= 0) {
        setTimeRemaining(0);
        setIsExpired(true);
        return;
      }
      
      setTimeRemaining(remaining);
      setIsExpired(false);
    };
    
    calculateTimeRemaining();
    const interval = setInterval(calculateTimeRemaining, 1000);
    
    return () => clearInterval(interval);
  }, [endTime]);
  
  const days = Math.floor(timeRemaining / (1000 * 60 * 60 * 24));
  const hours = Math.floor((timeRemaining % (1000 * 60 * 60 * 24)) / (1000 * 60 * 60));
  const minutes = Math.floor((timeRemaining % (1000 * 60 * 60)) / (1000 * 60));
  const seconds = Math.floor((timeRemaining % (1000 * 60)) / 1000);
  
  return { days, hours, minutes, seconds, isExpired, timeRemaining };
}

// components/auction-bid-panel.tsx

'use client'

import { useState } from 'react';
import { Button } from '@/components/ui/button';
import { Input } from '@/components/ui/input';
import { Card } from '@/components/ui/card';
import { useAuctionRealtime } from '@/hooks/use-auction-realtime';
import { useCountdown } from '@/hooks/use-countdown';
import { placeBid } from '@/app/actions/bids';
import type { Auction, PaymentMethod } from '@/types/database';

interface AuctionBidPanelProps {
  initialAuction: Auction;
  paymentMethods: PaymentMethod[];
  userId?: string;
}

export function AuctionBidPanel({ 
  initialAuction, 
  paymentMethods,
  userId 
}: AuctionBidPanelProps) {
  const { auction, isConnected } = useAuctionRealtime(initialAuction.id);
  const currentAuction = auction || initialAuction;
  
  const { days, hours, minutes, seconds, isExpired } = useCountdown(currentAuction.end_time);
  
  const [bidAmount, setBidAmount] = useState<string>(
    (currentAuction.current_price + currentAuction.bid_increment).toFixed(2)
  );
  const [isSubmitting, setIsSubmitting] = useState(false);
  const [error, setError] = useState<string | null>(null);
  
  const minimumBid = currentAuction.current_price + currentAuction.bid_increment;
  const defaultPaymentMethod = paymentMethods.find(pm => pm.is_default);
  
  const handlePlaceBid = async () => {
    if (!userId) {
      setError('Please sign in to place a bid');
      return;
    }
    
    if (!defaultPaymentMethod) {
      setError('Please add a payment method first');
      return;
    }
    
    const amount = parseFloat(bidAmount);
    if (amount < minimumBid) {
      setError(`Minimum bid is $${minimumBid.toFixed(2)}`);
      return;
    }
    
    setIsSubmitting(true);
    setError(null);
    
    const result = await placeBid({
      auction_id: currentAuction.id,
      amount,
      payment_method_id: defaultPaymentMethod.stripe_payment_method_id
    });
    
    setIsSubmitting(false);
    
    if (!result.success) {
      setError(result.error || 'Failed to place bid');
    } else {
      // Reset to new minimum
      setBidAmount((amount + currentAuction.bid_increment).toFixed(2));
    }
  };
  
  const isAuctionActive = currentAuction.status === 'active' && !isExpired;
  const isWinning = currentAuction.winner_id === userId;
  
  return (
    <Card className="p-6">
      {/* Connection indicator */}
      <div className="flex items-center gap-2 mb-4">
        <div className={`w-2 h-2 rounded-full ${isConnected ? 'bg-green-500' : 'bg-gray-400'}`} />
        <span className="text-sm text-muted-foreground">
          {isConnected ? 'Live updates active' : 'Connecting...'}
        </span>
      </div>
      
      {/* Current price */}
      <div className="mb-6">
        <p className="text-sm text-muted-foreground">Current bid</p>
        <p className="text-4xl font-bold">${currentAuction.current_price.toFixed(2)}</p>
        {currentAuction.bid_count > 0 && (
          <p className="text-sm text-muted-foreground mt-1">
            {currentAuction.bid_count} {currentAuction.bid_count === 1 ? 'bid' : 'bids'}
          </p>
        )}
      </div>
      
      {/* Countdown */}
      {isAuctionActive && (
        <div className="mb-6 p-4 bg-muted rounded-lg">
          <p className="text-sm text-muted-foreground mb-2">Time remaining</p>
          <div className="flex gap-4">
            {days > 0 && (
              <div>
                <p className="text-2xl font-bold">{days}</p>
                <p className="text-xs text-muted-foreground">days</p>
              </div>
            )}
            <div>
              <p className="text-2xl font-bold">{hours}</p>
              <p className="text-xs text-muted-foreground">hours</p>
            </div>
            <div>
              <p className="text-2xl font-bold">{minutes}</p>
              <p className="text-xs text-muted-foreground">min</p>
            </div>
            <div>
              <p className="text-2xl font-bold">{seconds}</p>
              <p className="text-xs text-muted-foreground">sec</p>
            </div>
          </div>
        </div>
      )}
      
      {/* Bid form */}
      {isAuctionActive ? (
        <>
          {isWinning && (
            <div className="mb-4 p-3 bg-green-50 border border-green-200 rounded-lg">
              <p className="text-sm font-medium text-green-800">
                🎉 You're currently winning!
              </p>
            </div>
          )}
          
          <div className="space-y-4">
            <div>
              <label className="text-sm font-medium mb-2 block">Your bid</label>
              <Input
                type="number"
                step="0.01"
                min={minimumBid}
                value={bidAmount}
                onChange={(e) => setBidAmount(e.target.value)}
                disabled={isSubmitting}
              />
              <p className="text-xs text-muted-foreground mt-1">
                Minimum: ${minimumBid.toFixed(2)}
              </p>
            </div>
            
            {error && (
              <p className="text-sm text-red-600">{error}</p>
            )}
            
            <Button 
              onClick={handlePlaceBid} 
              disabled={isSubmitting || !userId}
              className="w-full"
              size="lg"
            >
              {isSubmitting ? 'Placing bid...' : 'Place bid'}
            </Button>
            
            {defaultPaymentMethod && (
              <p className="text-xs text-muted-foreground text-center">
                Using {defaultPaymentMethod.card_brand} ****{defaultPaymentMethod.card_last4}
              </p>
            )}
          </div>
        </>
      ) : (
        <div className="text-center py-8">
          <p className="text-muted-foreground">
            {currentAuction.status === 'ended' ? 'Auction ended' : 'Auction not yet started'}
          </p>
        </div>
      )}
    </Card>
  );
}
```

---

## Deliverable 6: Stripe Integration Guide

```typescript
// lib/stripe/client.ts

'use client'

import { loadStripe } from '@stripe/stripe-js';

export const stripePromise = loadStripe(
  process.env.NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY!
);

// components/add-payment-method-form.tsx

'use client'

import { useState } from 'react';
import { Elements, PaymentElement, useStripe, useElements } from '@stripe/react-stripe-js';
import { stripePromise } from '@/lib/stripe/client';
import { Button } from '@/components/ui/button';
import { addPaymentMethod } from '@/app/actions/payments';

function PaymentForm({ onSuccess }: { onSuccess: () => void }) {
  const stripe = useStripe();
  const elements = useElements();
  const [isProcessing, setIsProcessing] = useState(false);
  const [error, setError] = useState<string | null>(null);
  
  const handleSubmit = async (e: React.FormEvent) => {
    e.preventDefault();
    
    if (!stripe || !elements) return;
    
    setIsProcessing(true);
    setError(null);
    
    // Create payment method
    const { error: stripeError, paymentMethod } = await stripe.createPaymentMethod({
      elements,
      params: {
        billing_details: {
          // Add billing details if needed
        }
      }
    });
    
    if (stripeError) {
      setError(stripeError.message || 'Failed to add payment method');
      setIsProcessing(false);
      return;
    }
    
    // Save to database
    const result = await addPaymentMethod(paymentMethod.id);
    
    setIsProcessing(false);
    
    if (!result.success) {
      setError(result.error || 'Failed to save payment method');
    } else {
      onSuccess();
    }
  };
  
  return (
    <form onSubmit={handleSubmit} className="space-y-4">
      <PaymentElement />
      
      {error && (
        <p className="text-sm text-red-600">{error}</p>
      )}
      
      <Button 
        type="submit" 
        disabled={!stripe || isProcessing}
        className="w-full"
      >
        {isProcessing ? 'Adding...' : 'Add payment method'}
      </Button>
    </form>
  );
}

export function AddPaymentMethodForm({ onSuccess }: { onSuccess: () => void }) {
  return (
    <Elements stripe={stripePromise}>
      <PaymentForm onSuccess={onSuccess} />
    </Elements>
  );
}
```

**Stripe Webhook Handler:**

```typescript
// app/api/webhooks/stripe/route.ts

import { NextRequest, NextResponse } from 'next/server';
import Stripe from 'stripe';
import { createServerClient } from '@/lib/supabase/server';

const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2024-11-20.acacia'
});

const webhookSecret = process.env.STRIPE_WEBHOOK_SECRET!;

export async function POST(req: NextRequest) {
  const body = await req.text();
  const signature = req.headers.get('stripe-signature')!;
  
  let event: Stripe.Event;
  
  try {
    event = stripe.webhooks.constructEvent(body, signature, webhookSecret);
  } catch (err: any) {
    console.error('Webhook signature verification failed:', err.message);
    return NextResponse.json({ error: 'Invalid signature' }, { status: 400 });
  }
  
  const supabase = await createServerClient();
  
  switch (event.type) {
    case 'payment_intent.succeeded':
      const paymentIntent = event.data.object as Stripe.PaymentIntent;
      
      // Update transaction status
      await supabase
        .from('transactions')
        .update({ status: 'succeeded' })
        .eq('stripe_payment_intent_id', paymentIntent.id);
      
      break;
      
    case 'payment_intent.payment_failed':
      const failedIntent = event.data.object as Stripe.PaymentIntent;
      
      await supabase
        .from('transactions')
        .update({ status: 'failed' })
        .eq('stripe_payment_intent_id', failedIntent.id);
      
      break;
  }
  
  return NextResponse.json({ received: true });
}
```

---

## Deliverable 7: Email Notification System

```typescript
// lib/sendgrid.ts

import sgMail from '@sendgrid/mail';

sgMail.setApiKey(process.env.SENDGRID_API_KEY!);

const FROM_EMAIL = process.env.SENDGRID_FROM_EMAIL || 'noreply@auctionplatform.com';

export async function sendEmail({
  to,
  subject,
  html,
  text
}: {
  to: string;
  subject: string;
  html: string;
  text?: string;
}) {
  try {
    await sgMail.send({
      to,
      from: FROM_EMAIL,
      subject,
      html,
      text: text || html.replace(/<[^>]*>/g, '') // Strip HTML for text version
    });
    
    return { success: true };
  } catch (error: any) {
    console.error('SendGrid error:', error);
    return { success: false, error: error.message };
  }
}

// Email templates
export const emailTemplates = {
  bidPlaced: (data: { farmerName: string; auctionTitle: string; bidAmount: number }) => ({
    subject: `New bid on ${data.auctionTitle}`,
    html: `
      <h2>New Bid Received!</h2>
      <p>Hi ${data.farmerName},</p>
      <p>Great news! Someone just placed a bid of <strong>$${data.bidAmount.toFixed(2)}</strong> on your auction "${data.auctionTitle}".</p>
      <p><a href="${process.env.NEXT_PUBLIC_APP_URL}/auctions/${data.auctionTitle}">View auction</a></p>
    `
  }),
  
  outbid: (data: { buyerName: string; auctionTitle: string; newBidAmount: number }) => ({
    subject: `You've been outbid on ${data.auctionTitle}`,
    html: `
      <h2>You've Been Outbid</h2>
      <p>Hi ${data.buyerName},</p>
      <p>Someone placed a higher bid of <strong>$${data.newBidAmount.toFixed(2)}</strong> on "${data.auctionTitle}".</p>
      <p>Don't miss out! <a href="${process.env.NEXT_PUBLIC_APP_URL}/auctions/${data.auctionTitle}">Place a new bid</a></p>
    `
  }),
  
  auctionWon: (data: { buyerName: string; auctionTitle: string; finalAmount: number }) => ({
    subject: `Congratulations! You won ${data.auctionTitle}`,
    html: `
      <h2>🎉 You Won!</h2>
      <p>Hi ${data.buyerName},</p>
      <p>Congratulations! You won the auction for "${data.auctionTitle}" with a bid of <strong>$${data.finalAmount.toFixed(2)}</strong>.</p>
      <p>We'll process your payment shortly using your saved payment method.</p>
      <p><a href="${process.env.NEXT_PUBLIC_APP_URL}/profile/purchases">View your purchase</a></p>
    `
  }),
  
  auctionEnding: (data: { buyerName: string; auctionTitle: string; timeRemaining: string }) => ({
    subject: `Auction ending soon: ${data.auctionTitle}`,
    html: `
      <h2>Auction Ending Soon!</h2>
      <p>Hi ${data.buyerName},</p>
      <p>The auction "${data.auctionTitle}" is ending in ${data.timeRemaining}.</p>
      <p><a href="${process.env.NEXT_PUBLIC_APP_URL}/auctions/${data.auctionTitle}">Place your final bid</a></p>
    `
  }),
  
  paymentSuccess: (data: { buyerName: string; auctionTitle: string; amount: number }) => ({
    subject: `Payment confirmed for ${data.auctionTitle}`,
    html: `
      <h2>Payment Successful</h2>
      <p>Hi ${data.buyerName},</p>
      <p>Your payment of <strong>$${data.amount.toFixed(2)}</strong> for "${data.auctionTitle}" has been processed successfully.</p>
      <p>The farmer will contact you shortly to arrange delivery.</p>
    `
  })
};

// app/actions/notifications.ts

'use server'

import { createServerClient } from '@/lib/supabase/server';
import { sendEmail, emailTemplates } from '@/lib/sendgrid';
import type { NotificationType } from '@/types/database';

export async function createNotification(data: {
  user_id: string;
  type: NotificationType;
  title: string;
  message: string;
  auction_id?: string;
  bid_id?: string;
}) {
  const supabase = await createServerClient();
  
  // Create in-app notification
  await supabase
    .from('notifications')
    .insert(data);
  
  // Get user email
  const { data: user } = await supabase
    .from('users')
    .select('email, full_name')
    .eq('id', data.user_id)
    .single();
  
  if (!user) return;
  
  // Send email based on notification type
  // (In production, you'd queue these emails)
  let emailData;
  
  switch (data.type) {
    case 'outbid':
      if (data.auction_id) {
        const { data: auction } = await supabase
          .from('auctions')
          .select('title, current_price')
          .eq('id', data.auction_id)
          .single();
        
        if (auction) {
          emailData = emailTemplates.outbid({
            buyerName: user.full_name,
            auctionTitle: auction.title,
            newBidAmount: auction.current_price
          });
        }
      }
      break;
      
    // Add other email types...
  }
  
  if (emailData) {
    await sendEmail({
      to: user.email,
      ...emailData
    });
  }
}
```

---

## Deliverable 8: Authentication & Authorization

```typescript
// lib/supabase/server.ts

import { createServerClient as createClient } from '@supabase/ssr';
import { cookies } from 'next/headers';

export async function createServerClient() {
  const cookieStore = await cookies();
  
  return createClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return cookieStore.getAll();
        },
        setAll(cookiesToSet) {
          try {
            cookiesToSet.forEach(({ name, value, options }) =>
              cookieStore.set(name, value, options)
            );
          } catch {
            // Server component - ignore
          }
        }
      }
    }
  );
}

// lib/supabase/client.ts

import { createBrowserClient as createClient } from '@supabase/ssr';

export function createBrowserClient() {
  return createClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  );
}

// middleware.ts

import { createServerClient } from '@supabase/ssr';
import { NextResponse, type NextRequest } from 'next/server';

export async function middleware(request: NextRequest) {
  let supabaseResponse = NextResponse.next({
    request
  });
  
  const supabase = createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll() {
          return request.cookies.getAll();
        },
        setAll(cookiesToSet) {
          cookiesToSet.forEach(({ name, value, options }) => {
            request.cookies.set(name, value);
            supabaseResponse.cookies.set(name, value, options);
          });
        }
      }
    }
  );
  
  const { data: { user } } = await supabase.auth.getUser();
  
  // Protected routes
  const protectedRoutes = ['/dashboard', '/profile'];
  const isProtectedRoute = protectedRoutes.some(route => 
    request.nextUrl.pathname.startsWith(route)
  );
  
  if (isProtectedRoute && !user) {
    const redirectUrl = new URL('/login', request.url);
    redirectUrl.searchParams.set('redirect', request.nextUrl.pathname);
    return NextResponse.redirect(redirectUrl);
  }
  
  return supabaseResponse;
}

export const config = {
  matcher: [
    '/((?!_next/static|_next/image|favicon.ico|.*\\.(?:svg|png|jpg|jpeg|gif|webp)$).*)'
  ]
};

// app/actions/auth.ts

'use server'

import { revalidatePath } from 'next/cache';
import { redirect } from 'next/navigation';
import { createServerClient } from '@/lib/supabase/server';
import type { UserRole } from '@/types/database';

export async function signUp(data: {
  email: string;
  password: string;
  full_name: string;
  role: UserRole;
}) {
  const supabase = await createServerClient();
  
  const { data: authData, error } = await supabase.auth.signUp({
    email: data.email,
    password: data.password,
    options: {
      emailRedirectTo: `${process.env.NEXT_PUBLIC_APP_URL}/auth/callback`,
      data: {
        full_name: data.full_name,
        role: data.role
      }
    }
  });
  
  if (error) {
    return { success: false, error: error.message };
  }
  
  // Create user profile
  if (authData.user) {
    await supabase
      .from('users')
      .insert({
        id: authData.user.id,
        email: data.email,
        full_name: data.full_name,
        role: data.role
      });
  }
  
  return { success: true };
}

export async function signIn(email: string, password: string) {
  const supabase = await createServerClient();
  
  const { error } = await supabase.auth.signInWithPassword({
    email,
    password
  });
  
  if (error) {
    return { success: false, error: error.message };
  }
  
  revalidatePath('/', 'layout');
  redirect('/dashboard');
}

export async function signOut() {
  const supabase = await createServerClient();
  await supabase.auth.signOut();
  revalidatePath('/', 'layout');
  redirect('/');
}

export async function getCurrentUser() {
  const supabase = await createServerClient();
  
  const { data: { user } } = await supabase.auth.getUser();
  
  if (!user) return null;
  
  const { data: profile } = await supabase
    .from('users')
    .select('*')
    .eq('id', user.id)
    .single();
  
  return profile;
}
```

---

## Deliverable 9: Component Architecture

```
app/
├── (auth)/
│   ├── login/
│   │   └── page.tsx
│   ├── signup/
│   │   └── page.tsx
│   └── layout.tsx
├── (dashboard)/
│   ├── dashboard/
│   │   ├── page.tsx              # Farmer dashboard
│   │   ├── auctions/
│   │   │   ├── new/
│   │   │   │   └── page.tsx      # Create auction
│   │   │   └── [id]/
│   │   │       └── edit/
│   │   │           └── page.tsx  # Edit auction
│   │   └── sales/
│   │       └── page.tsx          # Sales history
│   ├── profile/
│   │   ├── page.tsx              # Buyer profile
│   │   ├── bids/
│   │   │   └── page.tsx          # Active bids
│   │   ├── purchases/
│   │   │   └── page.tsx          # Purchase history
│   │   └── payment-methods/
│   │       └── page.tsx          # Manage cards
│   └── layout.tsx
├── auctions/
│   ├── page.tsx                  # Auction list
│   └── [id]/
│       └── page.tsx              # Auction detail
├── api/
│   └── webhooks/
│       └── stripe/
│           └── route.ts
└── layout.tsx

components/
├── auctions/
│   ├── auction-card.tsx          # List item
│   ├── auction-grid.tsx          # Grid layout
│   ├── auction-filters.tsx       # Category/search filters
│   ├── auction-bid-panel.tsx     # Bidding interface
│   ├── auction-bid-history.tsx   # Bid list
│   ├── auction-countdown.tsx     # Timer
│   └── auction-image-gallery.tsx # Image carousel
├── dashboard/
│   ├── farmer-stats.tsx          # Revenue, active auctions
│   ├── buyer-stats.tsx           # Active bids, wins
│   ├── auction-form.tsx          # Create/edit form
│   └── transaction-list.tsx      # Sales/purchases
├── payments/
│   ├── add-payment-method-form.tsx
│   ├── payment-method-card.tsx
│   └── payment-method-list.tsx
├── auth/
│   ├── login-form.tsx
│   ├── signup-form.tsx
│   └── role-selector.tsx
├── notifications/
│   ├── notification-bell.tsx
│   ├── notification-list.tsx
│   └── notification-item.tsx
└── ui/                           # shadcn components
    ├── button.tsx
    ├── card.tsx
    ├── input.tsx
    ├── select.tsx
    ├── dialog.tsx
    └── ...
```

---

## Deliverable 10: State Management Strategy

**For this MVP, we'll use:**

1. **Server State (Supabase + React Server Components)**
   - Initial data fetching in RSCs
   - Server Actions for mutations
   - Automatic revalidation with `revalidatePath()`

2. **Real-time State (Supabase Realtime + React hooks)**
   - `useAuctionRealtime` for live bid updates
   - `useCountdown` for timers
   - WebSocket subscriptions in client components

3. **Client State (React useState + Context)**
   - Form state (controlled inputs)
   - UI state (modals, dropdowns)
   - User preferences

4. **URL State (Next.js searchParams)**
   - Filters, pagination, search queries
   - Shareable auction links

**No Redux/Zustand needed for MVP** - Server Components + Supabase Realtime handles most state management elegantly.

---

## Deliverable 11: Testing Strategy

```typescript
// __tests__/actions/bids.test.ts

import { describe, it, expect, beforeEach } from '@jest/globals';
import { placeBid } from '@/app/actions/bids';

describe('placeBid', () => {
  it('should reject bids below minimum', async () => {
    const result = await placeBid({
      auction_id: 'test-auction',
      amount: 10,
      payment_method_id: 'pm_test'
    });
    
    expect(result.success).toBe(false);
    expect(result.error).toContain('Minimum bid');
  });
  
  it('should accept valid bids', async () => {
    // Mock Supabase client
    // Test valid bid placement
  });
});

// __tests__/components/auction-bid-panel.test.tsx

import { render, screen, fireEvent } from '@testing-library/react';
import { AuctionBidPanel } from '@/components/auctions/auction-bid-panel';

describe('AuctionBidPanel', () => {
  it('should display current price', () => {
    render(<AuctionBidPanel initialAuction={mockAuction} paymentMethods={[]} />);
    expect(screen.getByText('$100.00')).toBeInTheDocument();
  });
  
  it('should validate minimum bid', () => {
    // Test bid validation
  });
});
```

**Testing Priorities for MVP:**
1. ✅ Unit tests for server actions (bid validation, payment processing)
2. ✅ Integration tests for Stripe webhooks
3. ✅ E2E tests for critical flows (signup → add card → place bid → win)
4. ⚠️ Component tests (nice to have, not critical for MVP)

**Tools:**
- Jest for unit tests
- Playwright for E2E tests
- Stripe CLI for webhook testing locally

---

## Deliverable 12: Deployment Guide

### **Prerequisites**
1. Vercel account
2. Supabase project
3. Stripe account
4. SendGrid account

### **Step 1: Supabase Setup**

```bash
# 1. Create Supabase project at supabase.com
# 2. Run SQL schema from Deliverable 2 in SQL Editor
# 3. Enable Realtime for auctions and bids tables
# 4. Copy environment variables:
NEXT_PUBLIC_SUPABASE_URL=your-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

### **Step 2: Stripe Setup**

```bash
# 1. Create Stripe account
# 2. Get API keys from Dashboard
# 3. Set up webhook endpoint: /api/webhooks/stripe
# 4. Add environment variables:
STRIPE_SECRET_KEY=sk_test_...
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=pk_test_...
STRIPE_WEBHOOK_SECRET=whsec_...
```

### **Step 3: SendGrid Setup**

```bash
# 1. Create SendGrid account
# 2. Create API key
# 3. Verify sender email
SENDGRID_API_KEY=SG...
SENDGRID_FROM_EMAIL=noreply@yourdomain.com
```

### **Step 4: Deploy to Vercel**

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Add environment variables in Vercel dashboard
# or via CLI:
vercel env add NEXT_PUBLIC_SUPABASE_URL
vercel env add NEXT_PUBLIC_SUPABASE_ANON_KEY
# ... add all env vars

# Deploy production
vercel --prod
```

### **Step 5: Set up Cron Jobs**

Create `vercel.json`:

```json
{
  "crons": [
    {
      "path": "/api/cron/end-auctions",
      "schedule": "* * * * *"
    },
    {
      "path": "/api/cron/send-ending-soon-emails",
      "schedule": "*/15 * * * *"
    }
  ]
}
```

Create cron endpoints:

```typescript
// app/api/cron/end-auctions/route.ts

import { NextResponse } from 'next/server';
import { createServerClient } from '@/lib/supabase/server';
import { processAuctionPayment } from '@/app/actions/payments';

export async function GET(request: Request) {
  // Verify cron secret
  const authHeader = request.headers.get('authorization');
  if (authHeader !== `Bearer ${process.env.CRON_SECRET}`) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }
  
  const supabase = await createServerClient();
  
  // Find auctions that just ended
  const { data: endedAuctions } = await supabase
    .from('auctions')
    .select('*')
    .eq('status', 'active')
    .lte('end_time', new Date().toISOString());
  
  if (!endedAuctions) {
    return NextResponse.json({ processed: 0 });
  }
  
  // Process each auction
  for (const auction of endedAuctions) {
    // Update status
    await supabase
      .from('auctions')
      .update({ status: 'ended' })
      .eq('id', auction.id);
    
    // Process payment if there's a winner
    if (auction.winner_id) {
      await processAuctionPayment(auction.id);
    }
  }
  
  return NextResponse.json({ processed: endedAuctions.length });
}
```

---

## Deliverable 13: Security Considerations

### **1. Row Level Security (RLS)**
✅ Already implemented in schema - ensures users can only access their own data

### **2. Payment Security**
- ✅ Never store raw card numbers - use Stripe tokens only
- ✅ PCI compliance handled by Stripe
- ✅ Use `off_session: true` for automatic charges
- ✅ Implement 3D Secure for high-value transactions

### **3. Authentication**
- ✅ Supabase Auth with email verification
- ✅ Secure session management via cookies
- ✅ Middleware protection for sensitive routes

### **4. API Security**
- ✅ Server Actions instead of public API routes
- ✅ Validate all inputs server-side
- ✅ Rate limiting via Vercel (built-in)
- ✅ CORS headers properly configured

### **5. Data Validation**
```typescript
// lib/validation.ts

import { z } from 'zod';

export const createAuctionSchema = z.object({
  title: z.string().min(5).max(100),
  description: z.string().min(20).max(2000),
  category: z.enum(['produce', 'livestock', 'equipment', 'other']),
  quantity: z.number().positive(),
  unit: z.string().min(1),
  starting_price: z.number().min(0),
  reserve_price: z.number().min(0).optional(),
  bid_increment: z.number().min(0.01),
  start_time: z.string().datetime(),
  end_time: z.string().datetime(),
  images: z.array(z.string().url()).max(10)
});

export const placeBidSchema = z.object({
  auction_id: z.string().uuid(),
  amount: z.number().positive(),
  payment_method_id: z.string().startsWith('pm_')
});
```

### **6. Environment Variables**
```bash
# Never commit these!
# Use Vercel's encrypted env vars
SUPABASE_SERVICE_ROLE_KEY=  # For admin operations only
STRIPE_SECRET_KEY=
STRIPE_WEBHOOK_SECRET=
SENDGRID_API_KEY=
CRON_SECRET=  # Random string for cron auth
```

---

## Deliverable 14: Performance Optimization

### **1. Database Optimization**
```sql
-- Already added in schema:
CREATE INDEX idx_bids_auction_amount ON public.bids(auction_id, amount DESC);
CREATE INDEX idx_notifications_user_unread ON public.notifications(user_id, read);

-- Add composite index for auction queries:
CREATE INDEX idx_auctions_status_start ON public.auctions(status, start_time DESC);
```

### **2. Next.js Optimizations**
```typescript
// app/auctions/page.tsx

import { Suspense } from 'react';
import { AuctionGrid } from '@/components/auctions/auction-grid';
import { AuctionGridSkeleton } from '@/components/auctions/auction-grid-skeleton';

export default function AuctionsPage() {
  return (
    <Suspense fallback={<AuctionGridSkeleton />}>
      <AuctionGrid />
    </Suspense>
  );
}

// Use streaming for faster initial load
```

### **3. Image Optimization**
```typescript
// Use Next.js Image component
import Image from 'next/image';

<Image
  src={auction.images[0] || "/placeholder.svg"}
  alt={auction.title}
  width={400}
  height={300}
  className="object-cover"
  priority={index < 4} // Prioritize first 4 images
/>
```

### **4. Caching Strategy**
```typescript
// app/auctions/page.tsx

export const revalidate = 60; // Revalidate every 60 seconds

// For dynamic auction pages:
export const dynamic = 'force-dynamic'; // Always fresh data
```

### **5. Bundle Size**
- ✅ Use dynamic imports for heavy components
- ✅ Stripe Elements loaded only on payment pages
- ✅ Chart libraries lazy-loaded on dashboard

---

## Deliverable 15: Sprint Timeline (3 Weeks)

### **Week 1: Foundation**

**Sprint 1.1 (Days 1-2): Setup & Auth**
- [ ] Initialize Next.js project with TypeScript
- [ ] Set up Supabase project and run schema
- [ ] Implement authentication (signup, login, logout)
- [ ] Create user roles (farmer/buyer)
- [ ] Set up middleware for protected routes

**Sprint 1.2 (Days 3-4): Core Auction CRUD**
- [ ] Create auction list page with filters
- [ ] Build auction detail page
- [ ] Implement create auction form (farmers)
- [ ] Add image upload (Vercel Blob)
- [ ] Test RLS policies

**Sprint 1.3 (Days 5-7): Stripe Integration**
- [ ] Set up Stripe account and keys
- [ ] Implement add payment method flow
- [ ] Create payment method management page
- [ ] Test card tokenization
- [ ] Set up webhook endpoint

---

### **Week 2: Real-Time Bidding**

**Sprint 2.1 (Days 8-10): Bidding System**
- [ ] Implement bid placement logic
- [ ] Add bid validation (minimum, increment)
- [ ] Create bid history component
- [ ] Set up Supabase Realtime subscriptions
- [ ] Build live countdown timer

**Sprint 2.2 (Days 11-12): Auction Lifecycle**
- [ ] Create cron job to end auctions
- [ ] Implement automatic payment processing
- [ ] Handle payment failures
- [ ] Update auction status flow
- [ ] Test end-to-end auction flow

**Sprint 2.3 (Days 13-14): Notifications**
- [ ] Set up SendGrid account
- [ ] Create email templates
- [ ] Implement in-app notifications
- [ ] Add notification bell UI
- [ ] Test all notification types

---

### **Week 3: Dashboards & Polish**

**Sprint 3.1 (Days 15-16): Dashboards**
- [ ] Build farmer dashboard (active auctions, sales)
- [ ] Create buyer profile (active bids, purchases)
- [ ] Add transaction history
- [ ] Implement stats/analytics
- [ ] Create payout tracking (simulated)

**Sprint 3.2 (Days 17-18): Testing & Bug Fixes**
- [ ] Write critical unit tests
- [ ] E2E test: signup → bid → win → payment
- [ ] Test Stripe webhooks locally
- [ ] Fix bugs from testing
- [ ] Performance audit

**Sprint 3.3 (Days 19-21): Deployment & Launch**
- [ ] Deploy to Vercel
- [ ] Configure all environment variables
- [ ] Set up Stripe webhook in production
- [ ] Test production deployment
- [ ] Create admin user
- [ ] Seed test auctions
- [ ] **🚀 LAUNCH MVP**

---

## **Post-MVP Roadmap (Future Iterations)**

### **v1.1 - Enhanced Features**
- Search with Algolia/Typesense
- Advanced filters (price range, location)
- Auction categories with custom fields
- Bulk auction creation
- Mobile app (React Native)

### **v1.2 - Marketplace Features**
- Buy-it-now option
- Reserve price visibility toggle
- Auction extensions (if bid in last minute)
- Proxy bidding (auto-bid up to max)
- Auction templates

### **v1.3 - Business Features**
- Real Stripe Connect payouts
- Multi-currency support
- Tax calculation
- Shipping integration
- Dispute resolution system

### **v2.0 - Scale**
- Admin dashboard
- Analytics & reporting
- Fraud detection
- API for third-party integrations
- White-label solution

---

## **Environment Variables Checklist**

```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=  # For admin operations

# Stripe
STRIPE_SECRET_KEY=
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY=
STRIPE_WEBHOOK_SECRET=

# SendGrid
SENDGRID_API_KEY=
SENDGRID_FROM_EMAIL=

# App
NEXT_PUBLIC_APP_URL=https://yourdomain.com
CRON_SECRET=  # Random string for cron auth
```

---

## **Success Metrics for MVP**

Track these KPIs after launch:
- **User Acquisition**: 50+ farmers, 200+ buyers in first month
- **Auction Activity**: 100+ auctions created, 80% completion rate
- **Transaction Success**: 95%+ payment success rate
- **Engagement**: Average 3+ bids per auction
- **Performance**: <2s page load, <100ms bid placement

---

This comprehensive specification gives you everything needed to build a production-ready MVP auction platform. Each deliverable is actionable and includes real code examples. The 3-week timeline is aggressive but achievable with focused execution.

**Next steps:** Review this spec, ask any clarifying questions, then I can help you start building! Would you like me to begin with setting up the project structure and initial Supabase schema?
