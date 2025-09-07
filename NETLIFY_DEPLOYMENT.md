# Netlify Deployment Guide

## Quick Deploy to Netlify

### Option 1: Drag & Drop (Easiest)
1. Run `npm run build` to create the `dist` folder
2. Go to [netlify.com](https://netlify.com) and sign in
3. Drag the `dist` folder to the deploy area
4. Your site will be live instantly!

### Option 2: Git Integration (Recommended)
1. Push your code to GitHub
2. Connect your GitHub repo to Netlify
3. Set build command: `npm run build`
4. Set publish directory: `dist`
5. Deploy!

## Build Settings for Netlify
- **Build Command**: `npm run build`
- **Publish Directory**: `dist`
- **Node Version**: 18 (set in netlify.toml)

## Contact Form
The contact form uses Google Apps Script and is already configured to work on Netlify.
No additional setup required!

## Files Included
-  `netlify.toml` - Netlify configuration
-  `dist/` - Built files ready for deployment
-  Contact form configured for Google Apps Script
-  All server-side dependencies removed
