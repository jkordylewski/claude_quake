# claude_quake

A p5.js sketch that maps the past week's earthquakes worldwide, using live data from the
[USGS earthquake feed](https://earthquake.usgs.gov/earthquakes/feed/).

Each earthquake is a pulsing ring at its epicenter. **The ring's size shows the
magnitude**, and **its color shows the depth**: warm colors for shallow quakes, cool colors
for deep ones. Paint drips down the canvas from each epicenter. The globe drifts slowly
eastward, and faint continent outlines from
[Natural Earth](https://www.naturalearthdata.com/) fade in when you hover over the canvas.

## Running it

It needs no build step, only a local web server, because the sketch fetches its data at
load time:

```bash
npx serve .          # or: python3 -m http.server
```

Then open the page it serves. The data updates every time you reload.

## Controls

| Key | Action |
|---|---|
| Hover | Show the continent outlines |
| **R** | Record a 30-second 1080×1080 video of the canvas, without the cursor or page around it, and download it. Chrome saves WebM, browsers that support it save MP4. Keep the tab visible while it records. |

## Built with

- [p5.js](https://p5js.org/) 1.9, loaded from a CDN
- USGS `all_week` GeoJSON feed
- Natural Earth 110m land outlines
- `MediaRecorder` for the video capture
