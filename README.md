# Atlas Smiles Dental Website Clone

This is a complete clone of https://atlassmilesdental.com.au/ hosted on GitHub Pages.

## About the Site

Atlas Smiles Dental is a family dentist practice located in Wheelers Hill, Melbourne, Australia. They provide comprehensive dental care for patients of all ages.

## Services Offered

- General Dentistry
- Children's Dentistry  
- Cosmetic Dentistry (Teeth Whitening, Veneers, Composite Bonding)
- Dental Implants & All-On-4
- Orthodontics (Braces, Invisalign, Clear Aligners)
- Root Canal Treatment
- Periodontics (Gum Care)
- Dentures & Dental Bridges
- Emergency Dental Care
- Wisdom Tooth Removal
- Full Mouth Rehabilitation

## Pages Included

### Main Pages
- Home
- Services (Dental Check-ups, Fillings, Crowns, Bridges, etc.)
- Specialized Treatments (Implants, Invisalign, Braces, Dentures)
- Area Listings (16 local dentist locations including Burwood, Chadstone, Clayton, Ferntree Gully, Forest Hill, Glen Waverley, Melbourne, Mount Waverley, Mulgrave, Notting Hill, Oakleigh, Rowville, Scoresby, Springvale, Wantirna South, Wheelers Hill)
- Meet the Team
- Contact Us

### Blog Articles (25 articles)
Various dental health tips and educational content including:
- Top 5 Dental Care Tips for Families
- All-On-4 Implants Guide
- Emergency Dentist Information
- Orthodontics vs Clear Aligners
- And many more...

## Technical Details

- Built with Go Daddy Website Builder (Starfield Technologies)
- Responsive design optimized for mobile and desktop
- Includes Apple PWA manifest support
- Google Analytics integration
- Social media sharing metadata

## Usage

To view this site locally:

```bash
cd atlas-smiles-dental/site
python -m http.server 8000
# Then visit http://localhost:8000
```

## Assets

- All HTML pages are pre-rendered (JavaScript is not included for performance)
- External images are hosted on WSIMG CDN (cannot be self-hosted without permission)
- JavaScript widgets are from WSIMG/Google Tag Manager

## License

This site was cloned for educational/archival purposes. The content remains the property of Atlas Smiles Dental.

---
Cloned by: leonseng
Date: 2026-06-25

---

## 🚀 Deploying to GitHub Pages

This repository is configured for automatic deployment via GitHub Actions.

### Auto-Deployment
Whenever you push changes to the `main` branch, GitHub Actions will automatically:
1. Build the site from `/site/` folder
2. Deploy it to GitHub Pages
3. Your site will be live at: **https://leonseng.github.io/atlas-smiles-dental/**

### Manual Deployment
If auto-deployment isn't working:
1. Go to Settings → Pages (in your repository)
2. Select "Deploy from a branch"
3. Branch: `main`, Folder: `/root`
4. Click Save

### Access Your Live Site
Once deployed, visit: **https://leonseng.github.io/atlas-smiles-dental/**
