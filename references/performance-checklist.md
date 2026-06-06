# Performance Checklist

> Scope: generic performance considerations applicable across tech stacks. Stack-specific optimisation guides (e.g. `references/react-performance.md`) belong in their own files.

## Measure first

The first rule of performance work: **measure before optimising.**

- Define what "fast enough" means. The spec should provide measurable performance targets (response time at p95, time-to-interactive, query duration). If it doesn't, raise it.
- Establish a baseline before changing anything. You cannot prove an optimisation worked without one.
- Use profiling tools appropriate to the layer being optimised (CPU profiler, query profiler, network waterfall, browser DevTools).
- Beware of micro-benchmarks. They measure what you tell them to measure — not what users experience.

## Performance budgets

Set explicit budgets per critical path. Examples:
- Frontend: time-to-interactive < 3s on representative network conditions; Largest Contentful Paint < 2.5s; Cumulative Layout Shift < 0.1.
- Backend: p95 latency for primary endpoints < 200ms; p99 < 500ms.
- Database: no single query in critical paths > 100ms; no critical-path transaction touching > N rows.

Budgets are enforceable. Exceeding a budget is a finding, not a discussion.

## Common performance pitfalls

### Frontend

- [ ] No render-blocking scripts in the document head unless essential.
- [ ] Images are sized appropriately; large hero images use modern formats (WebP/AVIF) with fallbacks.
- [ ] Above-the-fold content prioritised; below-the-fold lazy-loaded.
- [ ] JavaScript bundles are split — users don't download admin panel code to view the homepage.
- [ ] Third-party scripts are loaded asynchronously and audited periodically.
- [ ] Layout shift is minimised — reserved space for images, ads, embeds.
- [ ] Font loading is optimised (preload key fonts, use `font-display: swap`).

### Backend

- [ ] No N+1 query patterns. ORMs that lazy-load by default are a common cause — verify with logs or query analysis.
- [ ] Hot paths use connection pooling, not new connections per request.
- [ ] Caches exist where the same computation or query happens repeatedly. Cache invalidation strategy is documented.
- [ ] Long-running operations are async (queued/backgrounded), not in the request path.
- [ ] Pagination is implemented on all list endpoints. No unbounded result sets.

### Database

- [ ] Indexes exist on every column used in `WHERE`, `JOIN`, and `ORDER BY` on hot paths.
- [ ] Composite indexes match query patterns (column order matters).
- [ ] `EXPLAIN` plans are reviewed for critical queries. Full table scans on large tables are a finding.
- [ ] Schema changes consider impact on read and write throughput.
- [ ] Bulk operations use bulk APIs, not row-by-row.

### Network

- [ ] HTTP/2 or HTTP/3 enabled where supported.
- [ ] Static assets served from a CDN.
- [ ] Compression enabled (gzip or brotli) for text-based responses.
- [ ] Appropriate cache headers set (`Cache-Control`, `ETag`).
- [ ] API responses include only the fields the client needs. Avoid "kitchen sink" responses.

## Premature optimisation

- Optimising code that is not on a hot path is wasted effort and adds complexity.
- The order of operations: **measure → identify hotspot → optimise hotspot → re-measure.**
- "It might be slow under load" is a hypothesis. Test it. If it doesn't reproduce, do not optimise.

## Scalability vs. performance

- **Performance:** how fast is one operation?
- **Scalability:** how does performance behave as load increases?

They are related but not identical. A system that handles one request in 100ms but degrades to 5s under 100 concurrent requests has a scalability problem, not a performance problem. Both warrant attention; conflating them leads to fixing the wrong thing.

## When to flag, when to fix

- Flag a finding when there is **evidence** of poor performance (slow query log, profiling output, observed latency).
- Do **not** flag a finding based on a theoretical concern with no measurement. "This loop could be slow" is not a finding.
- Architectural concerns with future performance implications can be flagged as observations, not findings.

## References

- Web Vitals: https://web.dev/articles/vitals
- High Performance Browser Networking (Ilya Grigorik): https://hpbn.co/
- Use The Index, Luke! — SQL indexing and performance: https://use-the-index-luke.com/
- Google's PageSpeed Insights documentation: https://developer.chrome.com/docs/lighthouse/performance/
