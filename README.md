# Fowl Play: Big Chicken Rodeo

A Joust-style arcade game: cowboys on big chickens, with an online leaderboard.

## Files
- `index.html` is the whole game
- `netlify/functions/scores.mjs` is the leaderboard API at `/api/scores`, which keeps scores in Netlify Blobs
- `netlify.toml` and `package.json` hold the Netlify settings and the one dependency

## Deploy on Netlify
1. Put these files in a GitHub repo, keeping the folders as they are.
2. In Netlify, choose **Add new site → Import an existing project**, then pick the repo.
3. Leave the build command blank. The publish directory is `.` and is already set in `netlify.toml`.
4. Deploy. Netlify sets up Blobs storage automatically, so you don't need keys or a database.

Drag-and-drop deploys only publish static files, so the leaderboard would not work with one. Use the GitHub import, or run `netlify deploy --prod` from the Netlify CLI.

## Leaderboard rules
- Names can be up to 10 letters or numbers.
- Each IP address can post once every 15 seconds.
- Scores above what a real run can reach by that wave are rejected.
- The top 50 scores are stored and the top 10 are shown.

To reset the board, delete the `leaderboard` store under Netlify → Blobs.
