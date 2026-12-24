# Sydney, live in 3D

An interactive 3D model of central Sydney, cut out as a floating 10 × 10 km block and drawn in the browser with three.js. It has real building footprints, sun and shadows for any date, cloud, wind and rain, stormwater runoff into the harbour, and moving cars, trains, ferries, planes and people.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: page, styles, shaders and code |
| `city-data.js` | Processed map data (about 6.8 MB) |

There is no build step. Keep both files in the same folder and open `index.html`, or serve the folder with any static host. An internet connection is needed for the libraries, which load from jsDelivr.

## Modes

- **Real time** follows Sydney's current clock and weather (Open-Meteo, refreshed every 15 minutes).
- **Simulate** lets you set the date, speed, time and weather.
- **Pause** freezes the scene. The camera still moves.

## Controls

Drag to orbit, scroll to zoom, and click the scene before using W A S D (Q and E for down and up). The bar at the bottom opens three panels, one at a time: **Adjust** (speed, date and weather, in Simulate only), **Camera** (pan, rotate, tilt and zoom buttons) and **Display** (detail level). Click the time at the top left for more conditions. The minimap at the top right moves the view when you click or drag it, and zooms when you scroll on it.

## Accuracy

- Footprints, streets and rail come from map data. The main towers are modelled individually from traced outlines, mostly at published heights; about ten heights are estimates. Facades are generated, not photographs.
- Ground heights and the shoreline come from NSW Spatial Services. Towers topped out but still being finished are shown complete.
- Runoff and harbour colour are a simplified, sped-up model. Do not use them for flood or water-quality decisions.

## Libraries

[three.js](https://threejs.org), [N8AO](https://github.com/N8python/n8ao) and [postprocessing](https://github.com/pmndrs/postprocessing).

## Data credits and licence

- Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), Open Database License (ODbL) 1.0
- Building footprints: Microsoft, ODbL 1.0
- Ground heights, shoreline, and aerials used to trace wharves and towers: © State of New South Wales (Spatial Services)
- Terrain beyond: Mapzen terrain tiles on AWS
- Processed tiles from [voidtype/sydrunner-world](https://github.com/voidtype/sydrunner-world)
- Weather: [Open-Meteo](https://open-meteo.com/)

`city-data.js` is a derived database and is available under the [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Keep the on-screen map credit if you reuse it.
