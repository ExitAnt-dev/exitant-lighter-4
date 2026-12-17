# ExitAnt Lighter

Deploy this automated trading bot to **your own Render account** as a background worker. The bot runs from a prebuilt Docker image;
this repository contains **only the Render Blueprint (`render.yaml`)** — no source code. One repository per image tag (`exitant-lighter-1` … `-4`).

**ExitAnt Lighter** runs three strategies in one bot on one account, with the rules of the TanQuant backtest engine on the exchange's
own candles (daily, 4-hour or 1-hour — chosen in the bot):

- 🐢📈 **Larry Turtle** — the Turtle + Larry Connors RSI2 merge (also Turtle only or Connors only)
- 📐 **R-R** — the Fibonacci ladder of TanQuant's “R-R + Larry Turtle (combo)” screen (long)
- 🧩 **DCA** — the split buying of TanQuant's “Larry Turtle DCA (merge)” screen (long)

Run any one alone, any two, or all three on the same account. In the bot choose **🧩 Pick strategies (Larry Turtle · R-R · DCA)**, or copy a
TanQuant result with **“Copy bot setup”** from the combo or merge screen, paste it into the bot, and switch strategies on or off later under
**🔧 Change Settings → 🧩 Strategies on/off** (to run R-R or DCA without Larry Turtle, switch Larry Turtle off there). The shares of the account are
set in the same place: with Larry Turtle on, R-R and DCA each take 10–90% and Larry Turtle the rest; with it off, R-R and DCA split 100%.
Setup texts of the standalone Fibo R-R or USA DCA bots use different rules (stop loss, spacing, splits), so the bot refuses them with the reason and
what to paste instead — it never trades a different strategy than the one you backtested.

## Deploy to Render

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/ExitAnt-dev/exitant-lighter-4)

```
https://render.com/deploy?repo=https://github.com/ExitAnt-dev/exitant-lighter-4
```

