# Deployment Guide

Your site is ready to go live! Here are several deployment options:

## Prerequisites

1. **Environment Variables**: You'll need to set up your Supabase environment variables:
   - `VITE_SUPABASE_URL` - Your Supabase project URL
   - `VITE_SUPABASE_PUBLISHABLE_KEY` - Your Supabase anon/public key
   
   Get these from: https://app.supabase.com/project/_/settings/api

2. **Git Repository**: Make sure your code is pushed to GitHub, GitLab, or Bitbucket

## Option 1: Deploy to Vercel (Recommended - Easiest)

Vercel is the easiest option and works great with Vite apps.

### Steps:

1. **Install Vercel CLI** (optional, or use web interface):
   ```bash
   npm i -g vercel
   ```

2. **Deploy via CLI**:
   ```bash
   cd slow-bloom-main
   vercel
   ```
   Follow the prompts and add your environment variables when asked.

3. **Or Deploy via Web Interface**:
   - Go to https://vercel.com
   - Sign up/login with GitHub
   - Click "New Project"
   - Import your repository
   - Add environment variables:
     - `VITE_SUPABASE_URL`
     - `VITE_SUPABASE_PUBLISHABLE_KEY`
   - Click "Deploy"

Your site will be live at `https://your-project-name.vercel.app`

## Option 2: Deploy to Netlify

1. **Install Netlify CLI** (optional):
   ```bash
   npm i -g netlify-cli
   ```

2. **Deploy via CLI**:
   ```bash
   cd slow-bloom-main
   netlify deploy --prod
   ```
   Add environment variables in the Netlify dashboard.

3. **Or Deploy via Web Interface**:
   - Go to https://app.netlify.com
   - Sign up/login with GitHub
   - Click "Add new site" → "Import an existing project"
   - Connect your repository
   - Build settings:
     - Build command: `npm run build`
     - Publish directory: `dist`
   - Add environment variables in Site settings → Environment variables
   - Deploy!

## Option 3: Deploy to GitHub Pages

1. **Install gh-pages**:
   ```bash
   npm install --save-dev gh-pages
   ```

2. **Add to package.json scripts**:
   ```json
   "scripts": {
     "predeploy": "npm run build",
     "deploy": "gh-pages -d dist"
   }
   ```

3. **Deploy**:
   ```bash
   npm run deploy
   ```

4. **Enable GitHub Pages** in your repo settings (Settings → Pages)

## Option 4: Deploy to Cloudflare Pages

1. Go to https://pages.cloudflare.com
2. Sign up/login
3. Connect your repository
4. Build settings:
   - Framework preset: Vite
   - Build command: `npm run build`
   - Build output directory: `dist`
5. Add environment variables
6. Deploy!

## Quick Deploy (Vercel - Fastest)

If you want to deploy right now, run:

```bash
cd slow-bloom-main
npx vercel
```

Then add your environment variables in the Vercel dashboard after the first deployment.

## Post-Deployment

After deploying, make sure to:
1. Set up your environment variables in the hosting platform
2. Test your site to ensure Supabase connection works
3. Configure your custom domain (if desired) in the platform settings

## Need Help?

- Vercel Docs: https://vercel.com/docs
- Netlify Docs: https://docs.netlify.com
- Vite Deployment: https://vitejs.dev/guide/static-deploy.html

