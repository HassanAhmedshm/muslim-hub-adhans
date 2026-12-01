# Muslim Hub — On-Demand Adhan Library

This folder contains the pre-processed Adhan audio library (`42` `.m4a` files, **26.3 MB** total) and `adhan_catalog.json`:
- Album art & metadata stripped (`-vn -map_metadata -1`)
- Loudness normalized (`loudnorm=I=-16:TP=-1.5:LRA=11`)
- Compressed to mono AAC `24 kbps / 32 kHz` with `+faststart` (~389–881 KB per adhan)

## Publishing to GitHub + jsDelivr CDN (Free, No Credit Card)
1. Create a public GitHub repository (e.g. `muslim-hub-adhans`).
2. Push the contents of this `remote_adhans/` folder to the `main` branch:
   ```bash
   cd remote_adhans
   git init
   git add .
   git commit -m "Add compressed adhan library (42 regular & Fajr adhans)"
   git branch -M main
   git remote add origin https://github.com/<YOUR_USERNAME>/muslim-hub-adhans.git
   git push -u origin main
   ```
3. Update `REMOTE_CDN_BASE_URL` in `app/src/main/java/com/muslimhub/app/data/repository/AdhanCatalog.kt`:
   ```kotlin
   const val REMOTE_CDN_BASE_URL = "https://cdn.jsdelivr.net/gh/<YOUR_USERNAME>/muslim-hub-adhans@main/"
   ```
