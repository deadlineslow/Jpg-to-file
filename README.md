# ShamrezPhotos — Vercel + Cloudflare R2

Vercel-ready serverless media uploader. Uploads go directly from the browser to Cloudflare R2 using short-lived signed URLs, avoiding Vercel's function upload-body limit.

## Includes
- Vercel serverless API routes
- Admin-only signed upload and delete endpoints
- Random filenames
- Direct public links
- Images: JPG, PNG, GIF, WEBP
- Videos: MP4, WEBM, MOV
- Responsive homepage and admin dashboard
- Full-height video/image preview in dashboard; direct file links open the media itself at full viewport size

## 1. Cloudflare R2 setup
1. Create an R2 bucket, e.g. `shamrezphotos`.
2. Create an R2 API token with Object Read & Write permission for this bucket.
3. Connect the custom domain `Shamrezphotos.zone.in` in the bucket's **Settings → Custom Domains**. You must control the domain's DNS.
4. In the bucket's CORS policy, allow your website origin and `PUT`, `GET`, `HEAD` methods. Example (replace the origin with your Vercel domain and custom app domain):
```json
[
  {
    "AllowedOrigins": ["https://YOUR-PROJECT.vercel.app", "https://your-app-domain.example"],
    "AllowedMethods": ["GET", "HEAD", "PUT"],
    "AllowedHeaders": ["*"],
    "ExposeHeaders": ["ETag"],
    "MaxAgeSeconds": 3600
  }
]
```
If you later use a different Vercel preview domain, add it to AllowedOrigins or test on the production domain.

## 2. Push to GitHub
Extract this ZIP, create a GitHub repository, and upload all project files (including the `api` and `public` folders). Do NOT upload `.env` or secrets.

## 3. Import into Vercel
1. In Vercel, choose **Add New → Project** and import the GitHub repository.
2. Framework preset: **Other**. Build command: leave blank. Output directory: `public`.
3. Add these Environment Variables in Project → Settings → Environment Variables:
   - `R2_ACCOUNT_ID`
   - `R2_ACCESS_KEY_ID`
   - `R2_SECRET_ACCESS_KEY`
   - `R2_BUCKET`
   - `R2_PUBLIC_BASE_URL` = `https://Shamrezphotos.zone.in`
   - `ADMIN_PASSWORD` = long unique password (16+ characters)
   - `SESSION_SECRET` = separate random secret (32+ characters)
   - `MAX_FILE_MB` = `50` (or lower)
4. Deploy. Redeploy after changing environment variables.

## 4. Test
- Open `https://YOUR-PROJECT.vercel.app`
- Open `/admin` and sign in.
- Upload a small image and video.
- Copy the direct URL and open it in a new tab.

## Notes
- `Shamrezphotos.zone.in` is the public R2 media domain. The Vercel deployment can use its own `*.vercel.app` address, or you can connect a separate app domain in Vercel.
- The domain only works if you own/control it and Cloudflare verifies its DNS.
- This starter uses direct R2 public media URLs. Anyone with a media URL can view that media.
- This starter does not include a public media gallery or searchable file listing.
- Keep credentials private. Never put R2 keys or admin passwords in frontend files or GitHub.
- Vercel and Cloudflare quotas/pricing may apply. Check current plans before hosting large files.
