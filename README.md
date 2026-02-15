# MindPath – AI Therapy Companion

A minimalist, calming mental health companion app built with **pure HTML and CSS**. Designed as a UI prototype/demo based on the MindPath product requirements.

## Features

- **Dashboard** – Mood check-in slider, next session, today's focus progress, AI companion access
- **AI Chat** – Conversational interface with voice waveform indicator, file upload placeholder
- **Task Manager** – To Do, In Progress, Completed tabs with "Needs Review" tags, streak badge
- **Mood Analytics** – Weekly bar chart, insights, lifestyle factor tags
- **Profile** – User info, session booking, wallet, profile edit
- **Crisis Mode** – Breathing exercise, 988 lifeline link

## Tech Stack

- HTML5
- CSS3 (custom properties, flexbox, animations)
- No JavaScript (except where forms may use native behavior)
- No frameworks or build step

## Running Locally

1. Clone or download this repo
2. Serve the files with any static server, for example:

   ```bash
   # Python
   python -m http.server 8000

   # Node.js (npx)
   npx serve .
   ```

3. Open `http://localhost:8000` in your browser

Or open `index.html` directly in a browser (relative links will work for local use).

## Deploying to GitHub Pages

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set **Source** to "Deploy from a branch"
4. Choose `main` (or your default branch) and `/` as the root
5. Save; GitHub will publish the site at `https://<username>.github.io/<repo>/`

## Design System

- **Palette:** Serene Clarity – sage green (#E8F5E9), slate blue (#455A64)
- **Font:** Nunito (Google Fonts)
- **Style:** Soft corners (20px+ radii), accessible contrast

## License

MIT or as specified for your project.
