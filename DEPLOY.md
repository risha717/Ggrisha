# 🚀 Railway Deployment Guide

**Step-by-Step Instructions (বাংলা + English)**

---

## 📋 Pre-Requirements

আপনার লাগবে:
- GitHub account
- Railway account (free)
- MongoDB Atlas account (free)
- 10-15 minutes

---

## Step 1: MongoDB Setup

### 1.1 Create Account
1. Go to: https://www.mongodb.com/cloud/atlas
2. Click "Try Free"
3. Sign up with Google or email
4. Verify email

### 1.2 Create Cluster
1. "Create" → "Build a Cluster"
2. Choose **Shared** (FREE M0)
3. Select:
   - Provider: **AWS**
   - Region: **Singapore (ap-southeast-1)** or **Mumbai (ap-south-1)**
4. Cluster Name: `Cluster0` (or `CineflixCluster`)
5. Click "Create Cluster"
6. Wait 3-5 minutes ⏳

### 1.3 Create Database User
1. Left sidebar → **Database Access**
2. Click "Add New Database User"
3. Authentication: **Password**
4. Username: `cineflix_admin`
5. Password: Click "Autogenerate Secure Password"
   
   **⚠️ COPY AND SAVE THIS PASSWORD!**
   
   Example: `xK9mP2nQ7wR5tL`

6. Database User Privileges: **"Read and write to any database"**
7. Click "Add User"

### 1.4 Whitelist IP
1. Left sidebar → **Network Access**
2. Click "Add IP Address"
3. Click **"Allow Access from Anywhere"**
   
   This adds: `0.0.0.0/0`
   
4. Click "Confirm"
5. Wait until status shows "Active" ✅

### 1.5 Get Connection String
1. Left sidebar → **Database**
2. Click "Connect" button
3. Choose **"Connect your application"**
4. Driver: **Python**
5. Version: **3.12 or later**
6. Copy connection string:
   ```
   mongodb+srv://cineflix_admin:<password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
   ```

7. **Edit the string:**
   
   **Before:**
   ```
   mongodb+srv://cineflix_admin:<password>@cluster0.xxxxx.mongodb.net/?retryWrites=true&w=majority
   ```
   
   **After (replace `<password>` and add database name):**
   ```
   mongodb+srv://cineflix_admin:xK9mP2nQ7wR5tL@cluster0.xxxxx.mongodb.net/cineflix_bot?retryWrites=true&w=majority
   ```
   
   Changes:
   - `<password>` → your actual password (`xK9mP2nQ7wR5tL`)
   - Added `/cineflix_bot` before `?retryWrites`

8. **Save this connection string!** You'll need it for Railway.

---

## Step 2: GitHub Setup

### 2.1 Create Repository
1. Go to: https://github.com
2. Click "+" → "New repository"
3. Repository name: `cineflix-bot`
4. Set to **Private** ✅
5. Don't add README (we already have one)
6. Click "Create repository"

### 2.2 Push Code to GitHub

**Open terminal in the `cineflix-ultimate-bot` folder:**

```bash
# Initialize git
git init

# Add all files
git add .

# Commit
git commit -m "CINEFLIX Ultimate Bot - Initial Release"

# Add remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/cineflix-bot.git

# Push
git branch -M main
git push -u origin main
```

**Example:**
```bash
git remote add origin https://github.com/johndoe/cineflix-bot.git
git push -u origin main
```

GitHub will ask for login:
- Username: your GitHub username
- Password: use **Personal Access Token** (not your actual password)

**How to create token:**
- GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic)
- Generate new token
- Select scopes: `repo` (all)
- Copy token and use as password

---

## Step 3: Railway Deployment

### 3.1 Create Railway Account
1. Go to: https://railway.app
2. Click "Login"
3. **"Login with GitHub"** ✅
4. Authorize Railway

### 3.2 Create New Project
1. Click "New Project"
2. Choose **"Deploy from GitHub repo"**
3. If asked, "Configure GitHub App":
   - Click "Configure GitHub App"
   - Select "Only select repositories"
   - Choose your `cineflix-bot` repository
   - Click "Install & Authorize"
4. Back to Railway → Select `cineflix-bot`

### 3.3 Set Environment Variables

**This is the MOST IMPORTANT step!**

1. Click on your deployed service (should say "Deploying...")
2. Click **"Variables"** tab
3. Click **"New Variable"**

Add these 3 variables **ONE BY ONE:**

**Variable 1: BOT_TOKEN**
```
Key:   BOT_TOKEN
Value: 8006015641:AAHMiqhkmtvRmdLMN1Rbz2EnwsIrsGfH8qU
```

**Variable 2: MONGO_URI**
```
Key:   MONGO_URI
Value: mongodb+srv://cineflix_admin:xK9mP2nQ7wR5tL@cluster0.xxxxx.mongodb.net/cineflix_bot?retryWrites=true&w=majority
```
⚠️ Use YOUR actual connection string from MongoDB!

