# SabseSasta — Public site

Static single-page site for [sabsesastatech.in](https://sabsesastatech.in).

## Files
- `index.html` — landing page (Play Store link, features, contact)
- `privacy.html` — DPDPA-compliant privacy policy (required for Play Store review)

## Deploy to Vercel (5 minutes, free)

### 1. Push to GitHub
```bash
cd /app/site
git init
git add .
git commit -m "SabseSasta landing + privacy policy"
git branch -M main
# Create empty repo at github.com/YOU/sabsesasta-site first
git remote add origin https://github.com/YOU/sabsesasta-site.git
git push -u origin main
```

### 2. Import into Vercel
1. Sign in at https://vercel.com (use GitHub SSO)
2. Click **Add New → Project**
3. Import the `sabsesasta-site` repo
4. Framework preset: **Other** (it's a plain HTML site — no build step)
5. Click **Deploy**
6. Vercel gives you a URL like `sabsesasta-site.vercel.app` — verify it loads

### 3. Point sabsesastatech.in at Vercel

In Vercel dashboard: **Project → Settings → Domains → Add Domain** → enter `sabsesastatech.in` and also `www.sabsesastatech.in`.

Vercel will show you the DNS records to add. In GoDaddy:

1. Log in to https://dcc.godaddy.com
2. My Products → find `sabsesastatech.in` → click **DNS**
3. Delete the default parked records
4. Add two records:

| Type  | Name | Value                    | TTL   |
|-------|------|--------------------------|-------|
| A     | @    | 76.76.21.21              | 600   |
| CNAME | www  | cname.vercel-dns.com     | 600   |

5. Save. DNS propagation takes 5–30 minutes.
6. Back in Vercel, the domain will flip from "Invalid" → "Valid" — SSL is issued automatically.

### 4. Verify
- Landing page: https://sabsesastatech.in
- Privacy policy: https://sabsesastatech.in/privacy.html — **this is the URL you paste into Play Console**

## Before you submit to Play Store — quick edits

Edit `privacy.html` and replace these placeholders with your real info:

- Line ~112: **Name:** `[Your name]`
- Line ~114: **Address:** `[Your city, India]`

You can commit + push again; Vercel auto-redeploys within seconds.
