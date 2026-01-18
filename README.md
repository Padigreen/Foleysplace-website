```markdown
# Foley's Place — GitHub & Vercel ready site

This repository is ready to publish a single-page site for Foley's Place. The site references product/gallery images from your existing images repository (Padigreen/Foley-s-place-images) using raw GitHub URLs, so you don't need to copy the images into this repo.

Included files:
- index.html
- styles.css
- README.md (this file)

What I changed
- Updated contact details and added WhatsApp "click-to-chat" ordering link.
- Display email: foleysplace@yahoo.com
- Color theme updated to purple & pink (brand gradient).
- Images reference your existing GitHub repo raw URLs (no image files included here).
- Added Open Graph meta and JSON-LD LocalBusiness structured data for better indexing.

Image references (kept in your images repo)
These image URLs are used in index.html — they come from:
https://raw.githubusercontent.com/Padigreen/Foley-s-place-images/main/

Files expected there (exact names used):
- adult%20diaper.png
- delivery.png
- familia%20classic%20tissues.png
- familia%20classic.png
- molped%20jumbo.png
- molped%20sanitary%20pad.png
- papia%20kitchen%20towel.png
- supermarket%20delivery.png
- ultrawhite.png

If you rename or move images in that repo, update index.html accordingly.

Deploy to GitHub Pages (optional)
1. Create a new repository (e.g. `foleys-place-site`) on GitHub under your account (Padigreen).
2. In your local project folder (where these files live), run:
   git init
   git add .
   git commit -m "Initial site for Foley's Place"
   git branch -M main
   git remote add origin git@github.com:Padigreen/foleys-place-site.git
   git push -u origin main
3. On GitHub: Settings → Pages → Source → Branch: main / Folder: / (root). Save.
4. The site will be published at: https://<your-username>.github.io/foleys-place-site/

Deploy to Vercel (recommended for fast CI/CD)
Option A — Connect GitHub repo to Vercel (recommended):
1. Create a Vercel account at https://vercel.com and connect your GitHub account.
2. Import the `foleys-place-site` repository.
3. For a static single-page site no build command is needed — set Framework Preset to "Other" and Output Directory to "/" or leave default.
4. Deploy. Vercel will give you a production URL like `https://foleys-place-site.vercel.app`.

Option B — Deploy from your local machine (Vercel CLI):
1. Install Vercel CLI: `npm i -g vercel`
2. From the project root run `vercel` and follow prompts (select the correct scope, link or create a project).
3. On first deploy, Vercel will detect a static site. Subsequent deploys: `vercel --prod` to push to production.

Notes & recommendations
- Email: I used `foleysplace@yahoo.com` for display. If this is incorrect please tell me the exact email string you want shown.
- Contact numbers (displayed): 08109889695 (primary / WhatsApp), 08189430651, 08034726654.
- If you prefer images to live inside this repo (so the site doesn't depend on raw.githubusercontent URLs), I can produce a zip that contains all images renamed into an `images/` folder and update index.html to reference them locally.
- For better deliverability of contact form messages, consider adding Netlify Forms, a small serverless function, or integrating an email service rather than using `mailto:`.

Want me to:
- Produce a ready-to-push zip with these files and optional local images?
- Or create the repo and push the initial commit for you (I can provide the exact git commands and content to paste if you want to run them)?
```
```
