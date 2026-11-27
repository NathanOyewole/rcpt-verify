# $RCPT Verifier — how the receipt works

## Core idea

$RCPT is the meme. The verifier is the product.

The site takes a Solana mint address, reads public on-chain and market data from independent sources, and renders a timestamped **receipt**: a shareable snapshot of what could be verified at that moment.

Nobody has to trust the project’s word. They check the receipt, then check the source links.

## What gets verified

### On-chain facts — automatically verified

These come from RugCheck, which works directly from the browser without a proxy:

- Mint address exists.
- Mint authority: present or revoked.
- Freeze authority: present or revoked.
- Decimals and supply.
- Token program.
- Creator address and creator balance.
- Top-10 holder concentration.
- Insider flags where the source provides them.
- RugCheck risk score and named risks.
- Total holders, price and market liquidity.

DexScreener and Solana RPC are included as **manual source links** in the receipt. They are not fetched in v1 because those endpoints do not allow browser CORS from a static site.

### Pledges — published, not magically verified

These are claims the team publishes alongside the receipt:

- No team allocation.
- LP burned or locked.
- Fees fixed or disclosed.
- No botting / wash trading.
- No undisclosed paid shills.

The engine does **not** pretend these are on-chain facts. It separates them into a `PLEDGES` section and requires a link or wallet address for each. If there is no link, the receipt says `UNVERIFIED CLAIM`.

## Receipt object

Every receipt is a small JSON object:

```json
{
  "receipt_id": "RCPT-<MINT_PREFIX>-<UTC_DATE>",
  "mint": "<full Solana mint>",
  "generated_at": "2026-11-27T12:00:00Z",
  "verdict": "CLEAN | CAUTION | REJECT",
  "checks": {
    "mint_authority": "NONE",
    "freeze_authority": "NONE",
    "top10_pct": 23.49,
    "creator_balance_pct": 0,
    "rugcheck_score": 1,
    "liquidity_usd": 38324,
    "volume_h24_usd": 898799
  },
  "pledges": [
    { "claim": "No team allocation", "status": "PUBLISHED", "link": "..." },
    { "claim": "LP burned", "status": "UNVERIFIED CLAIM", "link": "" }
  ],
  "sources": [
    "https://api.rugcheck.xyz/v1/tokens/<mint>/report",
    "https://api.dexscreener.com/tokens/v1/solana/<mint>",
    "https://api.mainnet-beta.solana.com"
  ],
  "snapshot_hash": "sha256-of-the-json-fields"
}
```

## Generation flow

1. User pastes a Solana CA into the verifier.
2. Site calls RugCheck for authorities, holders, risk, price and liquidity.
3. Site normalises the numbers and renders the receipt card.
4. Site computes a SHA-256 hash of the receipt fields.
5. Site shows the timestamp, source links and verdict.
6. User can share the receipt as a link, print/PDF, or JSON.

The hash is not blockchain proof. It is tamper evidence: if someone edits the displayed numbers, the published hash no longer matches the fields.

## Verdict logic — v1 heuristic

- `CLEAN`: no mint/freeze authority, RugCheck score low, top-10 under 50%, creator balance disclosed, liquidity visible.
- `CAUTION`: clean authorities but top-10 50–90%, or liquidity/volume too thin, or a pledge is unverified.
- `REJECT`: mint/freeze authority live, extreme RugCheck score, top-10 over 90%, or contradictory public claims.

This is a data label, not investment advice.

## What the $RCPT token adds

Without the verifier, $RCPT is just another ticker. With it:

- the holder becomes a receipt-checker;
- the community ritual is “check the receipt before you ape”;
- every launch claim can be answered with a public snapshot;
- the DIH-style contradiction becomes the marketing;
- the project’s own launch must pass the same tool or the narrative dies.

## What it does not do

- No wallet connection.
- No signing.
- No buying or selling.
- No price prediction.
- No guarantee that a clean receipt means a safe or profitable token.
- No claim that pledges are true unless they are backed by a public link.

## V1 build scope

The smallest real version:

- one CA input field;
- live fetch from RugCheck;
- manual source links to DexScreener and Solscan;
- receipt card with CLEAN / CAUTION / REJECT;
- SHA-256 snapshot hash;
- copy link / print or save PDF / download JSON;
- `$RCPT` branding;
- explicit `SNAPSHOT ONLY, NOT INVESTMENT ADVICE` footer.

No accounts. No database. No wallet. No backend required for v1.