1. Click the button (or open the link) and sign in to Render.
2. Render reads `render.yaml` and proposes **one background worker** in the **Frankfurt** region with a **1 GB persistent disk** mounted at `/data`
   (settings, books, positions and the bot's own API key survive restarts and redeploys). Keep the region: Lighter refuses every write
   (orders, key registration) from US addresses — “restricted jurisdiction” — so a US region (Oregon, Ohio, Virginia) cannot trade.
3. Enter the environment variables listed below. They are marked `sync: false`, so Render asks you for them on the deploy screen
   and stores them **only in your own Render account**.
4. Click **Deploy Blueprint** and wait for the first deploy to finish.
5. Open Telegram and send **`/start`** to your bot. The bot registers its trading key and approves the ExitAnt fee by itself at the first start
   (see below) — nothing to sign or paste.

## Before you deploy

- **A Lighter account, on a wallet used only for this bot.** Create a new MetaMask account for the bot, open [app.lighter.xyz](https://app.lighter.xyz),
  connect that wallet and deposit USDC — the first deposit creates the Lighter account. An existing Lighter account works too, but the bot needs the
  wallet's private key, so keep only the funds you trade on that wallet — not your main wallet.
- **The private key of that wallet** (MetaMask → account menu → *Account details* → *Show private key*; 64 hexadecimal characters). This is the only
  credential the bot needs. It uses the key for two signatures only — registering its own trading API key and approving the ExitAnt fee — never for
  withdrawals or transfers out of the account, and it never writes the key to logs or files. The key sits only in your Render environment variable,
  so keep your Render account secure (2FA). **The bot never asks for a key in Telegram** — a message asking for one is not from the bot; if you paste
  a key into the chat by mistake, the bot deletes the message and warns you (treat that key as exposed and move the funds to a new wallet). Do not create an API key in the Lighter app for the bot; the bot makes and registers its own
  (key index 250) at the first start.
- **USDC in the Lighter Perps account** (deposits go to Perps by default; USDC on Spot is not collateral). The trading key cannot be registered
  while the account holds no collateral.
- **Simple Trading Account** (the default account type; the API calls it "classic"). If the account is a Unified Trading Account, the bot switches it
  to Simple at the start (turning off any non-USDC asset used as margin first), also with positions open: if the Perps side alone would hold less
  than 1.5 × the margin those positions need, it first moves the shortfall from your spot USDC to Perps (never the vault's share). If even that
  cannot cover 1.5 × the maintenance margin, it changes nothing and tells you how much USDC to move. Open spot orders block the change.
- **The ExitAnt fee approval** happens automatically at the first start: the bot attaches ExitAnt's integrator fee (0.1% taker/maker) to its orders,
  and Lighter requires a one-time wallet-signed approval of that fee, which the bot signs with the wallet key. It is done once per account and
  never repeated. Without a confirmed approval nothing is traded.
- **Plus account tier.** The fee can only be charged on a Plus (or Premium) account. If your account is Standard, the bot asks for your consent
  in Telegram and switches it to Plus for you; Plus adds Lighter's own 0.005% maker/taker fee to every trade (Standard is 0%).
  You can switch back in the Lighter app after 24 hours.

## First start

Right after the 🚀 welcome message the bot finds your Lighter account from the wallet address, registers its trading key (a few seconds),
approves the ExitAnt fee with the wallet signature and reports “✅ ExitAnt Membership: 🟢 Verified”. If the account is on the Standard tier it
asks once for your consent to switch to Plus. Then send `/start`, choose the language, accept the terms and paste your TanQuant setup (or go
through the wizard), and press ▶️ Start.

If the bot reports “no Lighter account for this wallet”, the wallet has not deposited on Lighter yet — connect this wallet on app.lighter.xyz and
deposit USDC (the first deposit creates the account; see *Before you deploy*).
If it reports that the key cannot be registered because the account holds no collateral, deposit USDC to the Perps account and restart.

## Environment variables

| Variable | What to enter |
|---|---|
| `LIGHTER_WALLET_KEY` | The private key of the MetaMask wallet that created the Lighter account (64 hexadecimal characters; a leading `0x` is optional) |
| `TELEGRAM_BOT_TOKEN` | Bot token issued by [@BotFather](https://t.me/BotFather) |
| `TELEGRAM_CHAT_ID` | Your own Telegram chat ID — the bot ignores every other sender |

Nothing else to configure: the exchange, trading mode and state-file location are built into the image.

## One position per symbol

Lighter keeps **one position per symbol** on an account (one-way). All strategies of this bot trade that one account — exchange
sub-accounts are not used — so the bot makes sure two strategies or two directions never fight over one position:

- R-R and DCA buy **long only**. A symbol runs long *or* short: the “Both” direction is not offered, and the Turtle + Connors merge is long only.
  R-R and DCA can be added only while every Larry Turtle line runs long — the bot says why otherwise.
- A setting that would open the opposite side of a position the bot holds — in the wizard, in a pasted setup text or under 🔧 Change Settings — is
  refused with the reason and what you can do instead (keep the direction, change it after the position closes, or remove the symbol with
  “➖ Remove symbol” — the bot lets go and the position stays on the exchange).
- While trading, an entry is skipped (and you are told once) whenever the same symbol holds the opposite side, in the bot's books or on the exchange.
- Strategies on the same symbol and side share that one exchange position. The bot keeps each strategy's quantity in its own books and closes only
  that quantity; after a restart it reconciles the books with the exchange position. A quantity it did not open is left alone and reported, and
  Connors entries wait until it is gone.
- **Do not trade the same symbol by hand or with another bot on this account** — the exchange would merge it into the bot's position.

## Important

- **Keep the instance count at 1.** Two instances cause a Telegram `getUpdates` conflict.
- Render **background workers have no free plan** — choose Starter or higher.
- **The bot trades live from the first start.** Begin with a small allocation and watch one full cycle on your account before scaling up.
- **A restart continues by itself.** With saved settings the bot resumes trading after every restart or redeploy without asking; to stop it,
  suspend the service in Render.

⚠️ Futures trading carries a very high risk of loss. Backtest results do not guarantee future returns.

---

Blueprint spec: <https://render.com/docs/blueprint-spec> · Prebuilt images: <https://render.com/docs/deploying-an-image>
