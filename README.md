# bluepeek-lead-scraper

Scheduled jobs that add Australian small businesses to BluePeek's lead pipeline.

- **Lead scrape** (every 4 hours): looks up leads whose check is missing or about to expire, then pages through Google Maps results by area and trade to find businesses not yet in the pipeline. It learns which trades pay off, stops when pages stop giving new results, and stops if Google refuses searches. Results go to the pipeline through token-protected database functions.
- **Write personal texts** (every 2 h, 08:30–18:30 AEST): drafts the opening SMS for newly prepared leads. Nothing is sent from here.

`dist/` holds generated bundles; the source lives in a private repository. The only credential is the `SCRAPER_TOKEN` Actions secret.

`details` mode looks up each lead once and saves its rating, review count, hours, services, logo link, social link and review snippets to the private `lead_details` table. New leads get most of these as they are found. Logo links are unchecked (some are dead or show another business) and snippets are for rewording only, never for printing.
