# Our Travels

A spinning globe of the places we've been. Red pins are places we explored, blue
pins are airport layovers, and red string joins the stops of one trip. Click a
pin for the trip details and the photo album link.

## Adding a trip

Open `index.html` and find `const TRIPS = [` near the top of the script. Copy a
trip block, then fill in:

- `title`, `year`, `when`, `who`, `summary`
- `album`: the Google Photos share link
- `stops`: one entry per town, in travel order. Each stop takes a `name`, a
  `region`, `lat`/`lng` (right-click a spot in Google Maps to copy them) and a
  `kind`: `'visit'` for a red pin or `'layover'` for a blue one. Add `moment` to
  highlight something on that stop's card.

## Map data

`data/countries-50m.json` (world-atlas 2.0.2) and `data/states-10m.json`
(us-atlas 3.0.1) hold the borders. If the folder is missing, the page loads the
same files from jsDelivr instead.

## Hosting on GitHub Pages

Push this folder to a repo, then go to Settings → Pages and deploy from the
`main` branch, root folder. Opening `index.html` straight from disk won't load the
map data; use Pages or a local web server (`npx serve`).
