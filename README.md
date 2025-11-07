# Expenditure Finance Backend

## 🚀 Overview

Complete backend API and database infrastructure for the **Sri Venkateswara Enterprises Expenditure Finance Management System**. Built with Supabase PostgreSQL, featuring REST APIs, real-time capabilities, authentication, and row-level security.

## 📋 Features

- ✅ **PostgreSQL Database** with 4 normalized tables
- ✅ **Auto-generated REST APIs** for all CRUD operations
- ✅ **Email/Password Authentication** with JWT tokens
- ✅ **Row Level Security (RLS)** policies for data protection
- ✅ **Real-time subscriptions** for live data updates
- ✅ **Sample data** pre-populated for testing

## 🗄️ Database Schema

### Tables

#### 1. **organizations**
- `id` (UUID) - Primary key
- `name` (VARCHAR) - Organization name
- `code` (VARCHAR) - Unique organization code
- `created_at`, `updated_at` (TIMESTAMP)

#### 2. **users**
- `id` (UUID) - Primary key
- `email` (VARCHAR) - Unique email
- `phone` (VARCHAR)
- `full_name` (VARCHAR)
- `role` (ENUM) - admin, accountant, manager, user
- `organization_id` (UUID) - Foreign key to organizations
- `is_active` (BOOLEAN)
- `created_at`, `updated_at` (TIMESTAMP)

#### 3. **expense_categories**
- `id` (UUID) - Primary key
- `name` (VARCHAR)
- `description` (TEXT)
- `created_at`, `updated_at` (TIMESTAMP)

#### 4. **expenses**
- `id` (UUID) - Primary key
- `amount` (NUMERIC) - Expense amount
- `category_id` (UUID) - Foreign key to expense_categories
- `description` (TEXT)
- `expense_date` (DATE)
- `user_id` (UUID) - Foreign key to users
- `organization_id` (UUID) - Foreign key to organizations
- `status` (ENUM) - pending, approved, rejected
- `receipt_url` (TEXT)
- `approved_by`, `approved_at` (UUID, TIMESTAMP)
- `created_at`, `updated_at` (TIMESTAMP)

## 🔐 Security

### Row Level Security Policies

1. **Users can view their own data**
   ```sql
   CREATE POLICY "Users can view their own data" ON users
     FOR SELECT USING (auth.uid() = id);
   ```

2. **Users can view all expenses**
   ```sql
   CREATE POLICY "Users can view expenses" ON expenses
     FOR SELECT USING (true);
   ```

3. **Users can create expenses**
   ```sql
   CREATE POLICY "Users can create expenses" ON expenses
     FOR INSERT WITH CHECK (auth.uid() = user_id);
   ```

## 🔧 API Configuration

### Supabase Project Details

```env
SUPABASE_URL=https://dyvcwupcliycezsvsapo.supabase.co
SUPABASE_ANON_KEY=<Your Anon Key from Supabase Dashboard>
PROJECT_ID=dyvcwupcliycezsvsapo
```

### Getting API Keys

1. Go to [Supabase Dashboard](https://supabase.com/dashboard/project/dyvcwupcliycezsvsapo/settings/api-keys)
2. Copy the **anon/public** key (safe for client-side use)
3. Never expose the **service_role** key in client code

## 💻 Frontend Integration

### Installation

```bash
npm install @supabase/supabase-js
```

### Initialize Supabase Client

```javascript
import { createClient } from '@supabase/supabase-js'

const supabaseUrl = 'https://dyvcwupcliycezsvsapo.supabase.co'
const supabaseAnonKey = 'YOUR_ANON_KEY_HERE'

export const supabase = createClient(supabaseUrl, supabaseAnonKey)
```

### Authentication Examples

#### Sign Up
```javascript
const { data, error } = await supabase.auth.signUp({
  email: 'user@example.com',
  password: 'securePassword123'
})
```

#### Sign In
```javascript
const { data, error } = await supabase.auth.signInWithPassword({
  email: 'user@example.com',
  password: 'securePassword123'
})
```

#### Sign Out
```javascript
const { error } = await supabase.auth.signOut()
```

### Database Operations

#### Fetch All Expenses
```javascript
const { data, error } = await supabase
  .from('expenses')
  .select(`
    *,
    expense_categories(name),
    users(full_name)
  `)
  .order('expense_date', { ascending: false })
```

#### Create New Expense
```javascript
const { data, error } = await supabase
  .from('expenses')
  .insert({
    amount: 5000.00,
    category_id: 'category-uuid',
    description: 'Office supplies purchase',
    expense_date: '2025-11-07',
    status: 'pending'
  })
```

#### Update Expense Status
```javascript
const { data, error } = await supabase
  .from('expenses')
  .update({ status: 'approved' })
  .eq('id', 'expense-uuid')
```

#### Delete Expense
```javascript
const { data, error } = await supabase
  .from('expenses')
  .delete()
  .eq('id', 'expense-uuid')
```

### Real-time Subscriptions

```javascript
// Subscribe to expense changes
const subscription = supabase
  .channel('expenses-changes')
  .on(
    'postgres_changes',
    {
      event: '*',
      schema: 'public',
      table: 'expenses'
    },
    (payload) => {
      console.log('Change detected:', payload)
      // Update UI with new data
    }
  )
  .subscribe()
```

## 📦 Sample Data

### Pre-populated Data

**Organization:**
- Sri Venkateswara Enterprises (Code: SVE001)

**Expense Categories:**
1. Utilities
2. Travel
3. Salaries
4. Office Supplies

## 🚀 Deployment

### Database Setup

1. Create a Supabase account at https://supabase.com
2. Create a new project
3. Run the SQL schema from `database/schema.sql`
4. Enable Row Level Security
5. Configure authentication providers

### Environment Variables

Create `.env.local` file in your frontend:

```env
NEXT_PUBLIC_SUPABASE_URL=https://dyvcwupcliycezsvsapo.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key-here
```

## 📚 API Documentation

Full API documentation available at:
https://supabase.com/dashboard/project/dyvcwupcliycezsvsapo/api

## 🔗 Related Links

- **Supabase Dashboard:** https://supabase.com/dashboard/project/dyvcwupcliycezsvsapo
- **Database Editor:** https://supabase.com/dashboard/project/dyvcwupcliycezsvsapo/editor
- **API Docs:** https://supabase.com/dashboard/project/dyvcwupcliycezsvsapo/api
- **Authentication:** https://supabase.com/dashboard/project/dyvcwupcliycezsvsapo/auth/users

## 🛠️ Tech Stack

- **Database:** PostgreSQL (Supabase)
- **API:** Auto-generated REST APIs (PostgREST)
- **Authentication:** Supabase Auth (JWT)
- **Real-time:** Supabase Realtime
- **Security:** Row Level Security (RLS)

## 📝 License

Private repository for Sri Venkateswara Enterprises

## 👥 Developer

Developed by manisriviswa

---

**Last Updated:** November 2025
**Status:** ✅ Production Ready
