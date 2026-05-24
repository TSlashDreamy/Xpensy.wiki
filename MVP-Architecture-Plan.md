# Xpesny — MVP Architecture & Implementation Plan

Welcome to the architectural specification and implementation roadmap for **Xpesny**, a modern expense tracking application optimized for both individual use and shared micro-groups called **"Jars"**.

This document outlines the core technical architecture, relational database schema, validation layer, and procedural execution roadmap for the Minimum Viable Product (MVP).

---

## 1. Tech Stack & Infrastructure

- **Frontend & Meta-Framework:** Next.js (App Router), React, TypeScript
- **Styling:** Tailwind CSS, shadcn
- **Backend-as-a-Service (BaaS):** Supabase (Postgres Database, GoTrue Auth, Postgres Changes for Real-time WebSockets)
- **Validation Layer:** Zod (Runtime type-checking and form sanitation)

---

## 2. Database Schema (PostgreSQL / Supabase)

To support seamless switching between private solo expenses and collaborative Jars, the schema minimizes complex splitting arithmetic and handles multi-tenancy via a **nullable relational relationship** on the `expenses` table.

```sql
-- 1. PROFILES (Extends Supabase Auth)
CREATE TABLE public.profiles (
    id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
    display_name TEXT NOT NULL,
    avatar_url TEXT,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT TIMEZONE('utc'::text, NOW()) NOT NULL
);

-- 2. JARS (Shared Groups)
CREATE TABLE public.jars (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name TEXT NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT TIMEZONE('utc'::text, NOW()) NOT NULL,
    created_by UUID NOT NULL REFERENCES public.profiles(id) ON DELETE SET NULL
);

-- 3. JAR MEMBERS (Many-to-Many Join Table)
CREATE TABLE public.jar_members (
    jar_id UUID NOT NULL REFERENCES public.jars(id) ON DELETE CASCADE,
    user_id UUID NOT NULL REFERENCES public.profiles(id) ON DELETE CASCADE,
    joined_at TIMESTAMP WITH TIME ZONE DEFAULT TIMEZONE('utc'::text, NOW()) NOT NULL,
    PRIMARY KEY (jar_id, user_id)
);

-- 4. EXPENSES (Solo if jar_id is NULL)
CREATE TABLE public.expenses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    amount NUMERIC(12, 2) NOT NULL CHECK (amount > 0),
    description TEXT NOT NULL,
    category TEXT NOT NULL DEFAULT 'General',
    user_id UUID NOT NULL REFERENCES public.profiles(id) ON DELETE CASCADE,
    jar_id UUID REFERENCES public.jars(id) ON DELETE CASCADE, -- NULL means Personal/Solo
    created_at TIMESTAMP WITH TIME ZONE DEFAULT TIMEZONE('utc'::text, NOW()) NOT NULL
);

-- Row Level Security (RLS) Triggers & Basic Policies
ALTER TABLE public.profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.jars ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.jar_members ENABLE ROW LEVEL SECURITY;
ALTER TABLE public.expenses ENABLE ROW LEVEL SECURITY;
```

## 3. Data Validation & Schema Definition (Zod)

This Zod schema performs deep sanitation. It transforms the client-side string inputs (typical of standard web form fields) into structured, strict primitives suitable for a database transaction.

```ts
// src/lib/validations/expense.ts
import { z } from "zod";

export const expenseCategories = [
  "Food & Drinks",
  "Rent & Utilities",
  "Entertainment",
  "Transport",
  "Shopping",
  "General"
] as const;

export const createExpenseSchema = z.object({
  amount: z
    .string()
    .min(1, "Amount is required")
    .refine((val) => !isNaN(Number(val)), "Must be a valid number")
    .transform((val) => Number(val))
    .refine((val) => val > 0, "Amount must be greater than 0"),
    
  description: z
    .string()
    .min(3, "Description must be at least 3 characters long")
    .max(100, "Description cannot exceed 100 characters")
    .trim(),
    
  category: z
    .enum(expenseCategories, {
      errorMap: () => ({ message: "Please select a valid category" }),
    }),
    
  jarId: z
    .string()
    .uuid("Invalid Jar reference")
    .nullable()
    .optional(),
});

export type CreateExpenseInput = z.infer<typeof createExpenseSchema>;
```

