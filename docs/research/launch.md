# Launch research: video costs, country and niche

Researched December 2026. Prices are public list prices in USD, read from each provider's pricing page on 6–7 December 2026 (links at the end). They change, so check them again before signing up.

## Summary

- **Video hosting:** start with **Cloudflare R2 storage plus our own 480p MP4 encoding**. It costs about **$0.004 per 1,000 views** because R2 has no egress fee. If we would rather not run our own encoder, **Cloudflare Stream** is the simplest managed option at about **$0.50 per 1,000 views**.
- **Launch country:** **Nigeria**.
- **Launch niche:** **comedy skits**, with music as the second niche.
- **Break-even:** on R2, hosting for the launch scenario (900,000 minutes watched a month) is covered by about **130 tips of ₦500 a month**. On Cloudflare Stream it takes about **16,700 tips a month**, so the hosting choice decides how early we can break even.

## Assumptions

| Assumption | Value | Why |
|---|---|---|
| Video quality | 480p at about 1 Mbps (video plus audio) | Small enough for prepaid data, sharp enough on a phone |
| Data per minute | 1 Mbps × 60 s ÷ 8 = **7.5 MB per minute** | |
| Average watch time per view | **30 seconds** | Clips are capped at 60 s (`web/config.js`); people often swipe early |
| Minutes delivered per 1,000 views | 1,000 × 0.5 = **500 minutes** = 3.75 GB | |
| Launch scenario | 2,000 daily viewers × 15 minutes a day × 30 days = **900,000 minutes a month** (6,750 GB) | About 40% of the 5,000-user G3 goal, active daily |
| Uploads | 2,000 new videos a month, 45 seconds on average = 1,500 minutes a month. After 6 months: about 9,000 minutes stored | 100 creators (G3) posting about 5 times a week |
| Average tip | ₦500 | Between the smallest gift (₦200) and the larger ones in the app |
| Platform share of a tip | 20% (`platformFee` in `web/config.js`) | |
| Payment processing | 3% of the tip (estimate, to be confirmed with the chosen provider) | |
| Exchange rate | ₦1,500 = $1 (round figure; update with the current rate) | |

The platform keeps ₦500 × 20% = ₦100 per ₦500 tip. After an estimated 3% processing cost (₦15), that leaves **₦85, about $0.057**.

## Hosting options compared

### Cost per 1,000 views at 480p (500 minutes, 3.75 GB)

| Option | How it is billed | Delivery cost per 1,000 views | Encoding | Storage |
|---|---|---|---|---|
| **Cloudflare R2 + own encoding** | Storage per GB, requests per million, egress free | **≈ $0.004** (about 10 read requests per view at $0.36 per million; egress $0) | Our own ffmpeg job (server cost not included) | $0.015 per GB-month; first 10 GB a month free |
| **Bunny CDN (Standard network)** | Bandwidth per GB by region | **$0.225** (3.75 GB × $0.06 per GB, Middle East & Africa) | Bunny Stream encoding, or our own | From $0.01 per GB |
| **Bunny CDN (Volume network)** | One global rate per GB | **$0.019** (3.75 GB × $0.005 per GB) | as above | as above |
| **Mux** | Per minute delivered (up to 720p) | **$0.40** (500 × $0.0008). First 100,000 minutes a month free | Free at "basic" quality; $0.025 a minute at "plus" | $0.0024 per minute per month (up to 720p) |
| **Cloudflare Stream** | Per minute delivered, any quality | **$0.50** (500 × $1 per 1,000 minutes) | Free | $5 a month per 1,000 minutes stored |

Notes:

- **Cloudflare Stream and Mux charge per minute watched, not per byte.** A 480p minute costs the same as a 1080p minute, so a low-data app does not save money on them.
- **Bunny's Volume network** has fewer locations than the Standard network and no Africa-specific price. The Standard network is the safer choice for viewers in Lagos or Nairobi until we have measured speeds.
- **R2** is storage, not a video service. We would encode one 480p MP4 per upload (the app already limits uploads to 60 s and 50 MB) and serve it from a custom domain through Cloudflare's cache. There is no adaptive streaming, which is acceptable for 60-second clips at 480p. Requests are billed per million; the 10-requests-per-view figure is an estimate for MP4 range requests.
- The Bunny Stream product page itself was not read for this report, only the Bunny CDN page; Bunny Stream bills delivery as CDN bandwidth, so check its page for any Stream-only charges.

### Monthly cost in the launch scenario (900,000 minutes watched, 9,000 minutes stored)

| Option | Delivery | Storage | Total a month |
|---|---|---|---|
| Cloudflare R2 + own encoding | ≈ $6.50 (18 million requests) | ≈ $1 (≈ 70 GB of 480p files) | **≈ $7.50** plus a small encoding server |
| Bunny CDN, Volume network | ≈ $34 | ≈ $1–2 | **≈ $36** |
| Bunny CDN, Standard network | ≈ $405 | ≈ $1–2 | **≈ $407** |
| Mux | ≈ $640 (800,000 paid minutes × $0.0008) | ≈ $22 | **≈ $662** |
| Cloudflare Stream | $900 | $45 (prepaid in 1,000-minute blocks) | **≈ $945** |

