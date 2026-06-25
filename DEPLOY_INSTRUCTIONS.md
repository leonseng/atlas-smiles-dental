# Deployment Instructions for Atlas Smiles Dental Website

## Prerequisites

- GitHub account with repository: https://github.com/leonseng/atlas-smiles-dental
- Access to the repository (personal access token configured)

## Deploy to GitHub Pages

### Step 1: Add README and documentation
```bash
git add README.md DEPLOY_INSTRUCTIONS.md site/.htaccess
git commit -m "Add deployment documentation"
git push origin master
```

### Step 2: Enable GitHub Pages
1. Go to https://github.com/leonseng/atlas-smiles-dental/settings/pages
2. Set source to "Deploy from a branch"
3. Select branch: "main" (or "master")
4. Save

### Step 3: Wait for build
GitHub will automatically build and deploy the site, typically within minutes.

Your site will be available at:
- https://leonseng.github.io/atlas-smiles-dental/

## Troubleshooting

If images or CSS don't load:
1. Check that all .png files have proper extensions
2. Verify .htaccess is correctly formatted
3. Ensure all asset paths start with ./assets/

The .htaccess file handles routing for single-page navigation and ensures SPA compatibility on GitHub Pages.
