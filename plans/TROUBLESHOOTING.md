# AutoVibe Poster - Troubleshooting Guide

## Common Issues

### Installation Issues

#### npm install fails

**Problem:** Dependencies fail to install

**Solutions:**
```bash
# Clear npm cache
npm cache clean --force

# Delete node_modules and reinstall
rm -rf node_modules package-lock.json
npm install

# Use legacy peer deps if needed
npm install --legacy-peer-deps
```

---

### Environment Variable Issues

#### "Missing Supabase environment variables"

**Problem:** Application can't connect to Supabase

**Solutions:**
1. Ensure `.env.local` exists in project root
2. Check variable names:
   ```
   NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
   ```
3. Restart development server after changes
4. Verify values from Supabase Dashboard > Project Settings > API

#### "MOONSHOT_API_KEY is not configured"

**Problem:** AI generation fails

**Solutions:**
1. Add to `.env.local`:
   ```
   MOONSHOT_API_KEY=your-moonshot-api-key
   ```
2. Get API key from https://platform.moonshot.cn/
3. Restart development server

---

### Database Issues

#### Tables don't exist

**Problem:** Database queries fail with "relation does not exist"

**Solutions:**
1. Go to Supabase Dashboard > SQL Editor
2. Run the migration file: `supabase/migrations/001_initial_schema.sql`
3. Verify tables exist in Table Editor

#### RLS policy violations

**Problem:** "new row violates row-level security policy"

**Solutions:**
1. Ensure user is authenticated
2. Check that RLS policies are enabled
3. Verify policy conditions match your use case
4. Temporarily disable RLS for debugging (not recommended for production)

#### Foreign key violations

**Problem:** Cannot insert data due to FK constraints

**Solutions:**
1. Ensure parent records exist first
2. Check UUID formats match
3. Verify user_id matches authenticated user

---

### Authentication Issues

#### "Invalid login credentials"

**Problem:** Can't sign in

**Solutions:**
1. Check email/password are correct
2. Verify email confirmation (if enabled)
3. Check Supabase Auth settings for email confirmation requirements
4. Try password reset if needed

#### "User already registered"

**Problem:** Can't sign up

**Solutions:**
1. Use a different email address
2. Try signing in instead
3. Check if email confirmation is pending

#### Session not persisting

**Problem:** User keeps getting logged out

**Solutions:**
1. Check browser cookie settings
2. Ensure Supabase client is properly initialized
3. Verify middleware is not blocking session refresh
4. Check for errors in browser console

---

### Build Issues

#### TypeScript errors

**Problem:** Build fails with type errors

**Solutions:**
```bash
# Check types
npx tsc --noEmit

# Fix specific files
# Update types in types/index.ts
```

#### Module not found

**Problem:** Import errors

**Solutions:**
1. Check import paths use `@/` alias
2. Verify file exists at specified path
3. Check case sensitivity in imports
4. Ensure file is not excluded in tsconfig

#### Tailwind CSS not working

**Problem:** Styles not applied

**Solutions:**
1. Check `globals.css` is imported in layout
2. Verify Tailwind v4 configuration
3. Ensure `@import "tailwindcss"` is present
4. Check for CSS conflicts

---

### Runtime Issues

#### "Failed to fetch" errors

**Problem:** API calls failing

**Solutions:**
1. Check network connectivity
2. Verify API routes exist
3. Check browser console for CORS errors
4. Ensure server is running

#### AI generation fails

**Problem:** Content not generating

**Solutions:**
1. Check Moonshot API key is valid
2. Verify API quota not exceeded
3. Check network connectivity to Moonshot
4. Review server logs for error details
5. Try with simpler prompts

#### Slow performance

**Problem:** App feels sluggish

**Solutions:**
1. Check for unnecessary re-renders
2. Optimize database queries
3. Use React.memo for expensive components
4. Implement pagination for large lists
5. Check for memory leaks

---

### OAuth Issues

#### OAuth popup blocked

**Problem:** Browser blocks OAuth popup

**Solutions:**
1. Disable popup blocker for your domain
2. Use redirect flow instead of popup
3. Ensure popup is opened on user interaction

#### "No authorization code received"

**Problem:** OAuth callback fails

**Solutions:**
1. Check redirect URI matches exactly
2. Verify OAuth app configuration
3. Check for error parameters in URL
4. Review platform-specific OAuth docs

#### Token exchange fails

**Problem:** Can't complete OAuth flow

**Solutions:**
1. Verify client ID and secret
2. Check token endpoint URL
3. Ensure code is used before expiry
4. Review platform error responses

---

## Debug Mode

### Enable Debug Logging

Add to your components for debugging:

```typescript
// Debug Supabase queries
const { data, error } = await supabase
  .from('table')
  .select('*');

console.log('Data:', data);
console.log('Error:', error);

// Debug API calls
const response = await fetch('/api/generate', {
  method: 'POST',
  body: JSON.stringify(body),
});

console.log('Status:', response.status);
console.log('Body:', await response.json());
```

### Browser DevTools

1. **Network Tab**: Check API requests/responses
2. **Console Tab**: View errors and logs
3. **Application Tab**: Inspect localStorage, cookies
4. **React DevTools**: Inspect component tree

### Server Logs

```bash
# Run with verbose logging
npm run dev

# Watch for errors in terminal
```

---

## Getting Help

### Check These First

1. Browser console for errors
2. Server terminal for logs
3. Supabase Dashboard for database issues
4. Network tab for failed requests

### Useful Commands

```bash
# Check Node version (should be 18+)
node --version

# Check npm version
npm --version

# Clear Next.js cache
rm -rf .next

# Fresh install
rm -rf node_modules package-lock.json
npm install

# Type check
npx tsc --noEmit

# Lint check
npm run lint
```

### Reporting Issues

When reporting bugs, include:
1. Error message (full stack trace)
2. Steps to reproduce
3. Environment (OS, Node version, browser)
4. Screenshots if applicable
5. Relevant code snippets
