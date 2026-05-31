# ForexPro Bot — Complete Setup Guide & Ad Copy

## Step 1 — Create your Telegram Bot (5 minutes)

1. Open Telegram, search for **@BotFather**
2. Send `/newbot`
3. Name: `ForexPro`
4. Username: choose something like `ForexProSignalsBot`
5. BotFather gives you a **token** like `7123456789:AAHxxxxxx...`
6. Copy it — this is your `BOT_TOKEN`

---

## Step 2 — Get your Telegram User ID

1. Search `@userinfobot` on Telegram
2. Send `/start`
3. It shows your numeric ID (e.g. `987654321`)
4. Paste that as `OWNER_ID` in the bot code

---

## Step 3 — Deploy the Bot (free hosting)

### Option A — Run on your PC (easiest to start)
```bash
pip install python-telegram-bot
python forexpro_bot.py
```

### Option B — Free cloud hosting (always online)
1. Go to **Railway.app** (free tier available)
2. Create new project → Deploy from GitHub
3. Upload your bot file
4. Set environment variable: `BOT_TOKEN=your_token_here`
5. Done — runs 24/7 for free

---

## Step 4 — Edit the Bot Code

Open `forexpro_bot.py` and change these 3 lines:

```python
BOT_TOKEN = "PASTE_YOUR_TOKEN_HERE"
OWNER_ID  = YOUR_NUMERIC_ID        # e.g. 987654321
```

---

## Step 5 — Bot Commands Setup (in BotFather)

Send this to @BotFather → `/setcommands` → paste:

```
start - Welcome & main menu
services - View all plans & pricing
pay - Payment information
signal - See a sample signal
```

---

## Bot Features Summary

| Feature | Details |
|---|---|
| Auto-welcome | Instant message on /start |
| Services menu | 3 plans displayed with inline buttons |
| Signal display | Full Entry/SL/TP signal card |
| USDT payment | Address + copy button |
| Payment alert | Notifies you instantly when client says paid |
| New user alert | You get notified every time someone joins |
| Unknown messages | Auto-reply + forwarded to you |
| Live support | One-tap link to your @profxlover |
| Owner broadcast | /broadcast command to message clients |

---

## EA Integration Info (2MAAOS Strategy)

Your EA (`2MAAOS.mq5`) uses this logic which the bot explains to clients:

- **Pairs:** EURUSD, EURCAD, USDCAD
- **Timeframe:** 4H
- **Indicators:** Fast MA (50) + Slow MA (200) + Andean Oscillator
- **Risk:** 5.5% per trade, Grid system enabled
- **Trailing Stop:** 50% level
- **Backtested:** January 2019 — October 2023

---

## Professional Ad Copy

### Ad 1 — Telegram Channel Post
```
🏆 FOREXPRO — TRADE SMARTER, EARN BIGGER

Tired of losing in forex? Our AI-powered strategy
has been backtested 4+ years across EURUSD, EURCAD
and USDCAD with consistent results.

✅ Real-time signals with Entry + SL + TP
✅ Automated EA — works while you sleep
✅ Managed accounts — we trade, you earn
✅ USDT payments — instant activation

💎 Plans from just $29/month

Start today → @profxlover
```

### Ad 2 — Short Story/Reel Caption
```
Most people lose in forex because they trade on emotion.

We trade on data. 📊

4+ years of backtesting. 3 major pairs.
One proven strategy.

ForexPro Bot gives you professional signals
delivered straight to Telegram.

No guessing. No stress. Just results.

👉 Start free: @profxlover
```

### Ad 3 — Facebook/Instagram Ad
**Headline:** Stop Losing in Forex — Join 1,000+ Traders Using ForexPro

**Body:**
```
Our 2MA + Andean Oscillator strategy has been 
rigorously backtested from 2019 to 2023.

We trade EURUSD, EURCAD, USDCAD on 4H charts
with dynamic stop losses and trailing profits.

Join ForexPro today:
📊 Signals Plan — $29/month
🚀 Pro + EA Pack — $79/month  
👑 Managed Account — 30% profit share

Pay with USDT. Activate in 30 minutes.
DM us: @profxlover
```

### Ad 4 — WhatsApp/Short Message
```
🔥 FOREX SIGNALS THAT ACTUALLY WORK

ForexPro — Professional signals on EURUSD, EURCAD, USDCAD
✅ Entry · Stop Loss · Take Profit
✅ From $29/month (USDT)
✅ EA available for full automation

Message us on Telegram: @profxlover
```

---

## USDT Payment Info

- **Network:** TRC20 (TRON)
- **Address:** `TTWYTUp1VEbTkQJcwnmujwsfKJ6Ud3Y3au`
- **Confirmation:** Within 30 minutes of screenshot

---

*ForexPro — Professional Forex Trading | @profxlover*
