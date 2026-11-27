# $RCPT site concept

Static, dependency-free prototype for the $RCPT narrative.

**Primary site:** https://usercpt.vercel.app/  
**Backup Pages mirror:** https://nathanoyewole.github.io/rcpt-verify/

Files:

- `index.html` — clickable single-page concept
- `DESIGN.md` — design system and rationale
- `README.md` — this file

Open directly in a browser or serve locally:

```bash
cd /data/workspace/rcpt-site
python3 -m http.server 8789
```

Then visit `http://127.0.0.1:8789/`.

The receipt panel is live:

- paste any Solana mint address and press **CHECK**;
- data comes from RugCheck, with manual source links to DexScreener and Solscan;
- share by copy link, print/PDF or JSON download;
- `?mint=<address>` opens a direct receipt link.

Nothing here connects a wallet, buys, sells, collects email or submits a transaction.

## Deploy to Vercel

The repo is already configured with `vercel.json`.

1. Go to https://vercel.com/new.
2. Import `NathanOyewole/rcpt-site`.
3. Framework preset: **Other**.
4. Root directory: `.`.
5. Build command: leave empty.
6. Output directory: `.` from `vercel.json`.
7. No environment variables.
8. Deploy.

No backend, no keys, no serverless functions needed.
