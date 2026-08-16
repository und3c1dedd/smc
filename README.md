# SMC Signal Chain

A live dashboard that embeds a TradingView chart and receives Buy/Sell alerts
from TradingView via webhook, displaying them next to a manual confirmation
checklist for your HTF → 15M → 1M SMC system.

**Important scope note:** This app *displays* signals sent from TradingView.
It does **not** place real trades with a broker. Wiring this up to actually
execute orders on a live account is a separate, higher-stakes step (broker
API keys, real money, real risk) — this project intentionally stops short of
that so you can see and manually confirm every signal first.

---

## 1. Local setup

```bash
npm install
cp .env.example .env.local
# fill in .env.local with your Upstash credentials + a secret (see step 2)
npm run dev
```

Visit `http://localhost:3000`.

## 2. Create a free Redis store (Upstash)

Signals need somewhere to live between requests (Vercel functions don't keep
memory between calls). Upstash's free tier is the standard fix:

1. Go to https://upstash.com → sign up free → **Create Database** (Redis).
2. Open the database → **REST API** tab.
3. Copy `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` into your env vars.

## 3. Deploy to Vercel

1. Push this folder to a GitHub repo.
2. Go to https://vercel.com/new and import the repo.
3. In **Project Settings → Environment Variables**, add:
   - `UPSTASH_REDIS_REST_URL`
   - `UPSTASH_REDIS_REST_TOKEN`
   - `ALERT_SECRET` (make up any random string — e.g. `sk_9f2...`)
4. Deploy. Your webhook URL will be:
   `https://YOUR-PROJECT.vercel.app/api/webhook`

## 4. Connect a TradingView alert

1. On TradingView, open a chart, build your condition (e.g. a Pine Script
   strategy/indicator that flags your MSS + FVG setup, or even a simple
   built-in condition to start).
2. Click **Alert** → set your condition.
3. Under **Notifications**, enable **Webhook URL** and paste:
   `https://YOUR-PROJECT.vercel.app/api/webhook`
4. In the **Message** box, use JSON (TradingView fills in `{{...}}` placeholders):

```json
{
  "secret": "sk_9f2...",
  "symbol": "{{ticker}}",
  "side": "buy",
  "price": {{close}},
  "note": "1M MSS confirmed after liquidity sweep"
}
```

   Use `"side": "sell"` on your short-side alert. `secret` must match the
   `ALERT_SECRET` you set in Vercel.

   Note: Webhook alerts require a TradingView **paid plan** (Essential or
   higher) — this is a TradingView limitation, not something this app can
   work around.

5. Save the alert. Next time it fires, the signal appears in your dashboard's
   live feed within ~5 seconds (the page polls `/api/signals` every 5s).

## 5. Project structure

```
app/
  page.jsx              # dashboard: chart + checklist + live feed
  api/webhook/route.js  # POST target for TradingView alerts
  api/signals/route.js  # GET latest signals (polled by the frontend)
components/
  TradingViewWidget.jsx # official embeddable chart widget
lib/
  redis.js              # Upstash client
```

## 6. Extending this

- **Multiple symbols/timeframes:** add a `timeframe` field to the alert JSON
  and filter the feed by it.
- **Sound/browser notification on new signal:** compare the latest signal id
  against the previous poll in `page.jsx` and fire a `Notification` or audio
  cue when it changes.
- **Real order execution:** would require integrating a broker's own API
  (e.g. OANDA, Alpaca, MetaAPI for MT4/5) with proper auth, position sizing,
  and safeguards — treat this as a distinct project with real financial risk,
  not a small add-on.
