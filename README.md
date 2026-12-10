# StockReport — Public market reports

Responsive static website in Traditional Chinese. Start at `index.html`, or open `us.html` / `tw.html`.

## Published information
- Public US stock / AI industry commentary and Taiwan market commentary only.
- Unverified market figures remain **待核實**; chart decorations are not market data.
- Taiwan report requires evidence that TWSE opened for trading that day; do not publish a daily trading report on closed days.
- US report distinguishes effective regulation, published-not-effective regulation, proposals, and rumors.
- Publishing date is NOT equivalent to quote timestamp.

## Privacy: fail closed
Do **not** commit user portfolios, positions, holdings percentages, investment amounts, purchase costs, realized or unrealized P/L, account details, emails, identifiers, private conversations, API keys, tokens, or non-public source materials. Apply an allowlist of public data fields before HTML/JSON generation. A public Git commit may be permanently visible in history. Do not assume redacting rendered HTML alone is sufficient.

## Automation status
Initial website pages have been committed. **Scheduled report generation and automated GitHub push are not connected yet.** ChatGPT scheduled-task output is NOT automatically accessible to GitHub Actions. A separate trustworthy public-data acquisition, verification, safe-serialization, and publishing workflow is required before enabling automated commits. Never deploy a workflow that fabricates or fills missing market data. Configure GitHub Pages source manually under Settings → Pages (Deploy from a branch, main/root), if not already enabled.

## Sources
[SEC EDGAR](https://www.sec.gov/edgar/browse/?CIK=1045810), [NVIDIA IR](https://investor.nvidia.com/), [BIS](https://www.bis.gov/), [TWSE](https://www.twse.com.tw/).

Not personal financial advice.
