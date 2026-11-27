# The Dark Knight Transmission — Happy Birthday, Lakshya

A single-page Batman / Gotham themed birthday site with a 9-photo memory archive.

## Files
```
lakshya/
├── index.html
└── photos/
    ├── IMG_20170813_222551.jpg
    ├── IMG_20170813_222606.jpg
    ├── IMG_20180904_214559_HHT.jpg
    ├── IMG_20180919_200957.jpg
    ├── IMG_20181128_203213.jpg
    ├── IMG-20210821-WA0004.jpg
    ├── IMG20221128192326.jpg
    ├── Screenshot_2020-05-11-12-26-06-000_com.facebook.katana.jpg
    └── Screenshot_2026-11-27-20-02-57-63_92460851df6f172a4592fca41cc2d2e6.jpg
```

## Run locally
Browsers block `file://` fetches for some assets, so serve it:

```powershell
cd C:\Users\chait\OneDrive\Desktop\lakshya
python -m http.server 8000
```
Open http://localhost:8000.

Or just double-click `index.html` — the photos still load because they use relative paths.

## Deploy to Vercel
No build step. Static site.

```powershell
cd C:\Users\chait\OneDrive\Desktop\lakshya
npx vercel --prod
```
Pick **Other** as framework when prompted. Output directory: leave default (`.`). Vercel serves `index.html` at the root.

### Or via web UI
1. Drag the `lakshya` folder into https://vercel.com/new
2. Framework preset: **Other**
3. Deploy. Share the generated URL with Lakshya.

## Send to your brother
After deploying, share the Vercel URL. The site is fully responsive (360px → 1440px) and all 9 photos are packaged in `/photos`.
