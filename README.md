# SwipeMarket Pitch

A clean, responsive pitch deck website for SwipeMarket - the Tinder-style marketplace for second-hand goods with autonomous vehicle delivery.

## Quick Deploy to GitHub Pages

### Step 1: Create a GitHub Repository

1. Go to [github.com](https://github.com) and sign in (or create an account)
2. Click the **+** icon in the top right, then **New repository**
3. Name it `swipemarket-pitch` (or whatever you prefer)
4. Keep it **Public** (required for free GitHub Pages)
5. **Don't** check "Add a README" (we already have one)
6. Click **Create repository**

### Step 2: Push This Folder to GitHub

Open Terminal and run these commands:

```bash
cd ~/Documents/swipemarket-pitch

git init

git add .

git commit -m "Initial pitch deck"

git branch -M main

git remote add origin https://github.com/YOUR_USERNAME/swipemarket-pitch.git

git push -u origin main
```

**Replace `YOUR_USERNAME` with your actual GitHub username.**

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (tab at the top)
3. Scroll down to **Pages** in the left sidebar
4. Under "Source", select **Deploy from a branch**
5. Under "Branch", select **main** and **/ (root)**
6. Click **Save**

### Step 4: Get Your Link

After a minute or two, your site will be live at:

```
https://YOUR_USERNAME.github.io/swipemarket-pitch/
```

Share this link with your friend!

---

## Preview Locally

To preview before deploying, just open `index.html` in your browser:

```bash
open ~/Documents/swipemarket-pitch/index.html
```

---

## Customization

Edit `index.html` to:
- Add your names and contact info
- Update the team section
- Adjust any numbers or details
- Change colors (edit the CSS variables at the top)
