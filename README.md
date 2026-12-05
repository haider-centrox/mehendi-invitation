# Haider & Areeba · Mehndi Invitation

A single-page digital invitation for the Mehndi on **Friday, 8 January 2027, 7:00 PM**.

Live: https://areeba-mehendi-invitation.netlify.app

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole invitation (HTML, CSS and JS in one file) |
| `song.mp3` | Background music (first 20 s trimmed), starts when the guest taps the seal |
| `photo1.jpg`, `photo2.jpg`, `photo3.jpg` | Photos in the "Mehndi Moments" slider |
| `thumb.jpg` | 1200×630 link preview shown on WhatsApp and other apps |
| `netlify.toml` | Netlify settings: no build step, publish the repo root |

## Editing the details

Open `index.html` and find the `CONFIG` block near the top of the script
(search for `EDIT YOUR DETAILS HERE`). Names, date and time, venue, map link,
timeline, WhatsApp number, music and volume are all set there.

Sections whose `CONFIG` value is left empty (dress code, transport,
accommodation, gifts, other functions) are hidden automatically.

## Deploying

The `main` branch is linked to the Netlify site `areeba-mehendi-invitation`.
Every push to `main` deploys to production automatically.
