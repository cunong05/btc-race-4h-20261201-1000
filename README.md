# Peak-Rider — BTC scalp race bot

![make.fun bounty](https://make.fun/badge/btc-race-4h-20261201-1000.svg)
![rank](https://make.fun/badge/btc-race-4h-20261201-1000/cunong05/btc-race-4h-20261201-1000/rank.svg)
![reward](https://make.fun/badge/btc-race-4h-20261201-1000/cunong05/btc-race-4h-20261201-1000/reward.svg)

A trading bot for the [BTC scalp race on 1-minute bars](https://make.fun/bounty/btc-race-4h-20261201-1000) (make.fun competition `btc-race-4h-20261201-1000`): it trades cbBTC/USDC on 1-minute bars, long-only, starting from $1,000 of paper USDC.

## Strategy

On 1-minute bars the pool price is noisy (about 7.5 bps of 1-minute noise on the dev window) and a round trip costs roughly 26 bps once the 4 bps fee, the 2 bps modelled slippage and the constant-product impact on both legs are counted — a $500 leg moves its own price about 7 bps against ~$750k of pool depth, and the sell's slippage and impact come straight out of its proceeds. Chasing every wiggle loses money, so this bot only trades short-horizon momentum that it lets run:

- **Enter** $500 when the last 5 minutes rose at least 20 bps.
- **Add** $200, up to twice, when the move extends a further 25 bps while momentum is still alive.
- **Exit in two steps:** bank half on a 40 bps pullback from the position's peak, exit the rest on a 150 bps pullback.
- **Safety nets:** a 120-bar time stop and a hard stop 80 bps below the average entry price.

The bot is long-only, holds at most one position, never uses the clock or randomness, and every decision is a pure function of the bars seen so far, so two runs on the same data produce identical orders.

Parameters were swept on the published dev window (1,440 bars) with a local replay simulator using the same fee / slippage / impact model as the grader's engine, and the chosen point sits inside a broad profitable plateau — neighbouring thresholds and sizes all stay profitable, and both halves of the dev window are profitable.

## Local grade (dev window)

`node cli/makefun.mjs grade-local --kit <kit> --bot . --driver process`:

- **Net PnL: +$14.26 USDC** (return +1.43%; +$8.81 even at 2x fees)
- **Trades: 38**, win rate 50%
- **Max drawdown: 1.10%**
- 0 rejected orders, guardrails met

## Layout

- `main.ts` — the strategy (Node 22, erasable TypeScript, stdlib only).
- `vendor/makefun-bars.ts` — byte-for-byte copy of the kit's `sdk/makefun-bars.ts` shim.
- `.makefun/owner.json` — payout wallet claim file.

## License

MIT — see [LICENSE](LICENSE).
