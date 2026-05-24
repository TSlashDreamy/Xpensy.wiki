> [!NOTE] 
> The entire architecture relies on one clever trick: instead of separating your personal expenses and group expenses into two different tables, they live in the exact same table (`expenses`). Whether an expense is private or shared depends entirely on whether it is linked to a **Jar**.

## 1. `profiles` Table (The Users)
Supabase handles core authentication (emails, passwords, tokens) in a hidden, secure internal schema (`auth.users`). However, you cannot easily join tables to that internal schema.

- Why it’s here: The `public.profiles` table acts as a bridge. It mirrors the users from Supabase Auth so you can store public-facing data like `display_name` or an `avatar_url`.
- The Connection: The `id` is a `UUID` that explicitly references `auth.users(id)`. When a user deletes their account, `ON DELETE CASCADE` ensures their profile is cleaned up automatically.

## 2. `jars` Table (The Shared Spaces)
A "Jar" is simply a container for shared expenses (e.g., "Apartment Bills", "Road Trip").

- Why it’s here: It acts as the anchor for groups. It keeps track of the name of the jar, when it was made, and who created it (`created_by`).
- If you are just tracking personal expenses, you don't even need to touch this table.

## 3. `jar_members` Table (The Access Control)
This is a **Join Table** (or junction table) that handles a Many-to-Many relationship. A single user can be a member of multiple Jars, and a single Jar can have multiple users.

- Why it’s here: It lists who has permission to view or add expenses to a specific Jar.
- The Structure: It pairs a `jar_id` with a `user_id`. By setting the `PRIMARY KEY` to be the combination of both columns (`jar_id`, `user_id`), you guarantee a user cannot accidentally be added to the exact same Jar twice.

## 4. `expenses` Table (The Ledger)
This is the heart of Xpesny. It records every financial transaction.

- `amount NUMERIC(12, 2)`: Crucial detail. Never use floating-point numbers (`float`, `real`) for money because computers suffer from rounding errors with decimals (e.g., `0.1 + 0.2` becoming `0.30000000000000004`). `NUMERIC(12,2)` guarantees exact decimal precision up to 12 digits total, with 2 decimal places.
- `user_id`: Tracks exactly who created/paid the expense, regardless of whether it's solo or shared.
- `jar_id (Nullable)`: **This is the secret sauce**. If a user adds a personal expense (like buying a coffee), `jar_id` is saved as `NULL`. If a user adds an expense to a shared Jar (like buying groceries for the house), `jar_id` stores the specific ID of that Jar.

# How the UI Queries This Data
Because the database is normalized this way, writing the frontend logic becomes incredibly clean. You only need two primary queries to power the whole application:

## Case A: The Personal Dashboard
When a user opens their private dashboard, you want to show only their personal solo expenses.

```sql
SELECT * FROM expenses 
WHERE user_id = 'current_user_id' 
  AND jar_id IS NULL; -- Filters out any group expenses
```

## Case B: Inside a Specific "Jar"
When a user clicks on their "Trip to Georgia" Jar, you want to show all expenses associated with that jar, regardless of who paid for it.

```sql
SELECT * FROM expenses 
WHERE jar_id = 'georgia_jar_id'; -- Shows everyone's additions to this jar
```

# The Security Layer (Row Level Security - RLS)
Because PostgreSQL is running inside Supabase, you can write security rules directly on these tables. For example, you can write an RLS policy for the `expenses` table that says:

"Allow a user to read a row only if `expenses.user_id` matches their own ID OR if `expenses.jar_id` matches a jar they are a member of in the `jar_members` table."

This ensures that even if someone intercepts your API or tries to guess a Jar ID, Supabase will reject the request at the database level if they aren't authorized members.
