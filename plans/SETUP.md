# AutoVibe Poster - Setup Guide

## Prerequisites

- Node.js 18+ 
- npm or pnpm
- A Supabase account (free tier works)
- A Moonshot AI API key

## Step-by-Step Setup

### 1. Clone and Install

```bash
cd my-app
npm install
```

### 2. Set Up Supabase

1. Go to [supabase.com](https://supabase.com) and create a new project
2. Once created, go to Project Settings > API
3. Copy the `URL` and `anon public` key
4. Create `.env.local` file:

```bash
cp plans/.env.example .env.local
```

5. Add your Supabase credentials to `.env.local`:

```
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

### 3. Run Database Migrations

1. In Supabase Dashboard, go to SQL Editor
2. Create a new query
3. Copy the contents of `supabase/migrations/001_initial_schema.sql`
4. Run the query

This creates:
- `profiles` table (extends auth.users)
- `social_accounts` table
- `content_ideas` table
- `generated_posts` table
- Row Level Security policies

### 4. Set Up Moonshot AI

1. Go to [Moonshot AI Platform](https://platform.moonshot.cn/)
2. Create an account and get an API key
3. Add to `.env.local`:

```
MOONSHOT_API_KEY=your-moonshot-api-key
```

### 5. Configure Application URL

Add to `.env.local`:

```
NEXT_PUBLIC_APP_URL=http://localhost:3000
```

For production, change this to your deployed URL.

### 6. Run Development Server

```bash
npm run dev
```

Visit `http://localhost:3000` - you'll be redirected to the login page.

### 7. Create Your First Account

1. Click "Sign up" and create an account
2. You'll be redirected to the dashboard
3. Start generating content!

## Optional: OAuth Setup for Social Accounts

To enable connecting real social media accounts:

### Facebook/Instagram

1. Go to [Meta for Developers](https://developers.facebook.com/)
2. Create a new app
3. Add Facebook Login product
4. Configure OAuth redirect URI: `http://localhost:3000/api/auth/facebook/callback`
5. Copy App ID and App Secret to `.env.local`

### X (Twitter)

1. Go to [Twitter Developer Portal](https://developer.twitter.com/)
2. Create a new project and app
3. Configure OAuth 2.0 redirect URI: `http://localhost:3000/api/auth/twitter/callback`
4. Copy Client ID and Client Secret to `.env.local`

### YouTube

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project
3. Enable YouTube Data API v3
4. Configure OAuth consent screen
5. Create OAuth 2.0 credentials
6. Add redirect URI: `http://localhost:3000/api/auth/youtube/callback`
7. Copy Client ID and Client Secret to `.env.local`

### Update OAuth Callback Handlers

The OAuth callback handlers in `app/api/auth/[platform]/callback/route.ts` are currently stubs. To make them functional, implement the token exchange logic:

1. Exchange the authorization code for an access token
2. Fetch user profile from the platform
3. Save tokens to the `social_accounts` table

## Troubleshooting

### "Missing Supabase environment variables"

Make sure `.env.local` exists and contains the correct Supabase URL and anon key.

### "Moonshot API error"

Check that your `MOONSHOT_API_KEY` is valid and has sufficient quota.

### Database errors

Ensure all migrations have been run in the Supabase SQL Editor.

### Build errors

```bash
npm run build
```

Check for any TypeScript or linting errors.

## Production Deployment

### Vercel

1. Push code to GitHub
2. Import project in Vercel
3. Add environment variables in Vercel dashboard
4. Deploy

### Other Platforms

1. Build the project: `npm run build`
2. Set all environment variables
3. Start the server: `npm start`

Make sure to update `NEXT_PUBLIC_APP_URL` to your production URL.
