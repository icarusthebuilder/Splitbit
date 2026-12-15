# Splitbit

> **Who got paid?**

Hundreds of tokens launch on Solana every day. When one of them makes money, Splitbit shows who actually cashed it out: developers, snipers, smart money or retail. It measures this every day, by role and by launchpad, with an open method, and seals each report on Solana.

1. **Read today's report.** See how the profit of yesterday's sampled launches split between developers, snipers, smart money and retail, how concentrated it was, and what it means.
2. **Compare launchpads.** The Launchpad Fairness Score ranks pump.fun, PumpSwap, Meteora DBC, LaunchLab, Bags and Moonshot over 7 or 30 days.
3. **Open a token.** Every observed wallet of a launch, with its role, first-buy time and PnL.
4. **Check your wallet.** "Where do I stand?" places any wallet against retail in the same launches and makes a share card.

Built for the **Long Tail** hackathon (CoinGecko × Superteam Earn), **Analytics, Data & Media** track.

- **Live app:** https://splitbit-solana.netlify.app/
- **Built during the hackathon:** a new project. The collector has run since 6 December 2026 and the first daily report was published on 8 December 2026.

**Try it in a minute:** open the live app to read the latest report and click any token in it. Then open *Launchpads* for the league, and *Where do I stand?* → *Try an example* for a real wallet. At the bottom of a report, *Report details* links the Solana transaction that seals it.

![Daily report: who cashed out the profit, by role, with insider share, retail in loss and 24h survival](docs/screenshots/report.png)

