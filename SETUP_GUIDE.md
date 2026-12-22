# Privacy Policy Setup Guide

## 🎯 Quick Start

Your privacy policy is ready. Follow these steps to make it live and add it to Meta Developer.

---

## Step 1: Push to GitHub (5 min)

```bash
cd /home/antonio/code/threads-engagement-bot-policies

# Initialize git
git init
git add .
git commit -m "Initial: Privacy policy for Mister Sir Engagement Bot"

# Add remote (replace YOUR_USERNAME)
git branch -M main
git remote add origin https://github.com/MrSirJuanito/threads-engagement-bot-policies.git

# Push
git push -u origin main
```

---

## Step 2: Enable GitHub Pages (2 min)

1. Go to your GitHub repository
2. Click **Settings** (top right)
3. Scroll down to **Pages** section
4. Under "Source":
   - Branch: Select **main**
   - Folder: Select **/ (root)**
5. Click **Save**
6. Wait 2-3 minutes for GitHub to build and deploy

**Result:** GitHub will show your URL:
```
✅ Your site is live at: https://mrsirjuanito.github.io/threads-engagement-bot-policies/
```

---

## Step 3: Verify It Works (2 min)

Open in browser:
```
https://mrsirjuanito.github.io/threads-engagement-bot-policies/
```

You should see:
- ✅ Formatted HTML privacy policy
- ✅ Beautiful purple header
- ✅ Table of contents
- ✅ All sections readable
- ✅ Mobile responsive

---

## Step 4: Add to Meta Developer App (2 min)

1. Go to **[developers.facebook.com](https://developers.facebook.com)**
2. Click **My Apps** → Select your Mister Sir app
3. Go to **Settings** → **Basic**
4. Find **"Privacy Policy URL"** field
5. Paste:
   ```
   https://mrsirjuanito.github.io/threads-engagement-bot-policies/
   ```
6. Click **Save**
7. Meta will verify the URL (should show ✓)

---

## ✅ You Now Have

- ✅ **App ID** (from Meta)
- ✅ **App Secret** (from Meta)
- ✅ **Privacy Policy URL** (from GitHub Pages) ← NEW!

## ⏳ Still Need

- Access Token (you generate from app)
- Account ID (you query from API)
- Scope approvals (check in Meta app)

---

## 🔍 Troubleshooting

### "URL not found" error in Meta

**Problem:** GitHub Pages not deployed yet
**Solution:** Wait 5-10 minutes and try again

### HTML looks weird

**Problem:** GitHub Pages not refreshing
**Solution:** 
- Clear browser cache (Ctrl+Shift+Delete)
- Try incognito window
- Or wait 5 minutes

### Can't see privacy policy

**Problem:** GitHub Pages not enabled
**Solution:**
1. Go to repo Settings
2. Scroll to Pages
3. Select "Deploy from a branch"
4. Select main branch
5. Click Save
6. Wait 2-3 minutes

---

## 📝 Updating the Policy

If you need to update the privacy policy later:

```bash
cd /home/antonio/code/threads-engagement-bot-policies

# Edit the file
nano index.html  # or privacy-policy.md

# Commit and push
git add .
git commit -m "Update privacy policy - [describe change]"
git push

# Wait 1-2 minutes for GitHub Pages to redeploy
```

---

## 🎓 What's Live

Your privacy policy now covers:

| Topic | Details |
|-------|---------|
| **Data Collection** | Threads posts, AI analysis, logs, user approvals |
| **Data Usage** | Search, analyze, publish, optimize, audit |
| **Security** | HTTPS, encryption, password protection, access control |
| **Retention** | 30 days to indefinite depending on type |
| **User Rights** | Access, erasure, portability, objection (GDPR) |
| **Third Parties** | Meta, OpenAI, Telegram, n8n, PostgreSQL |
| **Compliance** | GDPR, CCPA, Local laws |

---

## 🚀 Next: Get Access Token

Once your privacy policy is live:

1. Go to Meta App Dashboard
2. Tools → Token Debugger
3. Get User Token for Mister Sir Threads account
4. Store in `.env`: `THREADS_ACCESS_TOKEN=...`

Then you're ready for Phase 1 implementation!

---

## 📞 Questions?

- **GitHub Pages issues:** Check [GitHub Pages docs](https://docs.github.com/en/pages)
- **Meta app issues:** Check [Meta Developer docs](https://developers.facebook.com/docs)
- **Privacy policy questions:** See main policy document

---

**Status:** Ready to Deploy  
**Next Step:** Push to GitHub  
**Time to Complete:** ~15 minutes
