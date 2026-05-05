# Harvest UN — Public Profile Site

Single-page public profile for Harvest UN. Plain HTML/CSS/JS — no build step required.

## Project type

Plain static site. One HTML file, two images. No Node, no npm, no build tools needed.

## Files

```
index.html            → the entire site (HTML + CSS + JS inline)
harvest-un-logo.png   → Harvest UN badge logo
justin-degraff.png    → founder photo
.gitignore
README.md
```

---

## Preview locally

**Option 1 — Python (no install required, macOS built-in):**
```bash
cd harvest-un-site
python3 -m http.server 3000
```
Then open: http://localhost:3000

**Option 2 — VS Code:**
Install the "Live Server" extension, right-click `index.html` → Open with Live Server.

---

## Deploy to GitHub + Vercel

### Step 1 — Create a GitHub repository

1. Go to https://github.com/new
2. Name the repo: `harvest-un-site` (or your preferred name)
3. Set visibility to **Public** or **Private** — Vercel supports both
4. Do **not** add a README or .gitignore (you already have them)
5. Click **Create repository**

### Step 2 — Push the site to GitHub

Run these commands in Terminal from the `harvest-un-site` folder:

```bash
cd /Users/juice/harvest-un-site

git init
git add .
git commit -m "Initial deploy: Harvest UN public profile site"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/harvest-un-site.git
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

### Step 3 — Import into Vercel

1. Go to https://vercel.com/new
2. Click **"Import Git Repository"**
3. Connect your GitHub account if not already connected
4. Select `harvest-un-site`
5. On the configuration screen:
   - **Framework Preset:** Other (or leave blank — Vercel will auto-detect static)
   - **Build Command:** leave empty
   - **Output Directory:** leave empty (or set to `.`)
   - **Install Command:** leave empty
6. Click **Deploy**

Vercel will deploy in under 30 seconds.

### Step 4 — Your live URL

Vercel will assign a URL like:
```
https://harvest-un-site.vercel.app
```
Every push to `main` automatically re-deploys.

---

## Add a custom domain

1. In Vercel, open your project → **Settings → Domains**
2. Type your domain (e.g. `harvestun.com` or `www.harvestun.com`) → Add
3. Vercel will show DNS records to add at your domain registrar:
   - For a root domain: add an **A record** pointing to `76.76.21.21`
   - For `www`: add a **CNAME** pointing to `cname.vercel-dns.com`
4. DNS propagates in minutes to a few hours
5. Vercel provisions an SSL certificate automatically

---

## Updating the site

Edit `index.html`, then:
```bash
git add index.html
git commit -m "Update site copy"
git push
```
Vercel redeploys automatically.
