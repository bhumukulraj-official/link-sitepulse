# ADR-001 — Next.js full-stack application with bounded monitoring worker

- **Status:** Accepted
- **Context:** SitePulse needs an agency UI, a five-minute checker for up to 50 public URLs and a public status page. A global probe network and 24/7 response are excluded.
- **Decision:** Use one maintained Next.js full-stack application with server-side domain modules and a bounded scheduled HTTP worker. Use the simplest maintained cron/queue mechanism for five-minute checks and Telegram alerts; no headless browser, Lighthouse lab or multi-region probe service.
- **Consequences:** One deployment fits ₹25,500. The client must approve hosting/scheduler capacity and URL authorization. Higher frequency, global probes or synthetic browser checks require new scope and price.
