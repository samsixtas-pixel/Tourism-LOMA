# Production upgrade gates

First increment: mobile destination cards, display FX, contact responsive layout, homepage metadata and price research. Not yet production verified.

- Currency: extract into standalone module; replace generic text scanning with explicit USD amount bindings; verify every page, dynamic planner, compare, enquiry and failure paths; show rate timestamp and distinguish display from settlement. Check provider terms and Tanzanian currency requirements before launch.
- Mobile: browser test 320/375/390/480/767/768/1024/1440 widths, photo crop, text contrast, keyboard and reduced motion; preserve desktop.
- Content: research official park sources and experienced operators; write original day-by-day itineraries, inclusions, exclusions, seasonal advice and accommodation options; client must verify all offers and claims.
- Maps: verify coordinates, implement route GeoJSON and day selection; validate road access with operator.
- SEO: obtain production domain; generate canonical URLs, XML sitemap, robots.txt, unique metadata and appropriate structured data; submit Search Console and verify indexing. No fake reviews or guaranteed ranking.
- Booking: preserve trip details in enquiry, validate inputs, confirm availability and cost before accepting deposits; backend and payment integration only after client approval.
- QA: link checker, browser tests, accessibility, performance, security, exchange-rate failures; document evidence before merging.
- Marketing: verified business profiles, authentic reviews, useful travel guides, reputable tourism directory listings and earned links. Measure organic impressions, qualified leads and bookings.
