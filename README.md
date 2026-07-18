# AI Shorts Studio — GitHub Pages site (for TikTok app review)

This bundle is a small static website you host on **GitHub Pages** so TikTok can verify your app's
Website / Terms of Service / Privacy Policy URLs.

## Files
- `index.html` — landing page (your **Website / Web-Desktop URL**)
- `terms.html` — **Terms of Service** page
- `privacy.html` — **Privacy Policy** page
- `tiktok-callback.html` — OAuth **redirect** page (shows the login code to copy)
- `icon.jpg` — 1024×1024 app icon (use as the TikTok **App icon** + favicon)

> Replace **USERNAME** below with your GitHub username. Use a **user site** repo so files sit at the domain root
> (this makes TikTok verification easy).

## 1) Create the GitHub Pages site
1. Create a new **public** repo named exactly: `USERNAME.github.io`
2. Upload all files from this bundle to the repo **root** (index.html must be at root).
3. Repo → **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main` / `/root` → Save.
4. Wait ~1 minute. Your site goes live at: `https://USERNAME.github.io/`

## 2) URLs to paste into the TikTok Developer app
| TikTok field | Value |
|---|---|
| Web/Desktop URL (Website) | `https://USERNAME.github.io/` |
| Terms of Service URL | `https://USERNAME.github.io/terms.html` |
| Privacy Policy URL | `https://USERNAME.github.io/privacy.html` |
| Login Kit → Redirect URI | `https://USERNAME.github.io/tiktok-callback.html` |

## 3) Verify the URL in TikTok ("URL properties")
1. In the TikTok Developer Portal, open **URL properties** (top-right) → **Add/Verify**.
2. TikTok gives you a verification method — usually a **verification .txt file** (e.g. `tiktokXXXXXXXXXXXX.txt`)
   or a **meta tag**.
   - **File method (recommended):** commit that exact file to the repo **root**, so it is served at
     `https://USERNAME.github.io/tiktokXXXXXXXXXXXX.txt`, then click **Verify**.
   - **Meta-tag method:** paste the given `<meta name="tiktok-developers-site-verification" ...>` tag into
     the `<head>` of `index.html`, redeploy, then click **Verify**.
3. Verify the same domain again under **Content Posting API → Verify domains** (needed only if you upload via
   `pull_by_url`). If you upload via `FILE_UPLOAD` instead, domain verification for posting is not required —
   but the Website/Terms/Privacy verification above is still required for review.

## 4) App icon
Use `icon.jpg` as the TikTok **App icon** (1024×1024) and it also serves as the site favicon.

## Notes
- GitHub Pages serves HTTPS automatically for `*.github.io` (TikTok requires HTTPS). ✓
- These pages are professional starter templates; review/customize for your business and, if possible,
  have them checked legally.
- Prefer a **custom domain** later? Add it in Settings → Pages and verify that domain in TikTok the same way.
