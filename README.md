# SahiNahi

An Indian version of Rotten Tomatoes. **Sahi** means fresh (positive) and **Nahi** means rotten (negative). Every review is marked Sahi or Nahi, and a title's score is the percentage of Sahi reviews, shown separately for critics and audiences.

**Live site:** <!-- LIVE-URL --> (to be filled in at deploy time)

## Features

- **Homepage** with a spotlight title, Trending now rail, New releases rail, and a Certified Sahi hall.
- **24 seeded real titles** across Hindi, Tamil, Telugu, Malayalam, Kannada, Bengali and Marathi cinema, plus Hindi OTT series (Panchayat, Scam 1992, Paatal Lok).
- **Title pages** with generated poster art, cast, director, language, genre, release date, runtime, synopsis, critic consensus, and both scores: **Critic Sahi%** and **Audience Sahi%**, each with its review count.
- **Search and filters** by text (title, cast, director), language, genre and type (film or series), with five sort orders. Filter state lives in the URL hash, so views are shareable.
- **User accounts** (sign up, log in, log out, plus a one-click demo viewer). Signed-in users rate any title Sahi or Nahi with an optional short review; the audience score and count update instantly and persist in the browser.
- **Certified Sahi badge**, earned only while all three hold: critic Sahi% at least 90, audience Sahi% at least 85, and at least 15 critic reviews. Ten of the 24 seeded titles currently qualify; the badge is computed live, so it moves if ratings move.
- **Responsive** layout for mobile and desktop, keyboard focus states, and reduced-motion support.

## How scoring works

There are no star ratings. Each critic review and each audience rating is either Sahi or Nahi. Critic Sahi% is Sahi critic reviews divided by all critic reviews; audience Sahi% is the same over audience ratings, including yours once you rate. Percentages are always computed from the underlying review records, never hard-coded.

## Run locally

No build step and no dependencies. Either open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

The whole app is one static file, so any static host works. For GitHub Pages: push this folder to a public repository, then Settings, Pages, deploy from the `main` branch root. The site will be live at `https://<user>.github.io/<repo>/`.

## Tech and data notes

- Vanilla HTML, CSS and JavaScript in a single `index.html` (about 66 KB). Hash routing (`#/`, `#/browse`, `#/certified`, `#/title/<id>`).
- Poster art is generated inline as SVG per title (palette, motif, language accent bar). No copyrighted posters are hotlinked, so nothing can break or infringe.
- Title facts (cast, director, language, release date) are real. Seed reviews are sample data written for this demo with fictional critic personas and outlets, disclosed in the site footer; their Sahi/Nahi split roughly reflects each title's real-world reception.
- Accounts and ratings use `localStorage` only. Passwords are stored as a simple hash in the browser; this is a front-end demo, not a production auth system. A production version would move accounts, reviews and aggregation to a backend with moderation.
