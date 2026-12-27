# DAREBEE WOD in 3D

**Live: <https://abhino.github.io/darebee-3d/>** (source: <https://github.com/Abhino/darebee-3d>)

A single-file bridge between [DAREBEE's Workout of the Day](https://darebee.com/wod.html) and the
[TalktoFit 3D Exercise player](https://cihataykas.github.io/talktofit-3d-exercises/).

It looks up today's scheduled DAREBEE workout, reads the exercise list from the workout description,
matches each exercise to the closest animation in TalktoFit's 680-exercise 3D catalog, and shows the
3D player next to the workout's sets, reps and form notes.

## Open it

- Double-click `index.html` (or right-click → Open in default app from Obsidian's file explorer).
- If the browser refuses to fetch the DAREBEE data from a local file, serve the folder locally:
  `python3 -m http.server 8080` in this folder, then open <http://localhost:8080/>.
- To use it on a phone, upload this folder as-is to any static host (GitHub Pages, Netlify, Cloudflare Pages).
  No build step and no server code are needed.

Use the **Workout date** picker (or `?date=2026-12-27`) to view another day from the published schedule.

On a phone the 3D player opens automatically at the top and is scaled to fill the screen. Tapping an
exercise in the list below scrolls back up to the animation.

## How it works

1. Fetches `darebee.com/wod.html` and `darebee.com/workouts/<wod>.html` through
   [r.jina.ai](https://r.jina.ai) (a public page-to-text reader that allows browser requests).
   `darebee.com` itself sends no CORS headers, so a browser page cannot call it directly.
2. Reads the DAREBEE description's first paragraph (for example *"Each set is 10 reverse crunches,
   10 crunch kicks, 4 raised leg circles and a 10-count hold."*) and turns it into exercise + reps rows.
3. Matches each DAREBEE name against TalktoFit's `catalog.json`:
   - **exact** – same movement, different wording (e.g. *squats* → Bodyweight Squat)
   - **closest** – nearest available animation (e.g. *crunch kicks* → Bicycle Crunches)
   - **no 3D match** – nothing close (e.g. *butt kicks*), choose one yourself
4. Embeds `https://cihataykas.github.io/talktofit-3d-exercises/` in an iframe and changes its
   `#exercise-id/male` hash to play each row. On wide screens the iframe is shifted to hide
   TalktoFit's own sidebar and show only its player.
5. Every **Change 3D exercise** dropdown lets you override the automatic choice. Overrides are saved in
   your browser's `localStorage` and are reused the next time that exercise appears.
   **No 3D — skip this exercise** hides a row; **Auto-match** restores the automatic choice.

## Known limits

- DAREBEE has no structured exercise list; its workout cards are images and the text is prose.
  The parser handles the common DAREBEE patterns ("Each set is…", "The first row is…", "Then do…",
  "Finish with…") but misses unusual wording or repeats. In that case the page tells you and links
  to the original workout.
- DAREBEE moves are mostly bodyweight/conditioning; TalktoFit is gym-oriented. Around a quarter of
  the scheduled workouts' rows match exactly, about two thirds get a clearly labelled stand-in, and
  the rest have no equivalent (as of the Dec 2026 – Feb 2027 schedule).
- The schedule is read live. Once DAREBEE publishes a new month it appears automatically.
- `r.jina.ai` free tier allows about 20 requests per minute; results are cached in `localStorage`
  (schedule 6 h, workout pages 12 h, 3D catalog 7 days). Use **Refresh** to clear those caches.
- Nothing is sent anywhere except the two public sites above.

## Licenses & credits

- **This bridge (`index.html`):** MIT — see [LICENSE](LICENSE). Copyright 2026 Abhinav Vijaykumar.
- **DAREBEE workouts, descriptions and cards:** [DAREBEE](https://darebee.com) — CC BY-NC-ND.
  None of their material is stored in this repo; it is fetched live from darebee.com for personal,
  non-commercial use and credited with a link back to the source. It is **not** covered by this repo's MIT license.
- **TalktoFit 3D Exercises:** [cihataykas/talktofit-3d-exercises](https://github.com/cihataykas/talktofit-3d-exercises),
  MIT © 2026 Mustafa Cihat Aykaş. Its player is embedded from `cihataykas.github.io` and its catalog is
  fetched at runtime — no player code or 3D data is copied into this repo, and it is **not** covered by
  this repo's MIT license.
