# 🚀 Deployment Guide - Host Your Vision Board Builder

## Step 1: Create GitHub Repository

1. Go to https://github.com/new
2. Repository name: `vision-board-builder`
3. Make it **Public** (for free Vercel hosting)
4. Click "Create repository"
5. Copy the repository URL (example: `https://github.com/yourusername/vision-board-builder.git`)

## Step 2: Push to GitHub

Open terminal in your project folder and run:

```bash
cd vision-board-builder

# Add your GitHub repository
git remote add origin https://github.com/YOUR_USERNAME/vision-board-builder.git

# Push to GitHub
git branch -M main
git push -u origin main
```

Replace `YOUR_USERNAME` with your actual GitHub username.

## Step 3: Deploy to Vercel (FREE)

### Option A: Using Vercel CLI (Recommended)

1. Install Vercel CLI:
```bash
npm install -g vercel
```

2. Login to Vercel:
```bash
vercel login
```
- Follow the instructions in browser
- Create free Vercel account if needed

3. Deploy:
```bash
cd vision-board-builder
vercel
```

4. Follow the prompts:
- Set up and deploy? → **Yes**
- Link to existing project? → **No**
- Project name → `vision-board-builder` (or your choice)
- Directory → `./` (default)
- Override settings? → **No**

5. After deployment, note your URL (example: `https://vision-board-builder.vercel.app`)

### Option B: Using Vercel Dashboard (Easier)

1. Go to https://vercel.com/new
2. Import your GitHub repository
3. Click "Deploy"
4. Wait for deployment (2-3 minutes)
5. Get your URL

## Step 4: Set Environment Variables

After deployment, you need to set the admin password:

### Using Vercel Dashboard:
1. Go to your project in Vercel
2. Click "Settings" → "Environment Variables"
3. Add:
   - **Name**: `ADMIN_PASSWORD`
   - **Value**: `admin123` (or your secure password)
4. Click "Save"
5. **Important**: Redeploy the project (Settings → Git → Redeploy)

### Using Vercel CLI:
```bash
vercel env add ADMIN_PASSWORD
# Enter: admin123
# Select: Production, Preview, Development
vercel --prod
```

## Step 5: Test Your Live Site

1. Open your Vercel URL
2. Browse categories
3. Select items
4. Generate PDF
5. Test upload (login with: admin123)

## 🎉 Your Live Link

Send this link to your client:
```
https://your-project-name.vercel.app
```

---

## 📱 Alternative: Netlify (Also Free)

1. Go to https://app.netlify.com/drop
2. Drag your `vision-board-builder` folder
3. Get instant URL
4. Add environment variables in Netlify dashboard

---

## 🔧 Troubleshooting

### Issue: "Build failed"
- Make sure `package.json` is committed
- Check Vercel logs for errors

### Issue: "Images not loading"
- Unsplash images should work automatically
- Check `next.config.ts` has remotePatterns

### Issue: "Upload not working"
- Check ADMIN_PASSWORD is set in environment variables
- Redeploy after adding environment variables

### Issue: "Duplicate detection not working"
- Normal - it's in-memory, resets on redeploy
- Works during single session

---

## 💡 Pro Tips

1. **Custom Domain**: Buy a domain (namecheap, GoDaddy) and connect to Vercel
2. **Analytics**: Enable Vercel Analytics for visitor tracking
3. **Auto-Deploy**: Vercel auto-deploys when you push to GitHub
4. **Preview URLs**: Each git branch gets its own preview URL

---

## 📧 Send to Client

Send this message:

```
Hi! Here's your Vision Board Builder app:

🔗 Live Link: https://your-project-name.vercel.app

📝 How to use:
1. Browse categories (Gym, Travel, Career, etc.)
2. Click images to select them
3. Click "Generate PDF" to download
4. Print and cut for your vision board

🔐 Admin Login (for uploading):
- Click "Upload" button
- Password: admin123
- You can add your own images!

Let me know if you need help! 😊
```

---

**Deployment usually takes 2-5 minutes. Good luck!** 🚀
