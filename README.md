# Wedding Invitation Site
Pastel (peach / cream / mint), bilingual (EN + Malayalam). Plain HTML/CSS/JS, no build step.

## Files
- index.html: names, date, countdown
- story.html: vine timeline (6 moments; add or remove `<article class="moment">` blocks freely)
- events.html: 4 event cards with Google Maps buttons
- gallery.html: photo grid + lightbox
- css/style.css, js/main.js
- assets/photos/: story1-6.jpg, gallery1-8.jpg (missing photos just show the pastel placeholder)
- assets/music.mp3: add your own song (plays only after the guest taps Music)

## Edit checklist
1. Names + date in index.html (and `data-date` on #countdown)
2. Moment dates/text in story.html
3. Event details + the VENUE+NAME+CITY part of each Maps link in events.html
4. Drop photos and music into assets/

## Run locally
`python3 -m http.server 8000` then open http://localhost:8000

## Deploy (GitHub Pages)
Repo Settings > Pages > Deploy from branch > main > / (root)
