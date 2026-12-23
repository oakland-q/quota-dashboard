# Roadmap

A short, practical roadmap for quota-dashboard. Items are ordered by
usefulness for day-to-day quota tracking, not by size.

## Now

- [ ] Document how to add a provider adapter (auth, usage endpoint,
      and how remaining quota is normalised across providers).
- [ ] Threshold alerts: warn at 80% and 95% of a provider's quota
      before it runs out, instead of only showing a progress bar.
- [ ] Show the reset time next to each quota bar so it is clear when
      usage refreshes.

## Next

- [ ] Usage history: keep daily snapshots and extend the trend chart
      beyond the current view.
- [ ] Export usage history as CSV/JSON for spreadsheets and scripts.
- [ ] Cost estimate per provider alongside raw token/request counts.

## Later

- [ ] Optional local-only mode: read usage from provider APIs in the
      browser, with no server storing keys.
- [ ] More provider adapters, prioritised by free-tier availability.

## Non-goals

- Storing API keys on a server.
- Billing or payment features; this is a tracking tool, not a gateway.
