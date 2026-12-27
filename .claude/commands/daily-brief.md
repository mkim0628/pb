---
description: Daily pre-market brief — runs automatically via cron, but can also be invoked manually.
---

Use the Agent tool with `subagent_type: "portfolio-manager"`:

> "Daily brief mode (scheduled). Read portfolio.yaml. ALWAYS dispatch market-analyst-kr (every day, even with no KR holdings; the user wants to know which Korean sectors and stocks are hot and rising, more than index news). Dispatch market-analyst-{us,asia} only for markets present in holdings. For each currently-held ticker with an earnings event in the next 5 trading days, dispatch fundamental-analyst-{market}. Save reports/daily/<DATE>.md with:
>   - Holdings P&L day-over-day (use yfinance quote)
>   - Market summary per region (1 paragraph each)
>   - 국내 주도 섹터·종목 section (always): top 3-5 rising sectors/themes (day and week % change, why), 2-3 leading stocks in each (close, % change, reason, source link), with overheating / KRX 투자주의 flags; keep index figures to one line
>   - Today's calendar items affecting holdings
>   - Top 3 actionable signals (no recommendation, just signals)
> Length: under 1 page. No financial-advisor or tax-advisor calls — this is informational."

Save the result to `reports/daily/<YYYY-MM-DD>.md` and print path.