## 4. Next.js Server Action Implementation

The Next.js Server Action executes exclusively on the server side, acting as a secure gateway that applies Zod schemas, extracts authentication states safely via cookies, and directly provisions data into Supabase.

```ts
// src/app/actions/expenses.ts
"use server";

import { revalidatePath } from "next/cache";
import { createClient } from "@/utils/supabase/server"; // Standard Supabase SSR client setup
import { createExpenseSchema } from "@/lib/validations/expense";

export interface ActionResponse {
  success: boolean;
  message: string;
  errors?: Record<string, string[]>;
}

export async function createExpenseAction(formData: FormData): Promise<ActionResponse> {
  const supabase = await createClient();

  // 1. Verify User Session Security
  const { data: { user }, error: authError } = await supabase.auth.getUser();
  if (authError || !user) {
    return { success: false, message: "Unauthorized. Please log in." };
  }

  // 2. Extract Data & Apply Schema Boundaries
  const rawFields = {
    amount: formData.get("amount"),
    description: formData.get("description"),
    category: formData.get("category"),
    jarId: formData.get("jarId") || null,
  };

  const validationResult = createExpenseSchema.safeParse(rawFields);

  if (!validationResult.success) {
    return {
      success: false,
      message: "Validation failed.",
      errors: validationResult.error.flatten().fieldErrors,
    };
  }

  const validatedData = validationResult.data;

  // 3. Optional Multi-tenant Check (If adding to a shared Jar)
  if (validatedData.jarId) {
    const { data: participation, error: membershipError } = await supabase
      .from("jar_members")
      .select("jar_id")
      .eq("jar_id", validatedData.jarId)
      .eq("user_id", user.id)
      .single();

    if (membershipError || !participation) {
      return {
        success: false,
        message: "Access Denied: You are not a member of this Jar.",
      };
    }
  }

  // 4. Data Layer Insertion
  const { error: dbError } = await supabase.from("expenses").insert({
    amount: validatedData.amount,
    description: validatedData.description,
    category: validatedData.category,
    user_id: user.id,
    jar_id: validatedData.jarId || null,
  });

  if (dbError) {
    console.error("Database Error:", dbError);
    return { success: false, message: "Failed to persist ledger transaction to database." };
  }

  // 5. Invalidate Router Caches to Force UI Update
  revalidatePath("/dashboard");
  if (validatedData.jarId) {
    revalidatePath(`/jars/${validatedData.jarId}`);
  }

  return { success: true, message: "Expense recorded successfully." };
}
```

## 5. Development Phases Roadmap

### Phase 1: Environment Setup & Foundation
- [ ] Initialize Next.js app with --typescript and Tailwind configuration.
- [ ] Spin up Supabase local environment / remote instance.
- [ ] Deploy table migrations and enable Row Level Security (RLS).
- [ ] Write DB trigger functionality syncing auth.users additions into public.profiles.
### Phase 2: Core Authentication
- [ ] Integrate @supabase/ssr middleware to manage sessions across server/client components.
- [ ] Construct custom Auth pages (Sign In, Magic Link distribution).
- [ ] Implement an onboarding user profile edit page (display_name).
### Phase 3: Individual Tracking Engine (Solo Mode)
- [ ] Render primary user Dashboard view fetching expenses where jar_id IS NULL.
- [ ] Incorporate form tracking paired with our Zod-validated createExpenseAction.
- [ ] Render transaction log lists with date grouping metrics.
### Phase 4: Shared Collaborative "Jars"
- [ ] Implement "New Jar Setup" mechanics (auto-creates row and inputs user as explicit member).
- [ ] Build basic Invite mechanism (add member row by targeting matching email string).
- [ ] Setup Jar routes (/jars/[id]) filtering expenses strictly mapping back to that parent ID.
### Phase 5: Real-time Synchronizations
- [ ] Attach supabase.channel() client hooks on the shared Jar views.
- [ ] Implement real-time listeners appending additions automatically into browser views.
- [ ] Apply optimistic state rendering patterns to prevent latency feedback.
