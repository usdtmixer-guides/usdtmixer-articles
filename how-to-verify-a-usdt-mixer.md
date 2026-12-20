# How to Verify a USDT Mixer: Guarantees, DNS and Proof You Can Check

A mixer page can ask you to trust a paragraph. Some go further and publish something you can test before you send a single USDT. [USDT Mixer](https://usdtmixer.app/) is in that group: every order carries an Ed25519-signed Letter of Guarantee, the signing key is published on the domain, and a sample guarantee lets you run the verification without creating an order. This guide shows what each check proves, how to run it yourself, and where the proof stops.

Verification is not a feeling about a website. It is a list of artifacts that anyone can query from the outside: a signed payload, a published key, DNS records, mail policy, security headers and a live API.

## Separate a claim from a check

A mixer page can say anything. "No logs", "fully anonymous", "deep reserves": those are claims about things that are hard or impossible to see from outside. A check is different: it has an artifact on the public internet that either matches the sentence or does not.

| Sentence on a site | What you can actually check |
|---|---|
| "We exist and issue orders" | The domain, the order form, the published key, the signed sample |
| "This order is real" | A signature over the order fields that verifies against the published key |
| "Our mail and DNS are locked down" | DNSSEC, DMARC, MTA-STS, SPF, CAA, TLS-RPT |
| "Our site is served securely" | HSTS, CSP, frame and sniffing headers |
| "We have an API" | Public endpoints and Partner API v1 responses |
| "We keep no logs" | A policy statement. Treat it as a claim, not a check |

That last row matters. Some things about a mixer cannot be verified from outside by anyone, and a good verification guide says so instead of pretending otherwise.

## What a signed Letter of Guarantee proves

Each order carries a Letter of Guarantee signed with [Ed25519](https://www.rfc-editor.org/rfc/rfc8032). The signed payload is the order's core facts joined in a fixed order:

`orderId|depositAddress|depositNetwork|payoutNetwork|amount|mode|issuedAt|termsHash`

The signature is made with a key whose identifier is K249-d473. The corresponding public key is published at `/.well-known/guarantee-key.json` on the usdtmixer.app domain. The signing key is kept offline and never touches the public web server.

What the signature proves:

- **Issuer.** The service that controls the published key issued this guarantee.
- **The order facts.** This deposit address, this route, this amount and this mode were fixed together for this order.
- **Tamper evidence.** Change any signed field or any byte of the signature and verification fails.
- **Scope.** The guarantee is valid only for the deposit address written in it.

What the signature does not prove:

- **Reserves or solvency.** It says nothing about how large the service's wallet is.
- **An independent audit or approval.** No third party certifies it.
- **A refund beyond the published terms.** It fixes the terms; it does not add new ones.

The image below shows the sample guarantee on the verification page.

![The verification page showing the sample Letter of Guarantee with its payload, signature and a valid verification result against key K249-d473](assets/verify-sample-guarantee.png)

## Check the signature yourself

You do not need to create an order to test the check. Two public files are enough:

- The published key: `/.well-known/guarantee-key.json`
- A sample guarantee signed with the same key: `/.well-known/guarantee-sample.json`

Open [the verification page](https://usdtmixer.app/verify) and load the sample guarantee. The page verifies it against the published key locally in your browser using WebCrypto, so the signature check runs on your machine, not on the server. A valid sample shows that the signature matches key K249-d473.

If you prefer code, the same page shows a short Node.js snippet: read the PEM public key from `keys[0].publicKeyPem`, call `verify()` with the Ed25519 algorithm over the guarantee's `payload` string and the base64 `signature`, then check that `payload` equals the order fields joined with `|` in the listed order. You can also click "Load sample guarantee" and then alter one character of the payload yourself; the check should fail.

That is the whole test: an artifact, a published key and a reproducible verification. In the pages we read, none of the competing services offered a publicly verifiable signed guarantee with a published key.

## DNS, mail and browser headers you can query

A signature covers an order. It does not cover the infrastructure around it. The [privacy by design](https://usdtmixer.app/privacy-by-design#security) page lists the security setup in numbers; here are the items and what each one means.

| Check | Published value | What it tells you |
|---|---|---|
| DNSSEC | DS `2371 13 2` | DNS answers are signed; resolvers can validate them under [RFC 4035](https://www.rfc-editor.org/rfc/rfc4035) |
| CAA | letsencrypt.org, pki.goog, ssl.com, digicert.com, comodoca.com | Only listed CAs may issue certificates for the domain |
| SPF | `v=spf1 include:spf.migadu.com -all` | Only the listed mail host may send mail; everything else fails |
| DKIM | key1 and key2 CNAME records | Outgoing mail is signed |
| DMARC | `p=reject; sp=reject; pct=100` | Mail that fails SPF and DKIM is rejected |
| MTA-STS | `mode: enforce; max_age: 604800` | Incoming mail servers must use TLS |
| TLS-RPT | `_smtp._tls` TXT record | Reports on TLS delivery failures |
| MX | aspmx1 and aspmx2.migadu.com | Mail is handled by the listed provider |
| security.txt | `/.well-known/security.txt` | Contact abuse@usdtmixer.app; expires 2027-12-18 |
| HSTS | `max-age=31536000; includeSubDomains` | Browsers stay on HTTPS; the .app TLD is preloaded |
| CSP | nonce-based, strict-dynamic | Script injection is limited; the only third-party origin allowed is challenges.cloudflare.com |
| Other headers | COOP and CORP same-origin, X-Frame-Options DENY, nosniff, no-referrer, Permissions-Policy | Isolation and minimal browser capabilities |

You can spot-check these yourself: query the DS record at the parent zone, and on a validating resolver confirm the authenticated-data (AD) flag on an answer for the domain; a lookup for the CAA record should return the five issuers above; the `mta-sts.usdtmixer.app/.well-known/mta-sts.txt` policy should answer with `mode: enforce`; and `curl -sI https://usdtmixer.app/` should show the HSTS and frame headers.

None of this is a certification or an audit. It is simply configuration that is either set up correctly or not, and it can be read from anywhere.

## Check the API before you send

The service publishes a [Partner API documentation](https://usdtmixer.app/api-info) page, and a set of public endpoints that need no key:

| Endpoint | What it returns |
|---|---|
| `GET /api/settings` | Live settings, including the `.onion` address of the Tor mirror |
| `GET /api/currencies` | Express-enabled currencies and networks (11; Asset Hub is added in the standard modes) |
| `GET /api/stats/public` | Aggregate public statistics |
| `POST /api/orders/express-rate` | An Express quote for a route and amount |

Partner API v1 adds keys and the full order cycle:

- **Key issuance.** Call `POST /api/partner/keys/challenge` with a chain (EVM or Tron) and purpose, sign the challenge with your wallet, and the key is issued automatically. There is no email and no account.
- **Limits.** A wallet can hold up to 2 active keys. Each key needs a fresh single-use signature tied to a 10-minute challenge. Revoking is done by signing again; a revoked key returns 401 on the next request.
- **Storage.** Only a SHA-256 hash and an 18-character prefix of the key are stored.
- **Endpoints.** Config (GET, 120/min), Express quotes (POST, 60/min), order creation (POST, 60/min, idempotent by `partnerOrderId`), order status (GET, 120/min) and payout report (POST, 30/min).
- **Route rule.** Partner API v1 is cross-chain only. If `depositChain` and `payoutChain` are the same, order creation returns HTTP 400.

A 400 on a same-network request is a useful sanity check: the API enforces its published rule instead of quietly accepting whatever you send.

Reserve transparency is published without addresses. The reserve status endpoint reports the rotation period, the rotation dates and a SHA-256 fingerprint of the period, while `addressesPublished` is `false`: no reserve addresses, balances or transaction links are public.

## What none of this proves

A clean verification result is a floor, not a ceiling. It does not prove:

- **Solvency or the size of reserves:** the reserve status is a record, not a balance proof.
- **That no data is kept:** "no logs" is a claim; the cryptographic artifacts do not verify databases.
- **That a payout is anonymous:** the public ledger and wallet history remain.
- **That a service is audited, certified or regulated:** none of these is claimed.
- **That payouts will never go wrong:** the guarantee fixes order terms, not an outcome.

What it does prove is narrower and more useful: the service signed these order terms with a published key, the domain's DNS, mail and browser posture match what the page says, and the API behaves as documented.

## A five-minute checklist

1. **Load the sample guarantee** on the verification page and confirm it is valid against key K249-d473.
2. **Change one character** in the payload and confirm the check fails.
3. **Query DNSSEC** and confirm the DS record `2371 13 2` is returned at the parent zone, with the AD flag set on a validating resolver's answer for the domain.
4. **Query CAA and DMARC** and confirm the five allowed CAs and `p=reject; sp=reject; pct=100`.
5. **Read the response headers** and check HSTS with a one-year max-age, CSP nonce, X-Frame-Options DENY.
6. **Call `GET /api/settings`**: the API answers without a key and returns the `.onion` address of the Tor mirror; open that address to confirm the mirror resolves.
7. **After ordering, verify your own Letter of Guarantee** on the verification page before you send the deposit.

## FAQ

**What is a Letter of Guarantee?**

A signed record of an order's deposit address, route, amount, mode and terms hash, issued with key K249-d473. Anyone can verify it against the published key.

**What does the signature prove?**

That the service issued those order terms, bound to that deposit address, and that any change to a signed field breaks the signature. Not reserves or solvency.

**Can I verify it without creating an order?**

Yes. Load the public sample at `/.well-known/guarantee-sample.json` and verify it against `/.well-known/guarantee-key.json` on the verification page.

**Where is the verification done?**

In your browser, locally with WebCrypto. A Node.js snippet is shown for the same check.

**Is the Partner API cross-chain only?**

Yes. Partner API v1 requires different deposit and payout networks; same-network requests return HTTP 400.

**Does DNSSEC make the mixer safe?**

No. It proves the domain's DNS answers are signed and consistent with the published records. It says nothing about reserves or payouts.

---

*USDT Mixer is a live service; the values in this guide match its public pages. Trust the current verification page, DNS records and API responses when they differ from any article, including this one.*

*Maintained by the usdtmixer.app team · Last reviewed: 2026-12-20*
