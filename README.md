# Wedding Invitation Site
Pastel (peach / cream / mint), bilingual (EN + Malayalam). Plain HTML/CSS/JS, no build step.

## Pages
- index.html: hero (bride/groom photos), Celebrations (pre-wedding, Muhurtham, receptions), venue map links, countdown at the bottom
- story.html: vine timeline (add or remove `<article class="moment">` blocks freely)
- gallery.html: sections in order: first meeting, photoshoot, engagement, then event sections (pre-wedding, wedding, reception) filled after each event

## Photos (assets/photos/)
bride.jpg, groom.jpg, story1-6.jpg, meeting1-4.jpg, shoot1-6.jpg, engagement1-3.jpg
Missing photos show a pastel placeholder. To fill an event section later, replace its `.soon` div with `<figure class="pol">` blocks (copy from another section).

## Edit checklist
1. Names + date in index.html (and `data-date` on #countdown, set to the Muhurtham time)
2. Event dates, times, venues, Muhurtham time (index.html), and the VENUE+NAME+CITY part of each Maps link
3. Story moments in story.html
4. Music: assets/music.mp3 (plays only after the guest taps Music)
5. Side designs in the hero: replace the two `.side` SVGs in index.html

## Deploy (GitHub Pages)
Repo Settings > Pages > Deploy from branch > main > / (root)
