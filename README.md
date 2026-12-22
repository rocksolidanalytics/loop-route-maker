# loop-route-maker

A single web page that makes running routes of a chosen distance from a start point, using only the OpenStreetMap network of footpaths, tracks and streets. It uses no data about where other people run.

## Use

Open `index.html` in a normal browser (Chrome, Safari, Firefox). Then:

1. Set a start: **Use my location**, search a place, or click the map.
2. Enter a distance in km, pick **Loop** or **Out and back**, and optionally a direction.
3. Press **Make route**. Step through six different routes of that distance with the ‹ › arrows on the map (or the arrow keys).
4. **More like this** gives variations on the route you're looking at: same direction, different shapes and turns. **All new routes** starts over.
5. Each route shows its total climb and an elevation profile.
6. **Download GPX** for your watch or Strava. The file includes heights.

Switch between the street map and satellite imagery (Esri World Imagery) with the control at the top right.

## Install as an app

The page is a Progressive Web App, so it can sit on your home screen and open full screen like an app.

- **Android (Chrome):** open the page, then tap **Install** in the banner, or ⋮ → **Add to Home screen** / **Install app**.
- **iPhone (Safari):** tap **Share** → **Add to Home Screen**.

The app opens even without signal. Making a route still needs a connection, to download map data.

## How it works

- Downloads the paths and streets around the start from the Overpass API.
- Places two, three or four turning points on a circle through the start, routes between them (A* search), and rescales the circle until the route length matches the target.
- Routes that share more than 70% of their path with one already listed are dropped, so the options are genuinely different.
- Stretches already used cost more, so loops rarely double back; dead-end detours are cut out.
- "Paths and quiet streets" makes footpaths, tracks and residential streets cheaper than main roads. Motorways, private paths and paths with no foot access are left out.

- Elevation comes from the public Terrarium terrain tiles on AWS (open elevation data such as SRTM). Heights are sampled every 20 m, smoothed over about 100 m, and rises under 2 m are ignored, so treat the climb as an estimate: it can differ from what a watch records.

Map data © OpenStreetMap contributors. Check paths are open and safe before running them.
