# Trading Robot 🤖

We're building a robot that trades stocks with **pretend money** first.
Small steps. One at a time. Nothing scary.

Dashboard snapshot (pretend-money account, last published 2026-12-25 by `publish_dashboard.py`): https://mrrishit909.github.io/trading-bot-live/

## The steps

1. ✅ Say hi to the pretend-money account: `step1_say_hi.py`
2. ✅ Look up a stock price: `step2_look.py`
3. ✅ Buy 1 pretend share: `step3_buy.py`
4. ✅ Sell it back: `step4_sell.py`
5. ✅ "Don't be dumb" safety rules: `safety.py`, `settings.py`, `step5_safety_demo.py`
6. ✅ A simple robot that follows one rule: `robot.py`, `step6_robot.py`
7. ✅ A diary of every move: `diary.py`, `step7_robot.py`, `show_diary.py`
8. ✅ Run by itself + a webpage: `auto_run.py`, `dashboard.py`
9. ✅ The AI brain (advisory only): `ai_brain.py`, `step9_ai_advisor.py`
10. ✅ Scan a big list, trade the worthy ones: `universe.py`, `scanner.py`, `step10_scan_and_trade.py`

## Step 10: scan the whole big list

`universe.py` holds 300 large, liquid US stocks. Each run:
- checks everything we own and SELLS it if any of:
  - it's down more than `STOCK_STOP_LOSS_PCT` (10%) from what we paid (emergency stop)
  - it's UP, but has fallen `TRAILING_STOP_PCT` (10%) from its recent high, to lock in
    the gain instead of waiting for the slow average to catch up and give it back
  - the 5-day average has dropped a clear margin below the 20-day average
    (`SELL_BUFFER_PCT` in `scanner.py`, so tiny wiggles don't cause whipsaw)
- only buys when the S&P 500 itself is trending up (`USE_MARKET_FILTER`)
- scans all 300; a candidate must be trending up, up over the past 3 months,
  and not overbought (RSI ≤ 78)
- ranks them by **3- and 6-month momentum** (not last week's noise)
- buys the top picks, sized by volatility so each carries similar risk
  (fractional shares, so price doesn't matter), up to `MAX_STOCKS_HELD`,
  skipping anything sold in the last `REBUY_COOLDOWN_DAYS` days

```
./venv/bin/python step10_scan_and_trade.py            (really paper-trades)
./venv/bin/python step10_scan_and_trade.py --pretend   (talk only)
```

`auto_run.py` now runs `step10_scan_and_trade.py` + `step9_ai_advisor.py` each cycle.
The AI advisor looks at what we own plus the scanner's shortlist.

## The AI brain

`step9_ai_advisor.py` asks Claude what it would do with each stock (reading
prices + the average signal + recent news) and writes its opinion to the diary.
It does NOT trade. It just gives opinions we can score later.
Costs about a third of a cent per run. Needs `ANTHROPIC_API_KEY` in `.env`.

```
./venv/bin/python step9_ai_advisor.py
```

`auto_run.py` runs the dumb robot AND the AI advisor every cycle, so both
pile up in the diary.

## Grading them: compare.py

After a few weeks of data, this lines up every decision against what the
price actually did afterwards and tells you if either strategy beat just
staying invested.

```
./venv/bin/python compare.py        (judge 3 trading days forward)
./venv/bin/python compare.py 5      (judge 5 trading days forward)
```

## Everyday use

Open two terminal windows:

```
# window 1: let the robot run itself (only trades when market is open)
cd ~/trading-robot && ./venv/bin/python auto_run.py

# window 2: watch it in your browser
cd ~/trading-robot && ./venv/bin/python dashboard.py
# then open http://localhost:8777
```

Check the diary anytime:
```
./venv/bin/python show_diary.py
./venv/bin/python show_diary.py trades
```

## First-time setup

1. Get free pretend-money keys from Alpaca (see below).
2. Copy `.env.example` to a new file named `.env`.
3. Paste your keys into `.env`.
4. Run step 1:
   ```
   ./venv/bin/python step1_say_hi.py
   ```

## How to get Alpaca keys (free, no money needed)

1. Go to https://alpaca.markets and sign up.
2. After logging in, find the toggle that says **Paper / Live** and set it to **Paper**.
   (Paper = pretend money.)
3. On the Paper account dashboard, find **"API Keys"** and click **Generate**.
4. It shows you a **Key** and a **Secret**. Copy both into your `.env` file.
   The secret is only shown once. If you lose it, just generate new ones.
