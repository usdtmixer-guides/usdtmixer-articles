# USDT Mixer Fees, Modes and Payout Timing Explained

In its standard modes, USDT Mixer charges up to three separate lines: a privacy fee, a network fee and, when the route crosses chains, a cross-chain fee. Each mode also has its own amount range, payout count and payout window. This guide puts the published numbers in one place, explains how Express pricing differs, and shows a full calculation so you can check the quote before you send anything.

The service is [USDT Mixer](https://usdtmixer.app/), a browser-based mixer with no account, no KYC and no source-of-funds field. The current [fees, limits and timing](https://usdtmixer.app/fees-limits-timing) page is the live reference; if a number here disagrees with the form, trust the form.

## The three fee layers

Standard-mode orders can carry up to three fee lines:

- **Privacy fee:** a percentage of the amount that belongs to the mode: 0.1% in Low, 0.35% in Medium, 0.85% in Extra.
- **Network fee:** a flat $3 when the payout network is Tron and $5 on every other payout network.
- **Cross-chain fee:** 0.35% of the amount when the deposit network and the payout network differ.

Total fees are the privacy fee plus the network fee plus the cross-chain fee when it applies. What you receive is the amount minus that total. Same-network orders skip the cross-chain fee; cross-chain orders pay all three.

For context on the chains themselves: a Tron transfer draws on [bandwidth and energy](https://developers.tron.network/docs/resource-model), while an Ethereum transfer pays [gas in ETH](https://ethereum.org/en/developers/docs/gas/).

## Published fees and limits

| Mode | Privacy fee | Amount range | Planned payouts | Typical window |
|---|---|---|---|---|
| Express | Dynamic Express Mixing Fee from the current quote | 20 – 5,000 USDT | Single speed-focused payout | About 3 minutes on average for completed orders |
| Low | 0.1% | 150 – 10,000 USDT | One delayed payout | About 10–30 minutes |
| Medium | 0.35% | 250 – 50,000 USDT | 1–4 planned, depending on the amount | About 1–3 hours |
| Extra | 0.85% | 500 USDT and above | 3–6 planned payouts | About 6–24 hours |

![Diagram of the four USDT Mixer modes (Express, Low, Medium and Extra) with their privacy fees, amount ranges, payout counts and typical payout windows](assets/mixer-modes-timing.svg)

Two boundaries come with this table. The live form can narrow a range depending on the selected route, and every estimate in the form is indicative. The created order records the financial terms that apply to your order.

Standard-mode fees never change between the estimate and the payout once the order is created.

## How Express pricing works

Express is the odd mode out, in three ways:

1. **It is quoted dynamically.** Instead of the standard fee lines, the form shows an Express Mixing Fee, the minimum and maximum for the route, total fees and what you will receive. The quote comes from the current rate at the time you ask for it.
2. **It is cross-chain only.** Express requires a deposit network and a payout network that differ. A same-network order uses Low, Medium or Extra.
3. **It pays once.** Express makes a single speed-focused payout. Completed Express orders are paid in an average of about 3 minutes, according to the service's statistics.

Because the fee is dynamic, Express is harder to pin to a single percentage: it is the speed option, quoted live rather than published as a fixed rate, and its single payout buys speed rather than depth of separation. For a split payout you want a standard mode.

## The four modes and payout structure

The mode is the main privacy lever. It decides how long the order waits and how many payouts it makes:

- **Low:** one delayed payout after about 10–30 minutes. Simple flow, the lowest minimum among the standard modes at 150 USDT.
- **Medium:** 1–4 planned payouts, depending on the amount, spread across about 1–3 hours. Balanced privacy, cost and waiting time for everyday use.
- **Extra:** 3–6 planned payouts over about 6–24 hours. Several delayed payouts and the longest standard waiting window.
- **Express:** a single speed-focused cross-chain payout, quoted dynamically.

In Medium and Extra the payout is split: each payout arrives as a separate transfer to your address, made after the mode's delay.

For the six steps from order creation to payout, see [how USDT mixing works](https://usdtmixer.app/how-it-works). Every order also carries a signed Letter of Guarantee bound to its deposit address, route, amount and mode; you can [verify the guarantee](https://usdtmixer.app/verify) before you deposit.

## Why the payout window is a privacy feature

Standard-mode timing is written as a window (about 10–30 minutes, about 1–3 hours, about 6–24 hours), and that is deliberate. In standard modes the exact payout moment is deliberately not fixed in advance: it cannot be predicted from the outside, which makes the payout harder to trace.

Read the window as a layer of separation, not as a delay to apologize for. An observer who sees your deposit cannot know when the payout will land, and in Medium and Extra the payout is also split into several transfers. A longer window with more payouts costs a higher privacy fee (0.85% in Extra against 0.1% in Low) because more separation is what you are buying.

## A worked example

Take 1,000 USDT and compare two routes.

**Same network, Low: deposit TRC-20, payout TRC-20.**

| Line | Calculation | Amount |
|---|---|---|
| Privacy fee | 0.1% of 1,000 | 1.00 USDT |
| Network fee | payout is on Tron | $3.00 |
| Cross-chain fee | networks match | None |
| Total | 1.00 + 3.00 | about $4.00 |
| You receive | 1,000 − 4.00 | about 996 USDT |

**Cross-chain, Medium: deposit TRC-20, payout ERC-20.**

| Line | Calculation | Amount |
|---|---|---|
| Privacy fee | 0.35% of 1,000 | 3.50 USDT |
| Network fee | payout is not on Tron | $5.00 |
| Cross-chain fee | networks differ | 3.50 USDT |
| Total | 3.50 + 5.00 + 3.50 | about $12.00 |
| You receive | 1,000 − 12.00 | about 988 USDT |

Both figures treat the USDT amount at $1 for the flat network fee. The form shows the exact numbers for your route and amount, and the created order records the terms that apply.

## FAQ

**What is the privacy fee on USDT Mixer?**

0.1% in Low, 0.35% in Medium and 0.85% in Extra. Express uses a dynamic Express Mixing Fee from the current quote instead.

**Is there a fixed network fee?**

Yes. $3 when the payout network is Tron and $5 on every other payout network.

**When does the cross-chain fee apply?**

When the deposit and payout networks differ. It is 0.35% of the amount. Same-network orders do not pay it.

**What are the limits?**

Express 20–5,000 USDT, Low 150–10,000 USDT, Medium 250–50,000 USDT, Extra 500 USDT and above. The live form can narrow a range depending on the route.

**How long does a payout take?**

Express averages about 3 minutes for completed orders. Low is about 10–30 minutes, Medium about 1–3 hours, Extra about 6–24 hours. In the standard modes the exact payout moment is not fixed in advance.

**Is the figure in the form final?**

No. Estimates in the form are indicative; the created order records the financial terms that apply to your order.

---

*USDT Mixer is a live service; the numbers in this guide match its public pages. Trust the current order form and the created order when they differ from any article, including this one.*

*Maintained by the usdtmixer.app team · Last reviewed: 2026-12-20*
