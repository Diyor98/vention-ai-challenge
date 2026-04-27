# Task 1 — Leaderboard Replica with Test Data

## Goal

Recreate the visible structure of an internal SharePoint leaderboard page as a standalone, openable HTML file, while replacing every piece of personal information (names, photos, job titles, departments, scores, activity entries) with fully fabricated test data. The deliverable must render correctly without any build step or local server.

## Approach in one line

Treat the original page as a *layout reference only*, capture its visual contract via the browser, then rebuild a clean static replica with a synthetic data layer — no original strings, images, or markup carried over.

## Tools used

The work happened across two tool surfaces:

**Browser automation** (Claude in Chrome). I attached to the user's existing Chrome session, opened the SharePoint page, and used `javascript_tool` and `computer.screenshot` to read the rendered DOM, extract computed styles (font stack, panel background, accent colors), and capture screenshots of both the collapsed and expanded card states. I deliberately did *not* save or inspect the source HTML beyond the structural cues needed to understand the component hierarchy (top bar → breadcrumb → leaderboard panel → filters → podium → ranked list with expandable activity tables).

**File tools + a Linux sandbox** (`Read`, `Write`, `Edit`, `bash`). Used to author the replica, run `node --check` for syntax validation on the generated JS, validate the HTML for unclosed tags via Python's `html.parser`, and run a small Node.js generator script that produced the fixture deterministically.

## How I handled data replacement

The key rule I held myself to: **nothing identifiable from the original page survives in the output**. That includes obvious things (names, faces, departments) but also less obvious leakage vectors:

The category set (`Education`, `Public Speaking`, `University Partnership`) and the visual scaffolding (filter row, podium with gold/silver/bronze tiers, expandable activity rows) are domain-generic — they describe a class of leaderboard pattern, not the specific organization. I kept those because the user asked for a faithful copy of the layout.

Names are drawn from a pool of 80 common given names and 65 common surnames combined randomly with collision avoidance — no overlap with the original employee list. Job titles come from a generic engineering/HR/marketing role catalog. Department codes follow a plausible-looking pattern (`DEPT.<prefix>.<group>[.<suffix>]`) that mirrors the *shape* of the originals without copying any specific code.

Avatars are not stock photos or scraped images. They are inline SVG with the person's initials over a per-seed gradient. The seed lives on the record so the same row gets the same color across re-renders. This sidesteps both PII concerns and any image hosting requirements.

Scores, year/quarter assignments, category counts, and activity entries are all synthesized inside a deterministic generator. I used a Mulberry32 PRNG seeded with a fixed integer (42) so the fixture is byte-identical across runs, which matters if a reviewer wants to reproduce what they saw.

## Architecture choices and why

**Single-file output.** Originally the code split into `index.html`, `styles.css`, `data.js`, `app.js`, and a generator. Once the data was right I inlined the CSS, the fixture, and the runtime logic into one HTML file. Trade-off: the file is larger (~240 KB), but the deliverable now satisfies the "open it and it works" contract with zero ceremony — no relative paths, no MIME issues with `file://`, no need to serve it.

**Filter pipeline as a single pure function.** The three dropdowns plus the search box all funnel into one `applyFilters → sort → render` pass. With 220 rows this is essentially free, and it removes a class of bugs where the podium and the list could drift out of sync after a state change. If row count grew into the thousands I'd swap the list rendering for a keyed diff or a virtualized list, but that's premature for a fixture.

**Deterministic generator over hand-typed rows.** Hand-typing 220 rows is tedious, error-prone, and produces an opaque artifact. A seedable generator means the data is reproducible, the volume is a one-line change (`TOTAL_ROWS`), and the synthetic-ness is honest and auditable. The generator script was removed from the final deliverable since the fixture is now baked into the HTML, but the approach is documented here so it can be reintroduced if the data ever needs to be regenerated at scale.

## What I'd do differently in a production setting

I'd separate the fixture and the runtime back into discrete modules and bring the generator under a real test harness. The single-file form is a deliverable convenience, not an architecture I'd ship.

I'd also formalize the record schema as a TypeScript interface (`LeaderboardEntry`) and have the generator emit JSON validated against it, so the fixture and the renderer can't disagree on field shape. For this task that overhead wasn't worth it.

## Files

`task-1/index.html` — single self-contained file. CSS, fixture (220 rows, seed 42), and render/filter logic all inlined. Open in any modern browser.