**Variable 3: ADMIN_ID**
```
Key:   ADMIN_ID
Value: 1858324638
```

**How to get your Telegram ID:**
- Open Telegram
- Message @userinfobot
- It will send your ID
- Use that number

### 3.4 Deploy

After setting all 3 variables:
1. Railway will auto-redeploy
2. Wait 2-3 minutes ⏳
3. Check **"Deployments"** tab
4. Click on latest deployment
5. Click **"View Logs"**

**Successful logs:**
```
🚀 Starting CINEFLIX Ultimate Bot...
🔄 Connecting to MongoDB...
✅ MongoDB Connected Successfully!
✅ Default settings and messages initialized
✅ CINEFLIX Ultimate Bot is running!
👑 Admin: 1858324638
💾 MongoDB: Connected
🎬 Ready to serve!
```

If you see this → **SUCCESS!** 🎉

---

## Step 4: Test Your Bot

### 4.1 Test in Telegram
1. Open Telegram
2. Search for your bot
3. Send `/start`
4. Should see welcome message ✅

### 4.2 Test Admin Panel
1. Send `/admin`
2. Should see admin panel with buttons ✅
3. Try clicking buttons

### 4.3 Upload Test Video
1. Upload a video to your channel (make sure bot is admin)
2. You should receive message ID ✅
3. Use that ID in Mini App

---

## ⚠️ Common Issues & Solutions

### Issue 1: Bot doesn't respond

**Check Railway logs for:**

```
❌ ERROR: BOT_TOKEN environment variable not set!
```

**Solution:**
- Go to Railway → Variables
- Make sure BOT_TOKEN is set correctly
- No spaces, no quotes
- Click "Redeploy"

---

### Issue 2: MongoDB connection failed

**Check Railway logs for:**

```
❌ MongoDB Connection Failed
```

**Solution:**
1. Check MONGO_URI:
   - Password is correct?
   - Has `/cineflix_bot` before `?retryWrites`?
   - No spaces?

2. Check MongoDB Atlas:
   - IP whitelist has 0.0.0.0/0?
   - Database user exists?
   - Cluster is running?

---

### Issue 3: Admin panel not working

**Check:**
1. Is ADMIN_ID correct?
   - Message @userinfobot to get your ID
   - Use that exact number in Railway variables

2. No quotes around ADMIN_ID:
   ```
   ✅ Correct: 1858324638
   ❌ Wrong:   "1858324638"
   ```

---

### Issue 4: Videos not saving

**Check:**
1. Is bot admin in channel?
   - Channel → Administrators
   - Add bot as admin
   - Give permissions: Post messages, Delete messages

2. Check logs for:
   ```
   ✅ Video saved: ChannelName - 123
   ✅ Notified admin about video 123
   ```

---

## 🔄 Update Your Bot

After making changes:

```bash
git add .
git commit -m "Updated bot"
git push
```

Railway will **auto-deploy** the update! 🚀

---

## 📊 Monitor Your Bot

### Railway Dashboard:
- **Deployments:** See deployment history
- **Logs:** Real-time logs (keep this open while testing)
- **Metrics:** CPU, RAM usage
- **Variables:** Edit environment variables

### MongoDB Atlas:
- **Browse Collections:** See all data
- **Charts:** Create charts to visualize data
- **Metrics:** Database performance

---

## 💰 Costs

### Railway:
- **Free tier:** $5/month credit
- **This bot uses:** ~$2-3/month
- **Enough for:** 24/7 running

### MongoDB Atlas:
- **Free tier (M0):** FREE forever
- **Storage:** 512 MB (enough for thousands of videos)
- **No credit card needed**

---

## ✅ Deployment Checklist

Before you start, prepare:

- [ ] Bot token from @BotFather
- [ ] Your Telegram user ID (from @userinfobot)
- [ ] GitHub account
- [ ] Railway account
- [ ] MongoDB Atlas account

During deployment:

- [ ] MongoDB cluster created
- [ ] Database user created (save password!)
- [ ] IP whitelisted (0.0.0.0/0)
- [ ] Connection string copied and edited
- [ ] Code pushed to GitHub
- [ ] Railway project created
- [ ] All 3 variables set in Railway:
  - [ ] BOT_TOKEN
  - [ ] MONGO_URI
  - [ ] ADMIN_ID
- [ ] Deployment successful
- [ ] Logs show ✅ Bot running
- [ ] `/start` works
- [ ] `/admin` works
- [ ] Video upload works

All done? **Congratulations! 🎉**

Your bot is now running 24/7 on Railway with MongoDB!

---

## 🆘 Need Help?

If you're stuck:

1. **Check Railway logs** (most issues show here)
2. **Check MongoDB connection** (test with sample code)
3. **Double-check variables** (typos are common!)
4. **Review this guide** (step-by-step)

**Still stuck?** Create a GitHub issue with:
- Error message from Railway logs
- What you've tried
- Screenshots (hide sensitive data!)

---

**Happy Deploying! 🚀**
