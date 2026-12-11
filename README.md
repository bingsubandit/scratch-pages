# scratch-pages

A public place for temporary test pages that need a real HTTPS address. Typical uses: opening a microphone or camera test on a phone, or sharing a prototype for a device check. GitHub Pages serves this repo from `main`, so each page lives at:

```
https://bingsubandit.github.io/scratch-pages/<project>/<page>/
```

## Rules (for people and agents)

1. **Everything here is public.** Anyone on the internet can read the repo and open its pages. Never commit:
   - secrets or tokens;
   - personal data or recordings;
   - model files that are not freely licensed;
   - code that is not needed to run the page.
2. **Static files only.** One folder per project and page: `<project>/<page>/index.html` plus its assets. Keep pages small; no Git LFS.
3. **Pages process data locally.** A page that uses the microphone, camera or files keeps that data in the browser. It sends nothing to any server unless the page says so plainly on screen.
4. **List every page below**, with what it is for and its source in the private repo. Delete a page when its test is done, and remove its row.
5. **Push straight to `main`.** Pages deploys within about a minute. Check that the URL loads before sending it to anyone.

## Pages

| URL path | Purpose | Source | Added |
|---|---|---|---|
| `vocalotl/mic-test/` | Checks whether a browser gives unprocessed microphone audio (no echo cancellation, noise suppression or auto gain) | `bingsubandit/vocalotl` `spikes/raw-audio/` | 2026-12-11 |
