# GitHub Pages Deployment Instructions

## Quick Setup (5 minutes)

### Step 1: Update Your Personal Access Token
1. Go to https://github.com/settings/tokens
2. Click "Generate new token (classic)"
3. Give it a name like "GitHub Pages Deploy"
4. Select scopes: **public_repo** and **repo**
5. Copy the token - you'll need it for Step 2

### Step 2: Configure Remote URL
Run this command to update your remote with the new token:
```bash
git remote set-url origin https://x-access-token:YOUR_TOKEN_HERE@github.com/leonseng/atlas-smiles-dental.git
git push -u origin main
```

Replace `YOUR_TOKEN_HERE` with your actual PAT.

### Step 3: Enable GitHub Pages (Manual)
1. Go to **Settings** → **Pages** in your repository
2. Under "Source", select **Deploy from a branch**
3. Choose Branch: **main** and Folder: **/root**
4. Click **Save**

Your site will be live at: https://leonseng.github.io/atlas-smiles-dental/

### Alternative: Use GitHub Actions (Auto-deploy)
If you want automatic deployments:
1. Generate a token with **workflow** scope added
2. Update the PAT and push again - this creates a workflow file automatically

---

## Current Repository Status
- 40 main pages + 25 blog articles ✓
- All files in `/site/` directory
- Ready for GitHub Pages deployment

## Access Your Site Once Deployed
**Primary URL:** https://leonseng.github.io/atlas-smiles-dental/

It may take a few minutes after enabling Pages to go live.
