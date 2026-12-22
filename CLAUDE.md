# Strokes Gained

Personal strokes-gained golf tracker PWA. Static site: vanilla ES modules, no framework, no build step.
Rounds are stored on the phone first and synced to Supabase. See README.md for features, setup and invites.

## Workflow
- This repo is the source of truth. The Claude design artifact is for mockups only; don't copy files from it over the repo. Its `config.js` is blank, which would turn off sync.
- Work on a branch and open a PR. Never push to `main`: Cloudflare Pages deploys it to users' phones.
- Keep diffs small and don't reformat unrelated code.

## Layout
- `js/app.js`: all screens and actions. State is in `S`; `SCREENS` maps names to functions that return HTML strings; `A` holds click actions (`data-a`) and `IN` input handlers.
- `js/sg.js`: strokes-gained maths. Pure functions, no storage or UI.
- `js/db.js`: IndexedDB. `js/sync.js`: Supabase sync.
- `app.css`: app styles. `ds.css`: design system; use its CSS variables rather than hard-coded values.
- `baseline/*.json`: expected-strokes table and handicap adjustments.
- `supabase/*.sql`: run by hand in the Supabase SQL Editor. Nothing applies them on deploy.

## Rules
- **Bump `VERSION` in `sw.js` in every PR that changes a file the app loads.** The app is served cache-first, so without it phones keep the old version. `config.js` alone is the exception. Docs, SQL and tests don't need a bump.
- When adding, renaming or removing an app file, update `FILES` in `sw.js` too. One missing file makes the whole update fail to install.
- `js/app.js` and `sw.js` use CRLF line endings; other text files use LF. Preserve each file's endings, or the diff touches every line.
- Never make the app reload on its own; someone may be mid-hole.
- Escape user-entered text with `esc()` when building HTML.
- Save user edits with `db.put()`, which marks them for sync. `db.putRaw()` is for sync and import only.
- Delete synced records by setting `deleted_at`, not by removing them, so the deletion reaches other devices.
- Strokes gained is calculated, never stored. A change to `js/sg.js` or `baseline/` changes past rounds too; say so in the PR.
- If the IndexedDB stores change, bump `VERSION` in `js/db.js` and upgrade without losing existing rounds.
- Courses are shared by all signed-in users; rounds, holes and prefs are private to each user. Keep the row-level security policies that enforce this.
- For a schema change, add a separate re-runnable SQL file. Say in the PR what to run and whether it must run before the merge.
- Don't re-run `supabase/schema.sql` on the live database: it puts back the old `own_rows` policy on `courses` that `shared-courses.sql` removes.
- Signing in from a local copy or preview uses the live Supabase database. Test signed out unless told otherwise.

## Checks
Syntax:

    for f in js/*.js; do node --input-type=module --check < "$f" || echo "FAILED $f"; done

Calculation tests: run `python3 -m http.server 8000` in the repo root and open `http://localhost:8000/tests.html`. Every row should pass. Add a case there when changing `js/sg.js`.

The app itself is at `http://localhost:8000`; check it at phone width.
