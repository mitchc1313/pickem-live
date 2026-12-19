# Pick'em Live

Live standings for a Yahoo Pro Football Pick'em group. Yahoo only updates standings when a game goes final; this page scores every pick against live NFL scores as the games are played.

- Live scores come from ESPN's public scoreboard and refresh every 20 seconds while games are on.
- Picks come from Yahoo's group picks page: copy the page (or use the bookmarklet in Setup) and paste it in. Yahoo has no API for Pick'em picks.
- Scores against the spread or straight up, with or without confidence points.
- Picks are saved in your browser. **Publish to group** (in Setup) saves the week's picks, spreads, season totals and scoring settings to `data/group.json` in this repository, and everyone who opens the site loads them automatically. Publishing needs a fine-grained GitHub token with Contents: Read and write on this repository, saved only on the publishing device.
- "Copy share link" still carries a single week's picks in a link.

It's a single `index.html` with no build step, served by GitHub Pages.

<img src="docs/preview-standings.png" width="320" alt="Standings"> <img src="docs/preview-games.png" width="320" alt="Games">
