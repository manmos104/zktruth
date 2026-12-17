<p align="center">
  <img src="public/zktruth-logo.png" alt="zkTruth" width="320" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/TON-0098EA?style=for-the-badge" alt="TON" />
  <img src="https://img.shields.io/badge/Telegram_Mini_App-26A5E4?style=for-the-badge" alt="Telegram Mini App" />
  <img src="https://img.shields.io/badge/Next.js-16-black?style=for-the-badge" alt="Next.js" />
  <img src="https://img.shields.io/badge/License-MIT-blue?style=for-the-badge" alt="License" />
</p>

# zkTruth — Proof of Capture

> **Establish trust at the moment of capture, not after the fact.**

zkTruth is a Proof of Capture application built on **TON** and delivered as a **Telegram Mini App**. It cryptographically binds media to the moment it was captured, so anyone can later verify when and where it was taken, who captured it, and that it has not been modified since.

In a world where AI-generated deepfakes are indistinguishable from reality, after-the-fact detection is a losing game. zkTruth takes the other side: prove authenticity at the source.

- 🤖 **Bot**: [@zktruth_bot](https://t.me/zktruth_bot)
- 📣 **Channel**: [@zktruth_capture](https://t.me/zktruth_capture)

---

## How It Works

```
📸 CAPTURE  →  🔐 HASH & SIGN  →  ⛓ ANCHOR & SHARE
```

### 1. Capture
Take a photo or video in the app. GPS coordinates, UTC timestamp, and device metadata are embedded in real time.

### 2. Hash & Sign
A **SHA-256** content hash is generated at capture time, creating a tamper-proof fingerprint of the exact media.

### 3. Anchor & Share
The proof is anchored on the **TON** blockchain and published through the Telegram channel. Each proof gets a shareable `/proof/<hash>` page with OGP cards for X, Farcaster, and other platforms.

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Proof of Capture** | Trust established at the moment of capture, not by later analysis |
| **Content Hashing** | SHA-256 fingerprint generated at capture time; any modification is detectable |
| **TON Anchoring** | Immutable timestamp and proof record on the TON blockchain |
| **Telegram Native** | Mini App capture flow, Bot API channel publishing, TON Connect wallet |
| **Real-Time Metadata** | GPS, UTC time, and device info bound to the capture |
| **Shareable Proofs** | `/proof/<hash>` pages with OGP cards for social sharing |
| **Leaderboard & Mint** | Capture activity ranking and mint functionality |
| **Mobile-First PWA** | Optimized for iPhone/Android with native camera access |

---

## Technology Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| Frontend | Next.js 16 + React 19 | PWA / Mini App interface |
| Platform | Telegram Mini App (`@twa-dev/sdk`) | In-Telegram capture and sharing |
| Blockchain | TON (`@ton/ton`, `@ton/core`, TON Connect) | Proof anchoring and wallet connection |
| Integrity | SHA-256 | Tamper detection |
| Storage | Cloudflare R2 (S3-compatible) | Media storage |
| Cache / Data | Upstash Redis | Leaderboard and app data |
| Hosting | Vercel | Deployment |

---

## Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn

### Installation

```bash
git clone https://github.com/manmos104/zktruth.git
cd zktruth
npm install --legacy-peer-deps
```

### Development

```bash
# HTTP (desktop browser testing)
npm run dev

# HTTPS (required for mobile camera access)
npm run dev:https
```

Open [https://localhost:3000](https://localhost:3000) in your browser.

---

## Use Cases

- **🏛 Citizen Journalism** — Verify footage and eyewitness reports from conflict zones
- **⚖️ Legal Evidence** — Tamper-proof photographic evidence
- **🌱 Environmental Monitoring** — Authenticated deforestation and pollution records
- **🎨 Content Authenticity** — Creators prove original authorship against AI copies
- **🗳 Election Monitoring** — Verified records of polling stations

---

## Honest Limitations

zkTruth proves **when, where, and by whom** media was captured, and that it has not been modified since capture.

It does **not** prove that the content itself is true. Photographing a screen that shows fake content still produces a valid proof of that photograph. Proof of Capture is a foundation for verification — not a substitute for judgment.

---

## Project Links

- **Telegram Bot**: [t.me/zktruth_bot](https://t.me/zktruth_bot)
- **Telegram Channel**: [t.me/zktruth_capture](https://t.me/zktruth_capture)
- **GitHub**: [github.com/manmos104/zktruth](https://github.com/manmos104/zktruth)

---

## License

MIT License — see [LICENSE](LICENSE) for details.

---

<p align="center">
  <b>zkTruth — Where every capture tells the truth.</b>
</p>
