# USDT Mixer Networks: ERC-20, TRC-20, BEP-20 and Cross-Chain Routes

Ethereum USDT is ERC-20. Tron USDT is TRC-20. BNB Smart Chain USDT is BEP-20. Those are only three of the chains that move Tether. [USDT Mixer](https://usdtmixer.app/) accepts deposits and sends payouts on 12 networks, 11 of them open in Express, and a route works only when the deposit network, the payout network and your wallet all agree.

A network mismatch is not a privacy setting. It is one of the most expensive mistakes in USDT mixing, because a wrong token, network, address or amount can make funds unrecoverable. This guide maps the networks and route rules the service supports, explains what each chain actually requires, and shows how the mode you pick depends on whether your deposit and payout use the same network.

![Order form on USDT Mixer showing the mode, deposit network, payout network, payout address and amount fields](assets/order-form.png)

## What ERC-20 USDT actually requires

ERC-20 is the token standard Tether uses on Ethereum. When your exchange withdrawal screen says ERC-20, it means the USDT contract on Ethereum. That route has three requirements that trip people up:

- **Gas in ETH.** Sending ERC-20 USDT from your own wallet needs ETH in the same wallet to [pay the transaction fee](https://ethereum.org/en/developers/docs/gas/). Receiving USDT does not.
- **The right contract.** On Ethereum the token is [Tether USD (USDT)](https://etherscan.io/token/0xdAC17F958D2ee523a2206206994597C13D831ec7). A lookalike token with a similar ticker is a different asset, and funds sent to it may be unrecoverable.
- **An Ethereum address.** It starts with `0x` and is 42 characters long. The same `0x` format is used on other EVM chains, which is exactly why "same-looking address" does not mean "same network".

If the exchange sends ERC-20 USDT to an address on another network, or you paste a Tron address into an Ethereum withdrawal, the funds can land where you cannot spend them. Check the network label on both sides before you confirm.

## The 12 supported networks

The service publishes its full list on the [supported networks](https://usdtmixer.app/networks) page. Here it is in one table, with the rule that matters most: Express works on 11 chains, Asset Hub works only in the standard modes.

| Network | Common name | Express | Standard modes |
|---|---|---|---|
| Tron | TRC-20 | Yes | Yes |
| Ethereum | ERC-20 | Yes | Yes |
| BNB Smart Chain | BEP-20 | Yes | Yes |
| Polygon | No alias | Yes | Yes |
| Arbitrum | No alias | Yes | Yes |
| Avalanche C-Chain | No alias | Yes | Yes |
| Optimism | No alias | Yes | Yes |
| Celo | No alias | Yes | Yes |
| Solana | No alias | Yes | Yes |
| TON | No alias | Yes | Yes |
| Aptos | No alias | Yes | Yes |
| Asset Hub | No alias | No | Yes |

That is 12 networks in standard modes (Low, Medium and Extra) and 11 in Express. Asset Hub is the single exception: it is available in Low, Medium and Extra only.

## Cross-chain vs same-network routes

A cross-chain route means the deposit network and the payout network are different. You send USDT on Tron and receive USDT on Ethereum, or deposit on BNB Smart Chain and get paid on Arbitrum. A same-network route keeps both ends on one chain.

The two routes have different rules:

- **Express works only cross-chain.** Every Express order crosses networks. There is no same-network Express route.
- **Standard modes work both ways.** Low, Medium and Extra handle same-network orders and cross-chain orders alike.

Cross-chain is not just a convenience. A deposit on one chain and a payout on another removes any direct address-to-address path between the two ends; the deposit and the payout do not even sit on the same ledger. Payouts come from the service's own clean reserves, not from other users' deposits. Every cross-chain route is served from reserves that never touch the deposit wallets.

The Partner API follows the same rule. Partner API v1 is cross-chain only: if `depositChain` and `payoutChain` match, `POST /api/partner/v1/orders` returns HTTP 400. Same-network orders are made through the browser form and the standard modes.

## BEP-20 and the other EVM rails

BEP-20 is Tether on BNB Smart Chain. It behaves like ERC-20 in most ways: an `0x` address, a token contract, and gas paid in the chain's native coin. The difference is the native coin you need for gas:

- **Ethereum (ERC-20):** gas in ETH.
- **BNB Smart Chain (BEP-20):** gas in BNB.
- **Polygon, Arbitrum, Avalanche C-Chain, Optimism, Celo:** EVM-compatible chains, each paying gas in its own native coin.

Tron (TRC-20) is its own family: addresses start with `T`, and a transfer needs TRX or energy. Solana, TON, Aptos and Asset Hub use different address formats again, so a Tron address will never be valid on them.

The practical consequence: "an EVM address" is not a network. A `0x` address generated for Ethereum looks identical to one generated for Polygon or BNB Smart Chain, and only the chain you selected decides where the funds really are.

## What the route costs

Network costs depend on where the payout lands, and cross-chain adds one more line:

- **Network fee:** $3 when the payout network is Tron, $5 on every other payout network.
- **Cross-chain fee:** 0.35% of the amount when the deposit and payout networks differ.

A same-network Tron payout carries the $3 fee and no cross-chain fee, while a cross-chain order adds 0.35% on top of the $3 or $5 network fee. The privacy fee belongs to the mode, not the network. The live numbers, limits and receive estimates are always shown in the form before you create an order. The [fees, limits and timing](https://usdtmixer.app/fees-limits-timing) page keeps the published table, and the order records the terms that apply to you.

There is no account, no KYC and no source-of-funds question on any route. The form asks for a mode, two networks, a payout address and an amount.

## Checks before you send

Before you create an order, run this short list:

1. **Match the network on both sides.** The exchange or wallet you withdraw from must name the same network as your deposit chain.
2. **Use the right address format.** `T` for Tron, `0x` for EVM chains, and the chain's own format for Solana, TON, Aptos and Asset Hub.
3. **Pick the mode that fits the route.** Use Express for a cross-chain order when speed comes first. Same-network orders use Low, Medium or Extra: Medium plans 1–4 payouts depending on the amount, Extra plans 3–6, and Low pays once after a delay.
4. **Check the payout address belongs to you** and that you control its keys. An exchange deposit address is controlled by the exchange.
5. **Send the exact amount shown on the order page**, and send it only on the deposit network listed there.
6. **Keep your order ID.** It is the key to your order. There is no account that stores it for you.

If the order page and your exchange screen disagree about the network, stop and fix the mismatch first. Recovering USDT sent on the wrong network is often impossible or expensive.

## FAQ

**Which networks does USDT Mixer support?**

12 networks: Tron (TRC-20), Ethereum (ERC-20), BNB Smart Chain (BEP-20), Polygon, Arbitrum, Avalanche C-Chain, Optimism, Celo, Solana, TON, Aptos and Asset Hub.

**Can I use Express on the same network?**

No. Express is cross-chain only. Same-network orders use Low, Medium or Extra.

**Is Asset Hub available in Express?**

No. Asset Hub is available in Low, Medium and Extra only, which leaves 11 networks in Express.

**Why did my Partner API order return HTTP 400?**

Partner API v1 is cross-chain only. If `depositChain` and `payoutChain` are the same, it returns HTTP 400. Use the standard modes in the browser form for a same-network order.

**How much is the network fee?**

$3 when the payout network is Tron and $5 on every other payout network. A 0.35% cross-chain fee applies when deposit and payout networks differ.

**What happens if I send USDT on the wrong network?**

The wrong token, network, address or amount can make funds unrecoverable. Check the network on both ends before you send.

---

*USDT Mixer is a live service; the network list and fees in this guide match its public pages. Trust the current order form and the created order when they differ from any article, including this one.*

*Maintained by the usdtmixer.app team · Last reviewed: 2026-12-20*
