# Haris Khan Portfolio

Static website export prepared for GitHub + Vercel deployment.

## Files
- `index.html` — website entry point (HTML, CSS and JavaScript are bundled inline)
- `img/` — portfolio image assets
- `Haris-Khan-Resume.pdf` — publicly accessible resume linked from the website

## Deploy on Vercel
1. Create a new GitHub repository and upload the **contents** of this folder (not the enclosing folder).
2. In Vercel, choose **Add New → Project**, import the GitHub repository, and deploy.
3. Framework preset: **Other**.
4. Build command: leave empty.
5. Output directory: `.` (project root).
6. Deploy. Vercel serves `index.html` from the project root.

After deployment, add your purchased domain in Vercel → Project → Settings → Domains and follow the DNS records Vercel provides. Do not guess DNS values; use the exact records shown in your Vercel dashboard.

## Notes
- The resume is intentionally included and publicly accessible, as requested.
- Resume links use a normal PDF URL and no longer depend on Claude's in-artifact download API.
- The existing LinkedIn URL and email configuration have been retained.
- The website uses externally hosted Google Fonts; an internet connection is required for those fonts to load.
