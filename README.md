# USDT Mixer Guide: How It Works, Networks, Fees and How to Verify a Mixer

USDT transfers are public on every chain. Anyone can follow the address, the amount and the time, and keep following them after the money moves. [USDT Mixer](https://usdtmixer.app/) is a browser-based mixing service that breaks the direct on-chain link between the wallet you send from and the wallet you get paid to. No account, no KYC, no email.

That sentence is a claim, so treat it like one. This guide explains what the service does, which networks it supports, what it costs, and how to check its word before you send funds. Where a promise has a limit, the limit is written next to it.

![Diagram of a USDT mix: a deposit wallet, the mixer deposit address, a delay with split payouts, and a clean payout wallet](assets/usdt-mixer-flow.svg)

## What a USDT mixer actually does (and doesn't)

A mixer answers one narrow question: who received the USDT you sent? On a public ledger, the deposit wallet and the payout wallet are one hop apart. Anyone who knows your deposit address can read the payout. A mixer puts time and separate payouts between the two ends so that the direct hop disappears.

It does not make you anonymous by itself. The blockchain record stays public, the history of your deposit wallet stays public, and exchanges keep their own records. Mixing breaks a direct link; it does not erase a trail. A useful mental model is "the payout cannot be tied straight back to the deposit", not "nobody can find me". For the fuller risk picture, the [risks and safety guide](usdt-mixer-risks-and-safety.md) in this repository goes further.

The order form is short: a mode, two networks, a payout address and an amount. There is no account, no email, no name, no phone, and no field asking where your funds came from.

## The route: deposit, delay, payout

Here is [how USDT mixing works](https://usdtmixer.app/how-it-works) in six steps:

1. **Create the order.** The form shows the mode, networks, limits, fees and receive estimate before anything is sent.
2. **Save the order ID.** It is the only key to the order. No account holds it for you.
3. **Send the exact USDT amount** on the deposit chain shown on the order page.
4. **Wait for confirmations.** Processing starts after the network confirms the deposit.
5. **Processing and delay.** The service holds the order for the window that belongs to the chosen mode.
6. **Payout and status.** The payout goes to your address, and the order page shows recorded progress.

The order page is the source of truth once an order exists. Before that, the live form is. A dated order timeline specification is published at `/.well-known/order-timeline-spec.json` for anyone who wants the exact states.

No human reads your order between deposit and payout: the protocol processes it and signs the guarantee automatically.

Express is the fast lane: a single payout, about 3 minutes on average for completed orders, and only when the deposit and payout networks differ. Low, Medium and Extra work on any route; Medium and Extra split the payout across several transfers, while Low makes one delayed payout.

## Networks: 12 supported chains, 11 in Express

USDT lives on many chains; Tether publishes the [supported protocols](https://tether.to/en/supported-protocols/). A chain is not cosmetic: the network determines the fee, the wallet format and the address you must use. Send USDT on the wrong network and the funds can be unrecoverable.

The supported networks are Tron (TRC-20), Ethereum (ERC-20), BNB Smart Chain (BEP-20), Polygon, Arbitrum, Avalanche C-Chain, Optimism, Celo, Solana, TON, Aptos and Asset Hub. Eleven of the 12 work in Express; Asset Hub is the exception and appears only in Low, Medium and Extra. Express always crosses networks: a deposit on Tron and a payout on Ethereum, for example. A same-network order on a single chain has to use Low, Medium or Extra.

Cross-chain routes add a second layer of separation on top of timing. They also cost a little more: see the next section. For the network-by-network detail, including gas needs on each chain, read the [networks guide](usdt-mixer-erc20-networks-guide.md) in this repository.

## Modes, timing and payout structure

The mode controls two things: how long the order waits and how many payouts it makes. That is the real privacy lever, not the label on the form.

| Mode | Privacy fee | Amount range | Planned payouts | Typical window |
|---|---|---|---|---|
| Express | Dynamic quote | 20 – 5,000 USDT | Single speed-focused payout | About 3 minutes on average for completed orders |
| Low | 0.1% | 150 – 10,000 USDT | One delayed payout | About 10–30 minutes |
| Medium | 0.35% | 250 – 50,000 USDT | 1–4 depending on the amount | About 1–3 hours |
| Extra | 0.85% | 500 USDT and above | 3–6 planned payouts | About 6–24 hours |

Express is the speed option. Completed Express orders are paid in an average of about 3 minutes, according to the service's statistics. It is cross-chain only and single-payout, so it buys speed, not depth.

Standard-mode timing is a window on purpose: with no fixed payout moment, an outside watcher cannot tell when the payout will land, and Medium and Extra spread it across several transfers. Limits can narrow in the live form depending on the selected route.

## Fees: the three parts of the bill

Standard-mode orders can carry up to three fee lines:

- **Privacy fee:** 0.1% in Low, 0.35% in Medium, 0.85% in Extra.
- **Network fee:** $3 when the payout network is Tron, $5 on every other payout network.
- **Cross-chain fee:** 0.35% of the amount when the deposit and payout networks differ.

Add the lines that apply and you have the total fee; subtract that from the amount and you have what you receive. Express replaces the standard lines with a dynamic Express mixing fee quoted in the form.

Two boundaries matter. An estimate in the form is indicative; the created order records the terms that apply to your order. And the current [fees, limits and timing page](https://usdtmixer.app/fees-limits-timing) is the live reference: if a number in this guide disagrees with the form, trust the form.

## How to verify a mixer before sending

Words are cheap, so the service publishes things you can check.

Every order carries an [Ed25519](https://www.rfc-editor.org/rfc/rfc8032)-signed Letter of Guarantee bound to its deposit address, route, amount and mode. You can check it on the verification page, or load the public sample at `/.well-known/guarantee-sample.json` and verify it against the published key K249-d473 at `/.well-known/guarantee-key.json` without creating an order. The check runs locally in your browser.

To [verify a guarantee](https://usdtmixer.app/verify) properly, know what the signature proves and what it does not. It proves the service issued that deposit address, route, amount and mode for that order, and that any change to a signed field breaks the signature. It does not prove reserves, solvency, an audit or a refund beyond the published terms.

The same "check, don't trust" approach applies to infrastructure. The domain uses DNSSEC, DMARC rejects with `p=reject`, mail is protected by MTA-STS in enforce mode, and the site sends HSTS, a nonce-based CSP and related headers. The [verification guide](how-to-verify-a-usdt-mixer.md) in this repository walks through the full checked list. None of it is a certification or an audit. It is simply something you can query yourself.

For automation, a Partner API is documented: keys are issued after you sign a challenge with an EVM or Tron wallet, the API runs the full order cycle with one key, and it is cross-chain only.

## Risks and wallet hygiene after payout

A mixer changes the link, not the world around it. Keep these limits in view:

- **Public history stays public.** A fresh payout address does not make a transaction invisible.
- **Mistakes are expensive.** The wrong token, network, address or amount can make funds unrecoverable.
- **Counterparties have rules.** Wallets and exchanges apply their own policies, so use a payout wallet you control rather than an exchange deposit address.
- **No one needs your secrets.** No legitimate order requires a seed phrase, private key, exchange credentials or remote access to your wallet.
- **Laws differ.** Local rules on mixing vary by jurisdiction; nothing here is legal advice.

After payout: do not consolidate immediately, do not send the funds straight to a KYC exchange, and let the selected mode finish before you judge the timing. If a refresh is late, check the status page with your order ID instead of sending a second deposit.

## FAQ

**Does USDT Mixer require KYC?**

No. There is no account, no email, no name, no phone, no KYC form and no source-of-funds check.

**Which networks are supported?**

12 networks in standard modes and 11 on Express. Asset Hub is available in Low, Medium and Extra only.

**How long does a mix take?**

Express averages about 3 minutes for completed orders. Low is about 10–30 minutes, Medium about 1–3 hours, Extra about 6–24 hours. In standard modes the exact payout moment is not fixed in advance.

**What does it cost?**

Privacy fee 0.1% / 0.35% / 0.85%, network fee $3 on Tron and $5 on other payout networks, cross-chain fee 0.35%. Express is quoted dynamically in the form.

**What does the Letter of Guarantee prove?**

That the service issued this deposit address, route, amount and mode for this order. It does not prove reserves, solvency or an audit.

**Is USDT mixing fully anonymous?**

No. It breaks the direct link between deposit and payout. The public ledger, the deposit wallet's history and exchange records remain.

## Where to start

Pick the mode that matches how much separation you want: Low for small amounts and a simple flow, Medium or Extra for split payouts, Express when speed matters and the networks differ. Then send the exact amount, keep the order ID, and check the guarantee before you deposit.

The rest of the guides in this repository go deeper on [fees, modes and timing](usdt-mixer-fees-modes-timing.md), [TRC-20 tumbler terms](usdt-tumbler-vs-mixer-trc20.md), and [laundering USDT through a mixer](how-to-launder-usdt.md).

---

*USDT Mixer is a live service; numbers in this guide match its public pages. Trust the current order form and the created order when they differ from any article, including this one.*

*Maintained by the usdtmixer.app team · Last reviewed: 2026-12-20*
