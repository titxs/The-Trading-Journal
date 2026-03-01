# Trade Journal — Deployment Guide

## Step 1: Create a GitHub Account (if you don't have one)
Go to https://github.com and sign up. Free.

## Step 2: Create a New Repository
1. Click the green **"New"** button on GitHub
2. Name it `trade-journal`
3. Keep it **Public** (required for free Vercel)
4. Click **"Create repository"**

## Step 3: Upload the Files
1. On your new repo page, click **"uploading an existing file"**
2. Drag and drop ALL the files from the `trade-journal-app` folder:
   - `package.json`
   - `vite.config.js`
   - `index.html`
   - `src/main.jsx`
   - `src/TradeJournal.jsx`
3. Make sure the folder structure is correct:
   ```
   trade-journal/
   ├── index.html
   ├── package.json
   ├── vite.config.js
   └── src/
       ├── main.jsx
       └── TradeJournal.jsx
   ```
4. Click **"Commit changes"**

## Step 4: Deploy on Vercel
1. Go to https://vercel.com and sign up with your GitHub account
2. Click **"Add New Project"**
3. Find and select your `trade-journal` repository
4. Vercel will auto-detect it's a Vite project
5. Click **"Deploy"**
6. Wait ~1 minute for it to build
7. Done. You'll get a URL like `trade-journal-abc123.vercel.app`

## Step 5: Use It
- Open the URL on your phone or computer
- Bookmark it
- Add it to your home screen on mobile (Share → Add to Home Screen)
- Your data saves to your browser's local storage
- Use the same browser each time to keep your data

## Notes
- Data is stored in your browser locally — not in the cloud
- If you clear browser data, your trades will be lost
- Use the same browser/device to keep your history
- Works on mobile and desktop
