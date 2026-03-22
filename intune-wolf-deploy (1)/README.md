# Intune × Wolf Connection

## Deploy to Vercel

### Option 1 — Vercel CLI (fastest)

```bash
# Install Vercel CLI if you don't have it
npm i -g vercel

# Navigate to this folder
cd intune-wolf-deploy

# Deploy
vercel

# Or deploy straight to production
vercel --prod
```

### Option 2 — Vercel Dashboard (no CLI needed)

1. Go to [vercel.com/new](https://vercel.com/new)
2. Click **"Upload"** (or drag this entire folder)
3. It auto-detects the static site config
4. Click **Deploy**

### Option 3 — GitHub → Vercel (auto-deploys on push)

1. Push this folder to a GitHub repo
2. Go to [vercel.com/new](https://vercel.com/new)
3. Import the repo
4. Vercel auto-detects `vercel.json` and deploys
5. Every push to `main` auto-deploys

---

## URLs after deployment

| Page | URL |
|------|-----|
| Home (Wolf × Intune) | `your-domain.vercel.app/` |
| Wrapped results | `your-domain.vercel.app/wrapped` |
| Wrapped with params | `your-domain.vercel.app/wrapped?name=Austin&wolf=Annie` |
| Wrapped with encoded result | `your-domain.vercel.app/wrapped?r=...` |

## File structure

```
├── vercel.json          # Vercel config (clean URLs, rewrites)
├── public/
│   ├── index.html       # Wolf Connection × Intune (Home + Journey tabs)
│   └── wrapped.html     # Intune Wrapped (personalized results + Unity reveal)
└── README.md
```

## Features

- **Home tab** — Wolf grid, connection module, gamified discovery language
- **Journey tab** — Interactive 13-Key body map with unlock tracking
- **Wrapped** — Personalized ceremony with Unity 13th Key reveal
- **Identity cards** — Downloadable PNG share cards
- **localStorage** — Remembers returning users
- **URL params** — `?name=`, `?wolf=`, `?freq=`, `?r=` for deep linking
- **Zero backend** — Everything runs client-side
