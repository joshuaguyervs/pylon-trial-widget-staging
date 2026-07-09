# pylon-trial-widget-staging

Throwaway staging page for the Pylon (usepylon.com) chat widget trial.
Serves one static HTML page ("VergeSense Help") with no real content, no
auth, no credentials — just a live page for testing widget placement and
behavior.

**Temporary.** Exists for the Pylon trial, Jul 13-19 2026. Delete the
Railway service and archive this repo after the trial readout ships
Jul 20 2026.

## What this is for

- Day 0: smoke-check that the page is live and reachable before the trial
  starts.
- Day 4: live-widget chatbot tests, including an anonymous-visitor path
  run by a teammate acting as a customer.

## Friday (Jul 10) instructions — pasting the widget snippet

Once Pylon provisions the trial instance and hands over the embed
snippet:

1. Open `index.html`.
2. Find this line near the end of the file, just before `</body>`:
   ```html
   <!-- PYLON_WIDGET_SNIPPET: paste embed script here (see README) -->
   ```
3. Replace that comment with Pylon's embed `<script>` snippet, verbatim.
4. Commit and push to `main`:
   ```
   git add index.html
   git commit -m "Add Pylon widget snippet"
   git push
   ```
5. Railway auto-deploys on push to `main`. Wait ~30-60s, then reload the
   live URL to confirm the widget appears.

That's it — no other files need to change.

## Deploy setup (already done)

- Static page, no build step, no framework.
- Served via `npx serve` (see `package.json` / `railway.toml`) so Railway
  can host it as a Node service without any real backend logic.
- Railway project is linked to this repo; pushes to `main` auto-deploy.

## Live URL

See the pinned link in the project/task tracker, or run `railway status`
in this repo to get the current deployment URL.

## Teardown (after Jul 20 readout)

1. Delete the Railway service (Railway dashboard → project → service →
   Settings → Delete Service).
2. Archive this GitHub repo (repo → Settings → Archive this repository).

Nothing here touches real VergeSense systems or data, so teardown is
just "delete and archive" — no data migration, no credential rotation.
