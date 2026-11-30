# The queue off Los Angeles and Long Beach, September 2021

The 151 cargo ships and tankers that slowed off San Pedro Bay between 1 and 15 September 2021, from ship tracking
(AIS), each followed to the harbour. 51 waited more than a week before they entered it. The longest wait was 20 days.

![The funnel: a timeline of ships under the map, each thread rising over the sea into one rope that pours into a glass off the coast, its level the ships waiting, then out through Queens Gate to a histogram of days waited](visuals/hero_16x9.jpg)

Made in [Plotlay](https://www.getplotlay.com)'s Analysis as a funnel chart: a bar for each ship on the day it first
slowed off the coast, as tall as the ship is long. Its thread, coloured by the days it waited, runs along the way in
and pours into a glass off the coast, where it stays as a thin layer until the ship entered the harbour. The glass's
level is the ships waiting: 53 as the last ship arrived, 54 at most. Each ship that got in leaves by the spout through
Queens Gate, 530 m wide, and drops into a histogram of days waited by the port. The coast, places and way in are to
scale; the bundle and the glass are schematic.

Showcase: https://www.getplotlay.com/showcase/la-ship-queue/
Open the example: https://app.plotlay.io/?example=la-ship-queue

## Numbers

| | |
|---|---|
| Ships (first slowed 1 to 15 Sep 2021) | 151: 117 container or cargo ships, 34 tankers |
| Waited more than a week | 51 |
| Waited more than two weeks | 17 |
| Came straight in | 35 |
| Median wait | 2.65 days (2.84 for the 140 with a length) |
| One in ten waited | 14.2 days or more |
| Longest wait | 20.02 days |
| Ships with a length on record | 140, 36,594 m in all, median 260 m |
| Through Queens Gate / Angels Gate / not known | 85 / 58 / 8 |

## Files

- `data/ships.csv`: one row per ship. `First slowed` (first fix under 3 knots outside the breakwater, local time),
  `Entered the harbour`, `Days waiting`, `Length m` (AIS length overall), `Type`, `Draft m` (as reported), `Gate`,
  `Port` (by longitude, coarse), `Waited at lon` / `Waited at lat` (the median stopped position outside).
- `data/way-in.geojson`: the median track (160 km, lng-lat) from the open sea to a Long Beach berth through Queens
  Gate, the median waiting position, and the two gates with their widths. The picture uses its last 50 km, from the open sea south-west of Palos Verdes.
- `data/funnel-records.csv`: the records as the funnel drew them, with each line's colour.
- `visuals/`: the funnel at 16:9 (PNG and SVG) and 1:1, and the ring chart.
- `METHOD.md`: how the visits, waits, gates and way in were worked out, the checks against reports at the time,
  and the caveats.

## Read it carefully

- A wait is time under 3 knots outside the breakwater. AIS here is from shore receivers, so ships far out can drop
  out of the data, and a gap of over 12 hours ends a waiting run.
- AIS does not tell container ships from other cargo ships.
- 11 ships have no length: they are in the counts but not in the bars and threads.

## Sources and licences

Ship positions: Nationwide Automatic Identification System 2021, U.S. Coast Guard Navigation Center, Bureau of Ocean
Energy Management, NOAA Office for Coastal Management (MarineCadastre.gov; metadata: NOAA InPort item 65082). A U.S.
federal government product. Vessel names and identifiers are not included.

Gate widths and the breakwater line: © OpenStreetMap contributors, ODbL 1.0. Base map in the pictures: © OpenStreetMap
contributors (ODbL), Protomaps.

The files here are offered under CC BY 4.0 (credit Plotlay and the sources above), except where the sources' own
terms apply.
