# AutoVibe Poster - Full-Stack Social Media Content Generator

A modern, AI-powered social media content generation platform built with Next.js 16, Supabase, and Moonshot AI.

## Features

- **User Authentication**: Email/password signup and login with Supabase Auth
- **Social Account Management**: Connect Facebook, X (Twitter), Instagram, and YouTube accounts (OAuth-ready structure)
- **AI Content Generation**: Generate platform-optimized content using Moonshot AI (GPT models)
- **Dashboard**: View stats, recent ideas, and connected accounts
- **Content History**: Browse and manage all generated content
- **Responsive Dark Mode UI**: Modern, vibey interface with animations

## Tech Stack

- **Frontend**: Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS v4
- **Backend**: Next.js API Routes, Supabase
- **Database**: PostgreSQL (via Supabase)
- **AI**: Moonshot AI API (GPT models)
- **Animations**: Framer Motion
- **Icons**: Lucide React

## Project Structure

```
my-app/
├── app/                          # Next.js App Router
│   ├── (auth)/                   # Auth route group
│   │   ├── login/                # Login page
│   │   ├── signup/               # Signup page
│   │   └── callback/             # OAuth callbacks
│   ├── (dashboard)/              # Dashboard route group
│   │   ├── dashboard/            # Main dashboard
│   │   ├── generate/             # Content generation
│   │   ├── history/              # Content history
│   │   └── settings/             # Account settings
│   ├── api/                      # API routes
│   │   ├── auth/                 # OAuth callback handlers
│   │   │   ├── facebook/callback/
│   │   │   ├── instagram/callback/
│   │   │   ├── twitter/callback/
│   │   │   └── youtube/callback/
│   │   ├── generate/             # Content generation API
│   │   └── posts/                # Posts management API
│   ├── layout.tsx                # Root layout
│   ├── page.tsx                  # Root page (redirects to dashboard)
│   └── globals.css               # Global styles
├── components/                   # React components
│   ├── auth/                     # Auth components
│   ├── dashboard/                # Dashboard components
│   │   ├── AccountConnections.tsx
│   │   ├── ConnectedAccounts.tsx
│   │   ├── DashboardStats.tsx
│   │   ├── HistoryList.tsx
│   │   ├── RecentIdeas.tsx
│   │   └── Sidebar.tsx
│   ├── generate/                 # Generation components
│   │   ├── GeneratedPosts.tsx
│   │   ├── GenerateForm.tsx
│   │   └── PlatformSelector.tsx
│   ├── shared/                   # Shared components
│   └── ui/                       # UI components
├── lib/                          # Utility libraries
│   ├── moonshot.ts               # Moonshot AI integration
│   ├── utils.ts                  # Utility functions
│   └── supabase/                 # Supabase clients
│       ├── client.ts             # Browser client
│       └── server.ts             # Server client
├── supabase/                     # Supabase migrations
│   └── migrations/
│       └── 001_initial_schema.sql
├── types/                        # TypeScript types
│   └── index.ts
├── middleware.ts                 # Auth middleware
├── next.config.ts                # Next.js config
├── package.json
├── tsconfig.json
└── README.md
```

## Database Schema

### Tables

1. **profiles** - User profiles (extends auth.users)
   - id, email, full_name, avatar_url, created_at, updated_at

2. **social_accounts** - Connected social media accounts
   - id, user_id, platform, account_name, access_token, refresh_token, expires_at, platform_user_id, is_active

3. **content_ideas** - Stored content ideas
   - id, user_id, idea, niche, created_at

4. **generated_posts** - AI-generated posts
   - id, idea_id, platform, content, hashtags, image_prompt, status, created_at, updated_at

### Row Level Security (RLS)

All tables have RLS policies ensuring users can only access their own data.

## API Routes

- `POST /api/generate` - Generate content for selected platforms
- `GET /api/auth/[platform]/callback` - OAuth callback handlers

## Environment Variables

See `.env.example` for required environment variables.

## Getting Started

1. Clone the repository
2. Install dependencies: `npm install`
3. Copy `.env.example` to `.env.local` and fill in values
4. Run Supabase migrations
5. Start development server: `npm run dev`

## OAuth Setup (Optional)

To enable social account connections, set up OAuth apps:

1. **Facebook/Instagram**: Meta for Developers
2. **X (Twitter)**: Twitter Developer Portal
3. **YouTube**: Google Cloud Console

Update OAuth callback handlers in `app/api/auth/[platform]/callback/route.ts` with actual token exchange logic.

## Deployment

Deploy to Vercel or any Next.js-compatible hosting platform. Ensure environment variables are configured in production.

## License

MIT
