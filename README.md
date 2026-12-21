# loop-route-maker

A single web page that makes running routes of a chosen distance from a start point, using only the OpenStreetMap network of footpaths, tracks and streets. It uses no data about where other people run.

## Use

Open `index.html` in a normal browser (Chrome, Safari, Firefox). Then:

1. Set a start: **Use my location**, search a place, or click the map.
2. Enter a distance in km, pick **Loop** or **Out and back**, and optionally a direction.
3. Press **Make route**. Pick from six options, then **Download GPX** for your watch or Strava.

## How it works

- Downloads the paths and streets around the start from the Overpass API.
- Places turning points on a circle through the start, routes between them (A* search), and rescales the circle until the route length matches the target.
- Stretches already used cost more, so loops rarely double back; dead-end detours are cut out.
- "Paths and quiet streets" makes footpaths, tracks and residential streets cheaper than main roads. Motorways, private paths and paths with no foot access are left out.

Map data © OpenStreetMap contributors. Check paths are open and safe before running them.
