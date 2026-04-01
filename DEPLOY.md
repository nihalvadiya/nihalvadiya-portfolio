# 🚀 Deployment Guide — nihalvadiya.online

## Files
- `index.html` — Your complete portfolio (single file, zero dependencies)

---

## Option 1: Netlify (Recommended — Free & Fastest)

1. Go to netlify.com → Sign up
2. Click "Add new site" → "Deploy manually"
3. Drag and drop the `index.html` file
4. Live at a Netlify URL instantly

### Connect nihalvadiya.online
5. Site settings → Domain management → Add custom domain → `nihalvadiya.online`
6. At your domain registrar, add:

| Type  | Name | Value              |
|-------|------|--------------------|
| A     | @    | 75.2.60.5          |
| CNAME | www  | your-site.netlify.app |

7. Back in Netlify → Verify DNS → Enable HTTPS (free SSL, automatic)

---

## Option 2: Vercel

1. Go to vercel.com → New Project → Upload folder with `index.html`
2. Click Deploy
3. Settings → Domains → Add `nihalvadiya.online`
4. At registrar:

| Type  | Name | Value                   |
|-------|------|-------------------------|
| A     | @    | 76.76.21.21             |
| CNAME | www  | cname.vercel-dns.com    |

---

## Option 3: GitHub Pages

1. Create repo, upload `index.html` to root
2. Settings → Pages → Deploy from branch `main`
3. Custom domain: `nihalvadiya.online`
4. At registrar:

| Type | Name | Value                   |
|------|------|-------------------------|
| A    | @    | 185.199.108.153         |
| A    | @    | 185.199.109.153         |
| CNAME| www  | yourusername.github.io  |

---

## Personalise After Deployment

Open `index.html` and update:
- Replace `https://github.com` with your real GitHub URL
- Replace `https://linkedin.com` with your real LinkedIn URL
- `href="Nihalvadiya.pdf" download` — host your PDF and update this path

DNS propagation: 5 min – 48 hours. Check at dnschecker.org
