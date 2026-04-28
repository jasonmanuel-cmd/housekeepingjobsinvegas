# Housekeeping Jobs in Vegas

A clean, local platform connecting homeowners with domestic workers in Las Vegas.

## Pages

| Page | Description |
|------|-------------|
| `index.html` | Homepage with hero, how-it-works, and contact |
| `apply.html` | Job application form for domestic workers |
| `post-request.html` | Cleaning request form for homeowners |
| `admin.html` | Admin dashboard to review submissions |

## Deploy to Vercel

### Option A — Vercel CLI (recommended)

```bash
npm i -g vercel
vercel
```

### Option B — Vercel Dashboard (drag & drop)

1. Go to [vercel.com/new](https://vercel.com/new)
2. Drag this entire folder into the upload area
3. Click **Deploy**
4. Add your custom domain `housekeepingjobsinvegas.com` under **Settings → Domains**

## Connecting a Custom Domain

1. In your Vercel project → **Settings → Domains**
2. Add `housekeepingjobsinvegas.com` and `www.housekeepingjobsinvegas.com`
3. Update your domain registrar's DNS with the A/CNAME records Vercel provides

## File Structure

```
housekeepingjobsinvegas.com/
├── index.html
├── apply.html
├── post-request.html
├── admin.html
├── styles.css
├── vercel.json
└── README.md
```
