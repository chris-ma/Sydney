# Sydney, live in 3D

An interactive 3D model of central Sydney, cut out as a floating 10 × 10 km block and drawn in the browser with three.js. It has real building footprints, sun and shadows for any date, cloud, wind and rain, stormwater runoff into the harbour, and moving cars, trains, ferries, planes and people.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole app: page, styles, shaders and code |
| `city-data.js` | Processed map data (about 6 MB) |
| `roads-data.js` | Connected road, junction and footpath network (about 2.2 MB) |
| `people-data.js` | Body shapes for the pedestrians (about 1.3 MB) |

There is no build step. Keep all four files in the same folder and open `index.html`, or serve the folder with any static host. An internet connection is needed for the libraries, which load from jsDelivr.

## Modes

- **Real time** follows Sydney's current clock and weather (Open-Meteo, refreshed every 15 minutes).
- **Simulate** lets you set the date, speed, time and weather.
- **Pause** freezes the scene. The camera still moves.

## Controls

Navigation works like an online map.

| Action | Mouse or keyboard | Touch |
|---|---|---|
| Move | Drag, or arrow keys | One finger |
| Zoom to a point | Scroll or double-click | Pinch or double-tap |
| Turn and tilt | Right-drag, Ctrl + drag, or Shift + arrow keys | Twist, or slide two fingers up or down |
| Face north | Compass button, or `N` | Compass button |
| Switch 2D/3D | 2D/3D button, or `O` | 2D/3D button |
| See a landmark's name | Hover over it | Tap it |
| Ride a train | Click a train; drag to look around, `Esc` to get off | Tap a train |

The bar at the bottom opens two panels, one at a time: **Adjust** (speed, date and weather, in Simulate only) and **Display** (detail level, minimap, and a button back to Circular Quay). Click the time at the top left for more conditions. The minimap at the top right moves the view when you click or drag it, and zooms when you scroll on it.

## Accuracy

- Footprints, streets and rail come from map data. The main towers are modelled individually from traced outlines, mostly at published heights; about ten heights are estimates. Facades are generated, not photographs.
- The Opera House, Harbour Bridge approaches, Luna Park and Kirribilli Point are modelled individually from aerials and photographs. Fine details and some heights are estimates. Luna Park's entrance face and signs are left out.
- Queen Victoria Building, Town Hall, Strand Arcade, Dymocks, the convention centre, aquarium and Taronga Zoo sit on mapped or traced outlines; their facades and details are modelled by eye. Traffic light positions are partly inferred, and tunnels are entrances only.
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
- People: body shapes from the [MakeHuman](https://github.com/makehumancommunity/makehuman) base mesh and targets, CC0 1.0. Clothes, hair and face paint were made for this project
- Weather: [Open-Meteo](https://open-meteo.com/)

`city-data.js` and `roads-data.js` are derived databases and are available under the [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/). Keep the on-screen map credit if you reuse it.
