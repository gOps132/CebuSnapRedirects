# CebuSnaps Password Reset

This directory contains the password reset page for CebuSnaps mobile app.

## Deployment to Vercel

### Quick Deploy

1. Install Vercel CLI (optional):
   ```bash
   npm i -g vercel
   ```

2. Deploy this folder:
   ```bash
   cd redirect
   vercel
   ```

### Or Deploy via Vercel Dashboard

1. Go to [vercel.com](https://vercel.com)
2. Click "Add New" → "Project"
3. Import this folder or connect your GitHub repo
4. Set **Root Directory** to `redirect`
5. Click "Deploy"

### After Deployment

1. Copy your Vercel URL (e.g., `https://your-app.vercel.app`)

2. Update Supabase Dashboard:
   - Go to Settings → Authentication → URL Configuration
   - **Site URL**: `https://your-app.vercel.app`
   - **Redirect URLs**: `https://your-app.vercel.app/**`

3. Update AuthContext.tsx:
   ```tsx
   const resetPassword = async (email: string) => {
       const { error } = await supabase.auth.resetPasswordForEmail(email, {
           redirectTo: 'https://your-app.vercel.app',
       });
       if (error) throw error;
   };
   ```

## Files

- `index.html` - Password reset page
- `vercel.json` - Vercel configuration
