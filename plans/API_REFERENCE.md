# AutoVibe Poster - API Reference

## Internal API Routes

### POST /api/generate

Generate AI content for selected social media platforms.

**Request Body:**
```json
{
  "idea": "string (required) - Content idea description",
  "niche": "string (required) - Content niche/topic",
  "platforms": "Platform[] (required) - Array of platforms"
}
```

**Platforms:** `facebook`, `twitter`, `instagram`, `youtube`

**Response:**
```json
{
  "posts": [
    {
      "platform": "twitter",
      "content": "Generated post content...",
      "hashtags": ["hashtag1", "hashtag2"],
      "image_prompt": "Image generation prompt..."
    }
  ]
}
```

**Error Responses:**
- `400` - Missing required fields
- `401` - Unauthorized (not logged in)
- `500` - Server error

---

### GET /api/auth/[platform]/callback

OAuth callback handlers for social account connections.

**Platforms:** `facebook`, `instagram`, `twitter`, `youtube`

**Query Parameters:**
- `code` - Authorization code from OAuth provider
- `state` - State parameter for security
- `error` - Error message (if OAuth failed)

**Behavior:**
- Redirects to `/settings?success=[platform]_connected` on success
- Redirects to `/settings?error=[message]` on failure

**Note:** These handlers are currently stubs. Implement actual token exchange for production use.

---

## Database Schema

### profiles

Extends `auth.users` with additional user data.

| Column | Type | Description |
|--------|------|-------------|
| id | UUID | Primary key, references auth.users(id) |
| email | TEXT | User email |
| full_name | TEXT | User's full name |
| avatar_url | TEXT | Profile image URL |
| created_at | TIMESTAMP | Creation timestamp |
| updated_at | TIMESTAMP | Last update timestamp |

### social_accounts

Connected social media accounts.

| Column | Type | Description |
|--------|------|-------------|
| id | UUID | Primary key |
| user_id | UUID | References profiles(id) |
| platform | TEXT | Platform name (facebook, twitter, instagram, youtube) |
| account_name | TEXT | Display name on platform |
| access_token | TEXT | OAuth access token |
| refresh_token | TEXT | OAuth refresh token (nullable) |
| expires_at | TIMESTAMP | Token expiration (nullable) |
| platform_user_id | TEXT | Platform's user ID (nullable) |
| is_active | BOOLEAN | Account connection status |
| created_at | TIMESTAMP | Creation timestamp |
| updated_at | TIMESTAMP | Last update timestamp |

### content_ideas

Stored content ideas.

| Column | Type | Description |
|--------|------|-------------|
| id | UUID | Primary key |
| user_id | UUID | References profiles(id) |
| idea | TEXT | Content idea description |
| niche | TEXT | Content niche/topic |
| created_at | TIMESTAMP | Creation timestamp |

### generated_posts

AI-generated posts.

| Column | Type | Description |
|--------|------|-------------|
| id | UUID | Primary key |
| idea_id | UUID | References content_ideas(id) |
| platform | TEXT | Target platform |
| content | TEXT | Generated content |
| hashtags | TEXT[] | Array of hashtags |
| image_prompt | TEXT | Image generation prompt (nullable) |
| status | TEXT | draft, edited, posted, scheduled |
| created_at | TIMESTAMP | Creation timestamp |
| updated_at | TIMESTAMP | Last update timestamp |

---

## TypeScript Types

### Platform

```typescript
type Platform = 'facebook' | 'twitter' | 'instagram' | 'youtube';
```

### Profile

```typescript
interface Profile {
  id: string;
  email: string;
  full_name: string | null;
  avatar_url: string | null;
  created_at: string;
  updated_at: string;
}
```

### SocialAccount

```typescript
interface SocialAccount {
  id: string;
  user_id: string;
  platform: Platform;
  account_name: string;
  access_token: string;
  refresh_token: string | null;
  expires_at: string | null;
  platform_user_id: string | null;
  is_active: boolean;
  created_at: string;
  updated_at: string;
}
```

### ContentIdea

```typescript
interface ContentIdea {
  id: string;
  user_id: string;
  idea: string;
  niche: string;
  created_at: string;
}
```

### GeneratedPost

```typescript
interface GeneratedPost {
  id: string;
  idea_id: string;
  platform: Platform;
  content: string;
  hashtags: string[];
  image_prompt: string | null;
  status: 'draft' | 'edited' | 'posted' | 'scheduled';
  created_at: string;
  updated_at: string;
}
```

### GenerateRequest

```typescript
interface GenerateRequest {
  idea: string;
  niche: string;
  platforms: Platform[];
}
```

### GenerateResponse

```typescript
interface GenerateResponse {
  posts: {
    platform: Platform;
    content: string;
    hashtags: string[];
    image_prompt: string;
  }[];
}
```

---

## External APIs

### Moonshot AI

Used for content generation.

**Endpoint:** `https://api.moonshot.cn/v1/chat/completions`

**Authentication:** Bearer token in Authorization header

**Model:** `kimi-k2.5` (configurable)

**Request Format:**
```json
{
  "model": "kimi-k2.5",
  "messages": [
    { "role": "system", "content": "..." },
    { "role": "user", "content": "..." }
  ],
  "temperature": 0.7,
  "max_tokens": 2000
}
```

**Environment Variable:** `MOONSHOT_API_KEY`

---

### OAuth Providers

#### Facebook Graph API

- **Auth URL:** `https://www.facebook.com/v18.0/dialog/oauth`
- **Token URL:** `https://graph.facebook.com/v18.0/oauth/access_token`
- **Scopes:** `pages_read_engagement`, `pages_manage_posts`, `instagram_basic`, `instagram_content_publish`

#### X (Twitter) API v2

- **Auth URL:** `https://twitter.com/i/oauth2/authorize`
- **Token URL:** `https://api.twitter.com/2/oauth2/token`
- **Scopes:** `tweet.read`, `tweet.write`, `users.read`

#### YouTube Data API v3

- **Auth URL:** `https://accounts.google.com/o/oauth2/v2/auth`
- **Token URL:** `https://oauth2.googleapis.com/token`
- **Scopes:** `https://www.googleapis.com/auth/youtube.readonly`

---

## RLS Policies

### profiles

- **SELECT:** Users can view own profile (`auth.uid() = id`)
- **UPDATE:** Users can update own profile (`auth.uid() = id`)

### social_accounts

- **SELECT:** Users can view own accounts (`auth.uid() = user_id`)
- **INSERT:** Users can insert own accounts (`auth.uid() = user_id`)
- **UPDATE:** Users can update own accounts (`auth.uid() = user_id`)
- **DELETE:** Users can delete own accounts (`auth.uid() = user_id`)

### content_ideas

- **SELECT:** Users can view own ideas (`auth.uid() = user_id`)
- **INSERT:** Users can insert own ideas (`auth.uid() = user_id`)
- **DELETE:** Users can delete own ideas (`auth.uid() = user_id`)

### generated_posts

- **SELECT:** Users can view posts for their ideas
- **INSERT:** Users can insert posts for their ideas
- **UPDATE:** Users can update posts for their ideas
- **DELETE:** Users can delete posts for their ideas

All generated_posts policies check via `content_ideas` table relationship.
