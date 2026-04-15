# AB Bodyworx — Deployment Guide

## GitHub Pages Deployment

### Option A: GitHub CLI (recommended)
```bash
# Install gh CLI if needed
brew install gh

# Authenticate
gh auth login

# Create repo and push
cd /Users/jarvis/.openclaw/workspace/abbodyworx
gh repo create abbodyworx --public --source=. --remote=origin --push

# Enable GitHub Pages (serves from main branch root)
gh api repos/jarviscraggs-sys/abbodyworx/pages \
  --method POST \
  -f source='{"branch":"main","path":"/"}'
```

Site will be live at: **https://jarviscraggs-sys.github.io/abbodyworx**

---

### Option B: Manual via GitHub website
1. Go to https://github.com/new
2. Create repo: `abbodyworx` (Public)
3. Run locally:
```bash
cd /Users/jarvis/.openclaw/workspace/abbodyworx
git remote add origin https://github.com/jarviscraggs-sys/abbodyworx.git
git push -u origin main
```
4. In repo Settings → Pages → Source: Deploy from branch `main` / `/ (root)`

---

### Option C: API token (if token provided)
```bash
# Replace YOUR_TOKEN with a personal access token (repo scope)
curl -H "Authorization: token YOUR_TOKEN" \
  -d '{"name":"abbodyworx","auto_init":false,"private":false}' \
  https://api.github.com/user/repos

cd /Users/jarvis/.openclaw/workspace/abbodyworx
git remote add origin https://jarviscraggs-sys:YOUR_TOKEN@github.com/jarviscraggs-sys/abbodyworx.git
git push -u origin main

# Enable Pages
curl -H "Authorization: token YOUR_TOKEN" \
  -H "Accept: application/vnd.github.v3+json" \
  -X POST https://api.github.com/repos/jarviscraggs-sys/abbodyworx/pages \
  -d '{"source":{"branch":"main","path":"/"}}'
```

---

## Custom Domain (future)
When ready to point `abbodyworx.co.uk` → GitHub Pages:
1. Add `CNAME` file containing `abbodyworx.co.uk` to repo root
2. DNS: Add CNAME record `www` → `jarviscraggs-sys.github.io`
3. In GitHub Pages settings → Custom domain: `abbodyworx.co.uk`

---

## Things to Update in index.html
- `[PHONE]` → real phone number (2 places)
- Address placeholder → real workshop address
- Instagram link → real profile URL
- Facebook/Google social links → real profiles
- Gallery photos → replace placeholder cards with real before/after images
