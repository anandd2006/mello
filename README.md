# Mello

A simple Trello-style board app built with plain HTML, CSS and JavaScript. No frameworks, no build step.

## Features
- Create, edit and delete boards, lists and cards
- Drag and drop cards between lists
- Role switcher (UI-only permissions demo, not real access control)
- Auto-saves in your browser (localStorage)

## Run locally
Open `index.html` in a browser.

## Project structure
```
index.html      page layout
css/style.css   styling
js/app.js       app logic
```

## Deploy
Push to GitHub, import the repo on Vercel, and set Framework Preset to **Other**.

## Notes
- Data is stored per browser; clearing site data resets the app.
- Drag and drop works on desktop browsers, not on touch screens.
