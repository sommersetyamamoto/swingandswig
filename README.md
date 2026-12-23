# Swing & Swig

A live leaderboard for a Stableford scramble. Players enter scores from their phones, the board updates for everyone within a few seconds, and the tournament chair can hand out (or take away) points for any reason at all.

- **Leaderboard**: live standings, tap a team to see its card, and the chair's rulings feed
- **Scorecard**: one-tap stroke entry per hole, with points worked out for you
- **Chat**: clubhouse trash talk with emoji reactions, photos, videos, and the chair's rulings
- **Photos**: every photo and video from the chat in one gallery
- **Notifications**: optional phone alerts for rulings and chat, plus Add to Home Screen as an app
- **Chair** (password-protected): rulings, including hidden ones you reveal later, the "Roll a wildcard" button, scorecard lock, and event setup (name, course, date, 9 or 18 holes, pars, teams)

Stableford points: double bogey or worse 0 · bogey 1 · par 2 · birdie 3 · eagle 4 · albatross 5.

## How it's built

- `public/index.html`: the whole front end (no build step)
- `netlify/functions/api.mjs` + `src/handler.mjs`: a small API on Netlify Functions
- Data lives in **Netlify Blobs**, which comes with every Netlify site. There's no database to sign up for.
- Phones check for updates every 5 seconds while the page is open, and stop while it's in the background.

## Deploy

1. Push this folder to a new GitHub repo.
2. In Netlify: **Add new site → Import an existing project → GitHub**, then pick the repo. The build settings come from `netlify.toml`, so leave them as they are.
3. In **Site configuration → Environment variables**, add `CHAIR_PIN` set to the chair password (letters, numbers or both). Then trigger a redeploy so it takes effect.
4. Open the site, tap **Tournament chair? Sign in** at the bottom (or go to `/#chair`), enter the chair password, and set up the event and teams.
5. Share the link with players. They choose their team on the Scorecard tab.

## Run locally

```bash
npm install
npm run dev
```

Then open http://localhost:8888 and use chair password `1234`. Local data is kept in memory and resets when the server stops. `netlify dev` also works if you have the Netlify CLI.

## Years and the archive

The site shows the current tournament (the 6th Annual, December 3, 2027). The 5th Annual (2026) is a read-only archive at `/?year=2026`, linked from the Leaderboard and the footer: final results, scorecards, chat, photos, groups and rules, exactly as they ended.

- Each year keeps its own copy of the event data in Netlify Blobs. 2027 uses keys under `2027/` (`2027/config`, `2027/scores`, …); 2026 keeps the original unprefixed keys, so nothing was moved or copied. Photos/videos and phone notification sign-ups are shared across years.
- The API reads a past year with `?event=2026` and refuses any change to it.
- To start another year later: add it to `EVENTS` and set `CURRENT_EVENT` in `src/handler.mjs`, mark the previous year `archived: true`, then update `CURRENT_YEAR` and the archive links in `public/index.html`.
- The 2026 groups, team rules and ★ rule holes are built into the page for the archive only. For 2027 the Groups and Rules tabs say they're coming soon until they're added.

## Photos and videos in chat

- Photos are shrunk on the phone (to 1600px JPEG) before uploading, so they're quick even on a weak signal.
- Videos can be up to **50 MB** (roughly 30 seconds of iPhone 1080p video). They upload in 3 MB pieces because Netlify Functions accept about 6 MB per request, and they play back with seeking.
- Files live in the same Netlify Blobs store as everything else. Deleting a message deletes its photo or video too.
- The **Photos** tab shows every photo and video shared in chat (`GET /api/gallery`), newest first, with a full-screen viewer (swipe or arrow keys, Save, Delete). The chat keeps the newest 300 messages, but photos and videos stay in the Photos tab after their message scrolls away. The uploader or the chair can delete one from the viewer.
- Every view of a video streams through the site's function, so lots of video counts against your Netlify bandwidth and function usage.

## Team rule holes

Each team has a few holes with a team-specific rule. Those holes get a ★ and a tint on that team's scorecard, and the hole screen says "★ Team rule on this hole". The rule text itself isn't shown anywhere. The 5th Annual teams' holes are built in and matched by team name. The chair can change them per team in **Chair → Event setup** (the ★ Rule holes box, for example `4, 12, 16`).

## Prediction rule

Each team predicts its Stableford points before the round. The chair enters predictions in **Chair → Event setup** (the Prediction box next to each team). Players can't see them until the rule is turned on.

When the round is over, the chair taps **🏁 Post final results** in the Chair tab. The app lists any team that hasn't finished or has no prediction, and on confirm it locks scorecards and applies the rule:

- Predicted higher than the team scored: subtract the difference. Predicted 22, scored 20 → 18.
- Predicted lower: add the difference. Predicted 15, scored 20 → 25.
- That's applied to the gross points, then the chair's rulings are added.

The leaderboard then shows Gross, Pred, +/−, Adj and Total. Tapping a team shows the math. Turning the rule on also posts to the chat and sends a notification. **Undo final results** takes it back down and hides predictions again. Teams with no prediction entered aren't changed.

## Phone notifications

Players turn these on at the bottom of the **Chat** tab and choose **Chair's rulings only** or **Rulings and chat messages**. Rulings arrive as soon as they're posted or revealed. Hidden rulings send nothing until the chair reveals them.

- **iPhone:** add the site to the Home Screen first (Safari → Share → Add to Home Screen), open it from there, then turn notifications on. Apple only allows web notifications for Home Screen web apps (iOS 16.4 or later).
- **Android:** turn them on straight from Chrome.
- No setup is needed in Netlify. The site creates its push signing keys the first time someone asks for them and keeps them in Netlify Blobs. To use your own keys instead, set `VAPID_PUBLIC_KEY` and `VAPID_PRIVATE_KEY`.
- Phones that uninstall or turn notifications off are removed automatically the next time a notification bounces.

## Notes

- Anyone with the link can enter scores for any team, like a paper card in the cart. Lock the scorecards when the round ends.
- Hidden rulings never leave the server for non-chair viewers.
- To reset for a new event, delete the `swing-and-swig` store under **Blobs** in the Netlify UI, or use new team names.
