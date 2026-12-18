# Handover: markdown-converter-fixtures

Snapshot: 18 Dec 2026, written from the account-wide handover.

## What this is

Test fixtures for Bach's A2 article for the Manicule freelance technical writer application: 12 pages at https://test.bachwidy.site (6 defect classes x 2) with public `needles.json`, used to compare Firecrawl, Crawl4AI and Jina Reader. Each tool ran twice (23 and 24 Nov 2026) with byte-identical outputs.

## Results

- Needles kept: Crawl4AI 12/12, Firecrawl 11/12 (missed page 08), Jina 11/12 (missed page 09).
- LLM fully correct: Crawl4AI 11/12, Firecrawl 7/12 (+2 partial), Jina 9/12.
- Default pick: Crawl4AI. Jina is fine unless @-pinned commands sit behind Cloudflare. Firecrawl is risky where footnotes or version numbers carry facts.

## Status

- Article published on LinkedIn 25 Nov 2026: https://www.linkedin.com/pulse/i-spent-7-hours-testing-3-markdown-converters-one-full-widyantoro-rc7oc
- Application sent to writers@manicule.dev on 25 Nov 2026. No reply recorded as of 18 Dec.

## Open items

1. Page 09: the Jina miss is inferred to be Cloudflare Email Obfuscation turning `next@16.4.6` into `[email protected]`. The re-hosting proof was never run.
