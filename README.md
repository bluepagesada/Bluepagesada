# Blue Pages – Cardano Real-World Utility Directory

The strictest Cardano project directory in existence.

**Only projects with proven revenue, real users, or government/enterprise adoption are listed.**  
No hype. No memecoins. No vaporware. No exceptions. Ever.

Live site → https://bluepagesada.github.io/Bluepagesada/

### Curation Rules (non-negotiable)
- Must have verifiable on-chain revenue **or** off-chain revenue proof  
- **or** real users on mainnet (not testnet)  
- **or** signed government/enterprise contract (publicly verifiable)  

If it doesn't meet the bar, it doesn't get listed. Period.

### Daily Updates
The site is JSON-driven. Adding/removing a project = one-line edit in `projects.json`.  
No more editing giant HTML files like a caveman.

### Submit a Project
Use the "Submit Project" button on the site → reviewed manually within 48h.

### Donate to Keep It Running
ADA address in footer (QR + copy button). All donations go to server costs and curator time.

Maintained with zero compromise by **@BluePagesADA**

"The only Cardano directory that actually matters."

### Live Metrics
The site includes a live metrics panel (price, 24h change, market cap, 24h volume, DeFi TVL) that pulls data from public APIs:

- **Price / Market data:** CoinGecko (public, no API key required)
- **DeFi TVL:** DefiLlama `/protocols` (the site sums TVL for protocols where `gecko_id` matches the coin id)

The metrics load once on page load (no periodic refresh). You can customize which coin is used by adding an optional `metricsConfig` object to `projects.json` (or create a `metrics.json` and adapt the script). Example `metricsConfig` shape inside `projects.json`:

```
{
	"metricsConfig": {
		"coinId": "cardano"
	}
}
```

Notes:
- These are client-side requests from the browser — watch for CORS and rate limits from the upstream APIs.
- If any upstream API is unavailable, the site will gracefully show "N/A" for those fields.
- For production reliability or to avoid CORS/rate limits, proxy these API calls through a small server that caches results.
