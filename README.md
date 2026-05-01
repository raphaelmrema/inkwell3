# Inkwell — Beautiful Novel Writing App

A luxurious, mobile-friendly novel writing app with a deep midnight aesthetic, gold accents, and auto-save via localStorage.

## Deploy to Render.com

### Step 1: Push to GitHub
1. Create a new repository on [github.com](https://github.com)
2. Upload all files in this folder to the repository
3. Make sure the structure looks like this:
   ```
   inkwell/
   ├── server.js
   ├── package.json
   ├── README.md
   └── public/
       └── index.html
   ```

### Step 2: Deploy on Render
1. Go to [render.com](https://render.com) and sign up / log in
2. Click **"New +"** → **"Web Service"**
3. Connect your GitHub account and select the repository
4. Fill in the settings:
   - **Name**: inkwell (or anything you like)
   - **Environment**: Node
   - **Build Command**: `npm install`
   - **Start Command**: `npm start`
5. Click **"Create Web Service"**
6. Render will build and deploy — in ~2 minutes you'll get a live URL like `https://inkwell.onrender.com`

## Run Locally
```bash
npm install
npm start
# Open http://localhost:3000
```

## Features
- 📚 Library of novels
- 📝 Novel premise / idea notes
- 📖 Chapters with full writing editor
- 💾 Auto-saves to browser localStorage
- 📱 Mobile friendly
- ✨ Beautiful dark gold aesthetic
