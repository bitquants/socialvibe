# Required APIs for AutoVibe Poster

## Required for Basic Functionality

### 1. Supabase (Required)
**Purpose**: Database, Authentication, and Backend

**Setup**:
1. Go to https://supabase.com
2. Create a free account
3. Create a new project
4. Get your project URL and anon key from Project Settings > API

**Environment Variables**:
```
NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
```

**Cost**: Free tier available (500MB database, 2GB bandwidth)

---

### 2. Moonshot AI (Required)
**Purpose**: AI content generation

**Setup**:
1. Go to https://platform.moonshot.cn/
2. Create an account
3. Generate an API key

**Environment Variable**:
```
MOONSHOT_API_KEY=your-moonshot-api-key
```

**Cost**: Pay-as-you-go based on token usage

---

## Optional for Social Media Posting

### 3. Meta/Facebook Graph API (Optional)
**Purpose**: Connect Facebook and Instagram accounts

**Setup**:
1. Go to https://developers.facebook.com/
2. Create a developer account
3. Create a new app
4. Add Facebook Login and Instagram Graph API products

**Environment Variables**:
```
FACEBOOK_APP_ID=your-app-id
FACEBOOK_APP_SECRET=your-app-secret
```

**Cost**: Free with rate limits

---

### 4. X (Twitter) API v2 (Optional)
**Purpose**: Connect X/Twitter accounts

**Setup**:
1. Go to https://developer.twitter.com/
2. Apply for developer access
3. Create a new project and app
4. Enable OAuth 2.0

**Environment Variables**:
```
TWITTER_CLIENT_ID=your-client-id
TWITTER_CLIENT_SECRET=your-client-secret
```

**Cost**: Free tier with rate limits

---

### 5. YouTube Data API v3 (Optional)
**Purpose**: Connect YouTube accounts

**Setup**:
1. Go to https://console.cloud.google.com/
2. Create a new project
3. Enable YouTube Data API v3
4. Create OAuth 2.0 credentials

**Environment Variables**:
```
YOUTUBE_CLIENT_ID=your-client-id
YOUTUBE_CLIENT_SECRET=your-client-secret
```

**Cost**: Free with quota limits

---

## Next Steps After Getting APIs

1. Update `.env.local` with your keys
2. Restart the development server
3. Create a Supabase account and run migrations
4. Test signup/login
5. Test content generation
6. (Optional) Set up OAuth apps for social connections
