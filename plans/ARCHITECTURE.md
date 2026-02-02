# AutoVibe Poster - Architecture Overview

## System Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              Client (Browser)                               │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────────────────┐ │
│  │   Login/Signup  │  │    Dashboard    │  │    Content Generator        │ │
│  │   Pages         │  │    Pages        │  │    Form & Previews          │ │
│  └────────┬────────┘  └────────┬────────┘  └─────────────┬───────────────┘ │
│           │                    │                         │                 │
│           └────────────────────┴─────────────────────────┘                 │
│                              │                                              │
│                    ┌─────────┴─────────┐                                   │
│                    │  React Components │                                   │
│                    │  - Sidebar        │                                   │
│                    │  - Forms          │                                   │
│                    │  - Cards          │                                   │
│                    └─────────┬─────────┘                                   │
└──────────────────────────────┼──────────────────────────────────────────────┘
                               │
                               │ HTTP / Server Actions
                               ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Next.js 16 App Router                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                         Server Components                            │   │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐  ┌──────────┐ │   │
│  │  │  Dashboard   │  │   Generate   │  │   History    │  │ Settings │ │   │
│  │  │  Page        │  │   Page       │  │   Page       │  │  Page    │ │   │
│  │  └──────┬───────┘  └──────┬───────┘  └──────┬───────┘  └────┬─────┘ │   │
│  │         │                 │                 │               │       │   │
│  │         └─────────────────┴─────────────────┴───────────────┘       │   │
│  │                              │                                       │   │
│  │                    ┌─────────┴─────────┐                             │   │
│  │                    │  Supabase Server  │                             │   │
│  │                    │  Client           │                             │   │
│  │                    └─────────┬─────────┘                             │   │
│  └──────────────────────────────┼───────────────────────────────────────┘   │
│                                 │                                           │
│  ┌──────────────────────────────┼───────────────────────────────────────┐   │
│  │                         API Routes                                     │   │
│  │  ┌─────────────────┐  ┌─────┴──────────┐  ┌────────────────────────┐ │   │
│  │  │  /api/generate  │  │ /api/auth/*    │  │   Moonshot AI API      │ │   │
│  │  │  POST           │  │ OAuth Callbacks│  │   (External)           │ │   │
│  │  └─────────────────┘  └────────────────┘  └────────────────────────┘ │   │
│  └──────────────────────────────────────────────────────────────────────┘   │
└───────────────────────────────┬─────────────────────────────────────────────┘
                                │
                                │ SQL / Auth
                                ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              Supabase Platform                              │
│  ┌─────────────────────────────┐  ┌─────────────────────────────────────┐  │
│  │       PostgreSQL            │  │           Auth                      │  │
│  │  ┌─────────────────────┐    │  │  ┌─────────────────────────────┐   │  │
│  │  │  profiles           │    │  │  │  Email/Password Auth        │   │  │
│  │  │  social_accounts    │    │  │  │  OAuth Providers (ready)    │   │  │
│  │  │  content_ideas      │    │  │  └─────────────────────────────┘   │  │
│  │  │  generated_posts    │    │  └─────────────────────────────────────┘  │
│  │  └─────────────────────┘    │                                           │
│  │                             │  ┌─────────────────────────────────────┐  │
│  │  Row Level Security (RLS)   │  │        Storage (optional)           │  │
│  │  - User isolation           │  │  - Profile images                   │  │
│  │  - Data protection          │  │  - Generated images                 │  │
│  │                             │  └─────────────────────────────────────┘  │
│  └─────────────────────────────┘                                           │
└─────────────────────────────────────────────────────────────────────────────┘
```

## Data Flow

### 1. User Authentication Flow

```
┌─────────┐     ┌──────────────┐     ┌─────────────┐     ┌─────────────┐
│  User   │────▶│  Login Form  │────▶│  Supabase   │────▶│  Dashboard  │
│         │     │  (Client)    │     │  Auth       │     │  Redirect   │
└─────────┘     └──────────────┘     └─────────────┘     └─────────────┘
                                           │
                                           ▼
                                    ┌─────────────┐
                                    │  Profile    │
                                    │  Created    │
                                    │  (Trigger)  │
                                    └─────────────┘
```

### 2. Content Generation Flow

```
┌─────────┐     ┌──────────────┐     ┌─────────────┐     ┌─────────────┐
│  User   │────▶│  Generate    │────▶│  API Route  │────▶│  Save Idea  │
│         │     │  Form         │     │  /generate  │     │  to DB      │
└─────────┘     └──────────────┘     └──────┬──────┘     └─────────────┘
                                            │
                                            ▼
                              ┌─────────────────────────┐
                              │   Moonshot AI API       │
                              │   - Platform prompts    │
                              │   - Content generation  │
                              │   - Image prompts       │
                              └───────────┬─────────────┘
                                          │
                                          ▼
                              ┌─────────────────────────┐
                              │   Save Generated Posts  │
                              │   Return to Client      │
                              └───────────┬─────────────┘
                                          │
                                          ▼
                              ┌─────────────────────────┐
                              │   Display Previews      │
                              │   - Edit                │
                              │   - Copy                │
                              └─────────────────────────┘
```

### 3. OAuth Connection Flow (Ready for Implementation)

```
┌─────────┐     ┌──────────────┐     ┌─────────────┐     ┌─────────────┐
│  User   │────▶│  Connect     │────▶│  OAuth      │────▶│  Platform   │
│         │     │  Button       │     │  Popup      │     │  Auth Page  │
└─────────┘     └──────────────┘     └─────────────┘     └──────┬──────┘
                                                                  │
                                                                  ▼
┌─────────┐     ┌──────────────┐     ┌─────────────┐     ┌─────────────┐
│  User   │◀────│  Dashboard    │◀────│  Callback   │◀────│  Redirect   │
│         │     │  (Connected)  │     │  Handler    │     │  with Code  │
└─────────┘     └──────────────┘     └─────────────┘     └─────────────┘
                                            │
                                            ▼
                                    ┌─────────────┐
                                    │  Exchange   │
                                    │  Token      │
                                    └─────────────┘
```

## Component Hierarchy

```
RootLayout (dark theme)
│
├── (auth) layout
│   ├── login/page.tsx
│   └── signup/page.tsx
│
├── (dashboard) layout
│   ├── Sidebar
│   │   ├── Logo
│   │   ├── NavItems
│   │   └── Logout Button
│   │
│   ├── dashboard/page.tsx
│   │   ├── DashboardStats
│   │   ├── RecentIdeas
│   │   └── ConnectedAccounts
│   │
│   ├── generate/page.tsx
│   │   └── GenerateForm
│   │       ├── PlatformSelector
│   │       └── GeneratedPosts
│   │
│   ├── history/page.tsx
│   │   └── HistoryList
│   │
│   └── settings/page.tsx
│       └── AccountConnections
│
└── api/
    ├── generate/route.ts
    └── auth/[platform]/callback/route.ts
```

## Database Relationships

```
┌─────────────────┐         ┌──────────────────┐
│     auth.users  │◀────────│     profiles     │
│  (Supabase Auth)│  1:1    │  (Extended data) │
└─────────────────┘         └────────┬─────────┘
                                     │
                                     │ 1:N
                                     ▼
┌─────────────────┐         ┌──────────────────┐
│  generated_posts│◀────────│   content_ideas  │
│                 │  N:1    │                  │
└─────────────────┘         └────────┬─────────┘
                                     │
                                     │ 1:N
                                     ▼
                            ┌──────────────────┐
                            │  social_accounts │
                            │                  │
                            └──────────────────┘
```

## Key Design Decisions

### 1. Route Groups
- `(auth)` - Authentication pages without sidebar
- `(dashboard)` - Protected pages with sidebar layout

### 2. Server vs Client Components
- **Server Components**: Dashboard pages, data fetching
- **Client Components**: Forms, interactive elements, animations

### 3. State Management
- Supabase for persistent data
- React useState for local form state
- URL params for OAuth state

### 4. Security
- Row Level Security (RLS) on all tables
- Middleware for route protection
- Environment variables for secrets

### 5. AI Integration
- Moonshot AI for content generation
- Platform-specific prompts
- Image prompt generation

## File Organization Principles

```
app/                    # Next.js App Router
├── (group)/            # Route groups for layout organization
├── api/                # API routes
│   └── [feature]/      # Feature-based organization
├── layout.tsx          # Root layout
└── page.tsx            # Root page

components/             # React components
├── [feature]/          # Feature-based folders
│   └── Component.tsx   # PascalCase component files
├── shared/             # Shared components
└── ui/                 # UI primitive components

lib/                    # Utility libraries
├── [service].ts        # Service integrations
├── utils.ts            # Helper functions
└── [folder]/           # Organized utilities

types/                  # TypeScript definitions
└── index.ts            # Centralized exports

supabase/               # Database
└── migrations/         # SQL migrations
```

## Performance Considerations

1. **Server Components** for initial data fetching
2. **Streaming** with Suspense boundaries
3. **Image optimization** disabled for static export (configurable)
4. **Minimal JavaScript** on initial load
5. **Efficient queries** with proper indexing

## Scalability Points

1. **Database**: Supabase handles scaling automatically
2. **AI API**: Moonshot AI rate limits apply
3. **OAuth**: Platform-specific rate limits
4. **File Storage**: Optional Supabase Storage for images