### Recommendation

1. **Launch on Cloudflare R2 with our own 480p encoding.** It is about 100 times cheaper than the managed per-minute services at launch volumes, and egress stays free as we grow, which matters because watch time grows faster than revenue in a new app.
2. **Fallback:** if running an encoder slows the MVP down, start on **Cloudflare Stream** (free encoding, no servers) and move videos to R2 once watch time passes roughly 100,000 minutes a month, where Stream costs about $100 a month.
3. Revisit **Bunny Stream on the Standard network** if we need adaptive streaming for poor connections: it costs about half of Stream per view and has African locations.

## Viewer data cost

At 7.5 MB a minute, a viewer uses about **450 MB an hour** of watching. That is a real cost on prepaid data in our markets. Keeping 480p as the top quality, with a lower "data saver" option later, keeps the app affordable to watch.

## Launch country: Nigeria

Reasons:

- **Largest audience.** Nigeria is Africa's most populous country, with a large, young, online audience and a very active creator scene.
- **Creators who already want to earn.** Nigerian comedy skits and Afrobeats are among the most-watched African content online, yet big platforms pay little or nothing there, which is the problem this app solves.
- **Payments are ready.** Paystack and Flutterwave are Nigerian, and OPay and PalmPay are widely used wallets. The app already supports them and uses NGN (`web/config.js`).
- **The prototype is already set up for it.** Currency, locale and gift prices are in naira.

Risks: the naira's exchange rate moves a lot (hosting is billed in dollars, tips arrive in naira), and data is expensive for viewers. Keeping hosting cost near zero (R2) protects us from the first; 480p protects viewers from the second.

**Second country: Kenya.** M-Pesa makes tipping and payouts easy, and it is a good next market once Nigeria works.

## Launch niche: comedy skits

Reasons:

- Skits are short, so they fit the 60-second limit and cost little to host and to watch.
- Skit makers already post daily and have fans who share and follow them, which drives the 5,000-user goal.
- Fans tip people who make them laugh, and brands already pay skit makers for placements, which matches the app's brand-deal plan.
- One niche keeps the launch focused: recruit the first 100 creators from one community, then add **music** (Afrobeats covers and dance) as the second niche.

## Break-even: tips needed each month to cover hosting

Each ₦500 tip leaves the platform about $0.057 (see Assumptions).

| Option | Hosting per 1,000 views | Tips per 1,000 views to cover it | Launch-scenario hosting a month | Tips a month to cover it |
|---|---|---|---|---|
| Cloudflare R2 + own encoding | ≈ $0.004 | < 0.1 | ≈ $7.50 | **≈ 130** |
| Bunny CDN, Volume | $0.019 | 0.3 | ≈ $36 | ≈ 640 |
| Bunny CDN, Standard | $0.225 | 4 | ≈ $407 | ≈ 7,200 |
| Mux | $0.40 | 7 | ≈ $662 | ≈ 11,700 |
| Cloudflare Stream | $0.50 | 9 | ≈ $945 | ≈ 16,700 |

How to read it: in the launch scenario (about 1.8 million views a month), the R2 setup breaks even on hosting with about 130 tips of ₦500 a month, roughly one tip for every 15 daily viewers each month. On Cloudflare Stream the same audience would need about 16,700 tips a month, more than eight per daily viewer.

The general formula, to rerun with real numbers:

```
tips needed per month = hosting cost per month ÷ (average tip × platform fee − processing cost)
hosting cost per month = minutes watched × price per minute          (Stream, Mux)
                       = minutes watched × MB per minute ÷ 1,000 × price per GB   (Bunny, R2 egress = 0)
```

This covers hosting only. Servers, SMS for sign-in, payouts and people are extra.

## Sources

- [Cloudflare Stream pricing](https://developers.cloudflare.com/stream/pricing): $5 a month per 1,000 minutes stored, $1 per 1,000 minutes delivered, free encoding, no bandwidth fees.
- [Cloudflare R2 pricing](https://developers.cloudflare.com/r2/pricing): $0.015 per GB-month, Class A $4.50 and Class B $0.36 per million requests, free egress, free tier of 10 GB-month.
- [Bunny CDN pricing](https://bunny.net/pricing/cdn/): Standard network Middle East & Africa $0.06 per GB; Volume network from $0.005 per GB; $1 monthly minimum.
- [Bunny Stream pricing](https://bunny.net/pricing/stream/) (check for Stream-only charges).
- [Mux video pricing](https://www.mux.com/docs/pricing/video): up to 720p, delivery $0.0008 a minute, storage $0.0024 a minute a month, plus-quality encoding $0.025 a minute (basic free), 100,000 free delivery minutes a month.