![Where do I stand?: a wallet's PnL in sampled launches compared with retail, with a share card](docs/screenshots/stand.png)

## Is the insight accurate, and can anyone check it?

This is the track's question. Splitbit answers it in the product, not only in this file.

**Every number can be checked two ways:**

- **Sealed on Solana (every report).** The SHA-256 of each daily report is written to Solana mainnet with the Memo
  program before anyone can quote it. Every report since 8 December 2026 is sealed. This recomputes the hash of any
  report from the public API (Node.js ≥ 22):

  ```bash
  node --input-type=module -e '
  const r = await (await fetch("https://splitbit-solana.netlify.app/api/v1/reports/2026-12-15")).json()
  const { commit, ...body } = r
  const { createHash } = await import("node:crypto")
  console.log(createHash("sha256").update(JSON.stringify(body)).digest("hex") === commit.hash ? "match" : "MISMATCH", commit.hash)
  console.log(`https://solscan.io/tx/${commit.tx}`)'
  ```

  It prints `match` and the transaction. The memo on Solscan reads `splitbit report <date> sha256:<hash>`.
- **Open, versioned method.** Every definition, formula, parameter and limitation is on
  [`/methodology`](https://splitbit-solana.netlify.app/methodology), and each report records the version it used. Version 2 (8 December)
  stopped counting paper gains on nearly empty pools; version 3 (9 December) added a volume test to survival. Both
  changes were made before the first report was sealed, and a sealed report is never regenerated.

**The limits are shown where the numbers are:**

- **Small samples are flagged.** A launchpad with fewer than 5 measured tokens is marked and listed last; a day with
  fewer than 10 is marked as insufficient data.
- **Concentration is stated.** When one or two launches made most of the profit, the report says so and shows the
  typical launch next to the pooled numbers.
- **Paper gains are not profit.** Profit is money actually cashed out, and unrealized gains are capped at the pool's
  liquidity.
- **"Observed retail".** CoinGecko lists the top traders and holders of each token, so the report says how many
  wallets were observed.

![Launchpad rankings: Fairness Score, tokens, insider share and retail in loss per launchpad](docs/screenshots/launchpads.png)

One-off studies have shown how much of pump.fun goes to insiders, and dashboards track launch counts and survival.
Splitbit is a **daily, per-role profit attribution** with a launchpad league, a lookup for your own wallet and a
public proof for every report. Each report has a share card, embeddable charts and a ready-to-post X thread.

## How CoinGecko API is used

All market data comes from the CoinGecko on-chain API (GeckoTerminal data), on the Analyst plan. Every page carries
the attribution "Powered by CoinGecko API · On-chain data provided by GeckoTerminal", and token pages list the
endpoints and fetch times each number came from (`sources`).

| Endpoint | Used for |
|---|---|
| `GET /onchain/pools/megafilter` (`networks=solana`, `sort=pool_created_at_desc`, `reserve_in_usd_min`) | Finding new launches with real liquidity: the daily sample |
| `GET /onchain/networks/solana/new_pools` | Counting every launch per launchpad ("launches seen") |
| `GET /onchain/networks/solana/pools/{pool}/trades` | The first buyers at +2, +10 and +30 min: sniper detection and entry timing |
| `GET /onchain/networks/solana/tokens/{mint}/info` | Creator address and holding, GT score, holder distribution, graduation and migrated pool |
| `GET /onchain/networks/solana/tokens/{mint}/top_traders` (`traders=max`, `include_address_label`) | Realized and unrealized PnL of up to 50 traders, KOL and smart-money labels |
| `GET /onchain/networks/solana/tokens/{mint}/top_holders` (`include_pnl_details`) | Current holders' unrealized PnL, LP accounts to exclude |
| `GET /onchain/networks/solana/pools/{pool}` | Launch time of a pump.fun token's bonding curve; liquidity at 24h |
| `GET /onchain/networks/solana/pools/{pool}/ohlcv/{minute,hour}` (`before_timestamp`) | Launch-hour and first-day candles for the price-based sniper test |
| `GET /onchain/networks/solana/pools/multi/{pools}` | 7-day survival, 30 pools per call |

Calls go through one client (`packages/core/src/coingecko.ts`) that paces requests under `COINGECKO_RPM`, retries
once on 429/5xx, caches responses and shares identical in-flight requests. The live collector uses about 2,000 to
3,000 calls a day. Raw CoinGecko data is never exported: only derived fields are stored, and the API returns only
what each screen shows.

## How Solana is used

- **Solana on-chain data is the subject.** The app follows launches on pump.fun, PumpSwap, Meteora DBC, Bonk/LaunchLab,
  Bags and Moonshot, and the wallets that traded them. A pump.fun token found after graduation is traced back to its
  bonding curve, whose address is derived with `@solana/kit` (PDA of `["bonding-curve", mint]` under the pump.fun
  program). That gives the real launch time used to detect snipers.
- **Memo seals on mainnet.** Each report's SHA-256 is written with the Memo program
  (`MemoSq4gqABAXKb96qnH8TysNcWxMyWCqXgDLGmfcHr`) from a dedicated wallet,
  [`5aBp…4gGc`](https://solscan.io/account/5aBp4D7sFgAasfDX7Y4ET8Sqh4ckX491abJk38wJ4gGc), which signs nothing else.
  A memo costs about 0.0000066 SOL, and a report is never sealed twice: the wallet's earlier memos are checked first.
  A fresh clone defaults to devnet (`SOLANA_CLUSTER=devnet`), so it never spends real SOL.
- **Wallets.** In "Where do I stand?" you can connect Phantom, Solflare, Backpack or any Wallet Standard wallet. Only the
  public address is read: nothing is signed and nothing is paid. You can also paste any address.
- **Links.** Every wallet, token and seal links to Solscan.

## Run it

Requires Node.js ≥ 22.12. No API key is needed to see real data: the local app can read the live API.

```bash
git clone https://github.com/riadinadiroh8585y-alt/Splitbit.git && cd Splitbit
npm install
npm test                    # the whole pipeline on stubbed CoinGecko responses, no key needed
VITE_API_BASE=https://splitbit-solana.netlify.app/api/v1 npm run dev   # http://localhost:5173
```

In PowerShell, set the variable first: `$env:VITE_API_BASE="https://splitbit-solana.netlify.app/api/v1"; npm run dev`.
The live API is public, read-only and accepts requests from `localhost:5173`. Fully offline, `npm run preview:mock`
runs the real pipeline on a mocked CoinGecko API (a 10-token report) and opens the app on it.

With your own CoinGecko key (the endpoints above need the Analyst plan):

```bash
cp .env.example .env                       # then set COINGECKO_API_KEY
npm run dry-run -w @splitbit/app -- 12     # measure 12 real 24h-old launches and print their report (nothing stored)
npm run dev                                # site + API on http://localhost:5173, your own database
```

Set `JOBS_ENABLED=true` in `.env` to collect data yourself. That uses about 2,000 to 3,000 calls a day, and the first
report appears two days later, because each launch is measured at 24h.

Other commands:

```bash
npm run typecheck                          # all packages, the Nuxt app, scripts and tests
npm run probe                              # check your key; save each endpoint's response shape to data/probe (git-ignored)
npm run wallet:new -w @splitbit/app        # create the dedicated Memo wallet; prints only its address
npm run wallet:airdrop -w @splitbit/app    # devnet: fund it with free SOL. mainnet: print its balance
npm run health                             # read-only check: launches per hour, queue, job errors, Memo balance, credits left
npm run build && npm start                 # production build (.output/) served by Nitro
```

**Production:** one Nitro server runs the API, the SQLite database and the collector; a static host serves the site
and forwards `/api/v1` to it:

```bash
npm run build
SPLITBIT_API_ORIGIN=https://api.your.domain node apps/app/scripts/netlify.mjs   # apps/app/dist: static site + proxy rules
cd apps/app && node .output/server/index.mjs                                    # the server: API, collector, SQLite
```

The server needs `APP_ENV=production`, `JOBS_ENABLED=true`, `TRUST_PROXY=true`, `DATABASE_URL`, `COINGECKO_API_KEY`
and `PUBLIC_URL`; to seal reports, also `SOLANA_CLUSTER=mainnet`, `MEMO_SECRET_KEY` and `MEMO_ENABLED=true`.
Migrations run at start.

The live app runs this server as a systemd service behind nginx on a VPS, and Netlify builds and publishes
`apps/app/dist` from `netlify.toml`. Only the server holds the CoinGecko key and the Memo wallet.

After a deploy, check it the same way:

- `/api/v1/health/ready` returns `{"ok":true,...}` and `/api/v1/status` shows every job with `lastOk: true`.
- `npm run health` on the server shows launches arriving and no job errors.

## Architecture

One **Nuxt 4** app: the browser side is a Vue SPA, the API runs as Nitro server routes in the same process, and the
data jobs start from a Nitro plugin with node-cron. The pipeline itself is framework-free TypeScript.

```
packages/core       CoinGecko client (pacing, retry, TTL cache, Sourced<T>), Solana and Memo helpers,
                    attribution, plain-voice checks
packages/shared     API types shared by the API and the web app
apps/app
  app/              Vue pages (Today, Launchpads, Token, Where do I stand?, Archive, Methodology, embeds),
                    Wallet Standard connect, Tailwind 4, charts as plain SVG/HTML
  server/api/v1/    Nitro routes: reports, launchpads, tokens, wallets, status, methodology, share cards
  server/plugins/   boot: database migrations, dependencies, background jobs
  server/lib/jobs/  watcher, early trades, 24h and 7d measurement, daily report, Memo seals
  server/lib/pipeline/  sampling, wallet classification, PnL, survival, aggregates, launchpad scores, insights
  server/lib/og/    1200×630 share cards (satori + resvg)
  scripts/          probe, dry-run, health, recheck, Memo wallet, mock preview
```

The daily schedule:

```
every 2 min   watcher       megafilter (newest pools ≥ $5k liquidity) + new_pools → launches;
                            ≤ 150 a day are sampled, spread by hour and launchpad
+2/+10/+30m   earlyTrades   pool trades → the first buyers of each sampled launch
+24h (+30h)   measure24h    token info, top traders, top holders, candles, pool state → each wallet's role and PnL
+7d           measure7d     pools/multi → 7-day survival
hourly        dailyReport   cohort of two days ago, once fully measured (01:00–08:00 UTC) → report, scores, insights
:10 and :40   commitReports SHA-256 of each new report → Solana Memo
```

The method, its parameters (versioned) and every limitation are on the in-app
[**Methodology**](https://splitbit-solana.netlify.app/methodology) page.

### The method in one paragraph

Each wallet gets one role, first match wins: the **developer** is the creator address CoinGecko reports; a **sniper**
bought within 60 s of launch (or at a price only available then); **smart money** has a CoinGecko label or profit in 3+
recent launches; everyone else is **retail**. LP accounts, pools and dust wallets are left out. **Profit** is positive
realized PnL, money actually cashed out, and a role's share is its profit over all profit. A launch **survived 24h** if
it keeps at least $1,000 of liquidity (and a quarter of its liquidity at discovery) and still trades $1,000 in hours
18–24. The **Fairness Score** is 100 × [0.5 × (1 − insider share) + 0.3 × (1 − retail underwater) + 0.2 × survival].

## Limits, stated plainly

- CoinGecko returns the top traders and holders of each token, so large wallets are over-represented. The report says
  "observed retail" and shows how many wallets were observed.
- The sample is up to 150 liquid launches a day, stratified by hour and launchpad, so smaller launchpads are
  over-represented. Overall numbers describe the sample; the launchpad league compares like with like.
- Profit is very concentrated: one or two launches can make most of a day's profit. The report shows their share and
  the typical launch next to the pooled numbers.
- The developer is counted only when CoinGecko reports the creator and that wallet is among the observed traders or
  holders.
- Splitbit describes what happened. It is not financial advice.

## License

MIT. Data © CoinGecko / GeckoTerminal, used under the CoinGecko API terms; Splitbit is not affiliated with or endorsed
by CoinGecko.
