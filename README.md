# 侍AI — Samurai AI Agent on TON Blockchain

> Autonomous intelligence. Forged on TON. Guided by Bushido.

## 🚀 Deploy to Vercel (3 Steps)

### Step 1 — Upload to GitHub
1. Create a new GitHub repository
2. Upload all files from this ZIP (keep folder structure)
3. Commit & push

### Step 2 — Import to Vercel
1. Go to [vercel.com](https://vercel.com) → New Project
2. Import your GitHub repository
3. Vercel auto-detects the config from `vercel.json`

### Step 3 — Add Environment Variable
In Vercel Dashboard → Settings → Environment Variables:
```
ANTHROPIC_API_KEY = sk-Mu7YUkMYke4UGqFL7AFbZNF2S1D6AsMXTYhkQBiFJAmE3P88
```

That's it! Your site is live 🎌

---

## 📁 Project Structure

```
samurai-ai/
├── public/
│   ├── index.html                 # Main website
│   └── tonconnect-manifest.json   # TON Connect config ⚠️ UPDATE URL
├── api/
│   └── chat.js                    # Vercel serverless function (Claude AI)
├── vercel.json                    # Vercel configuration
└── README.md
```

---

## ⚙️ Configuration

### Update TON Connect Manifest
Edit `public/tonconnect-manifest.json` — replace URL with your Vercel domain:
```json
{
  "url": "https://YOUR-APP.vercel.app",
  "name": "侍AI Agent",
  "iconUrl": "https://YOUR-APP.vercel.app/icon.png"
}
```

### Get Anthropic API Key
1. Go to [console.anthropic.com](https://console.anthropic.com)
2. API Keys → Create Key
3. Add to Vercel environment variables as `ANTHROPIC_API_KEY`

---

## 💎 TON Wallet Support
- **Tonkeeper** — Most popular (iOS, Android, Browser)
- **TonHub** — Advanced multi-sig
- **MyTonWallet** — Official TON Foundation
- **OpenMask** — Browser extension
- All wallets via TON Connect 2.0

---

## 🛠 Tech Stack
- **Frontend**: Vanilla HTML/CSS/JS — no build tools
- **AI Backend**: Vercel Serverless + Anthropic Claude API
- **Wallet**: @tonconnect/ui v2.0.6 (CDN)
- **Blockchain**: TON Network (mainnet)

---

*武士道 × デジタル — Bushido × Digital*
