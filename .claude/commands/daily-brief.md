---
description: Daily pre-market brief — runs automatically via cron, but can also be invoked manually. Saves to reports/daily/ AND emails to the user.
---

Use the Agent tool with `subagent_type: "portfolio-manager"`:

> "Daily brief mode (scheduled). Read portfolio.yaml. Dispatch market-analyst-{kr,us,asia} ONLY for markets present in holdings. For each currently-held ticker with an earnings event in the next 5 trading days, dispatch fundamental-analyst-{market}. Save reports/daily/<DATE>.md with:
>   - Holdings P&L day-over-day (use yfinance quote)
>   - Market summary per region (1 paragraph each)
>   - Today's calendar items affecting holdings
>   - Top 3 actionable signals (no recommendation, just signals)
> Length: under 1 page. No financial-advisor or tax-advisor calls — this is informational."

Save the result to `reports/daily/<YYYY-MM-DD>.md` and print path.

## Email delivery

After the markdown report is saved, send it to the user via Gmail:

1. Read `reports/daily/<YYYY-MM-DD>.md`
2. Convert the markdown to simple HTML (headings → `<h2>`, lists → `<ul>/<li>`, tables → `<table>`, paragraphs → `<p>`).
3. Call `mcp__Gmail__send_message` with:
   - `to`: `["mkim0628@gmail.com"]`
   - `subject`: `[주식 브리핑] <YYYY-MM-DD> — 보유종목 및 시장 동향`
   - `htmlBody`: the converted HTML, wrapped in a lightweight style (table borders, 14px font, max-width 720px).
   - `body`: plain-text fallback (strip HTML tags).

If Gmail MCP is not available in the executing environment (cron spawns a Claude session that lacks the connector), log a warning to `logs/daily-<DATE>.log` and skip the email step — do not fail the whole command.

Confirm delivery by printing the returned `viewUrl`.
