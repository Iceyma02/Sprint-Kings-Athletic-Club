# Sprint Kings Athletics Club website

Cinematic one-page site for Sprint Kings Athletics Club (Harare and Marondera, Zimbabwe).

**Intro:** SPRINT KINGS zooms through the screen Netflix-style, a sprinter runs across, the black curtains split open and the site appears. Visitors can skip it.
**Sections:** Home, The club (mission), Training (4 pillars), 2027 pre-season (fee, dates, coaches), Gallery, Join (contacts).

## Run it
No build step. Open `index.html` in a browser, or run `python3 -m http.server` in this folder and visit http://localhost:8000.

## Where to put the club photos
All photos go in `assets/photos/`. Each folder has a `PUT_PHOTOS_HERE.txt` listing the exact filenames the site loads. Until a photo exists, the site shows a placeholder tile. Name the file exactly and it appears automatically.

| Folder | Filenames | Shows up in |
|---|---|---|
| `assets/photos/team/` | `team-hero.jpg`, `team-x.jpg`, `youth-squad.jpg` | The club section, gallery |
| `assets/photos/track/` | `track-1.jpg` | Gallery |
| `assets/photos/gym/` | `gym-1.jpg` | Gallery |
| `assets/photos/spikes/` | `spikes-1.jpg` | Gallery (spikes, kit, equipment) |
| `assets/photos/events/` | `race-day.jpg`, `podium.jpg` | Gallery |
| `assets/photos/coaches/` | `coaches-1.jpg` | Gallery |

Tips: use `.jpg`, keep each under 500 KB (squoosh.app), and shoot square or portrait for the team and gym shots. To add more gallery tiles, copy one `<div class="ph rv">` line in the `#gallery` section of `index.html` and change the file name and label.

## Edit the content
Everything is in `index.html`. Fee, dates and phone numbers are in the `#season` and `#contact` sections. Brand colours are the CSS variables at the top (`--g` is the Sprint Kings green).

## Deploy
Import the repo into Vercel or Netlify (no settings needed), or enable GitHub Pages on the `main` branch.

## Contact
sprintkingsathletics@gmail.com, Instagram @sprint_k.ings
