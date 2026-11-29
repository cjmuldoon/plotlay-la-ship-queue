# Ship queue at Los Angeles and Long Beach, September 2021: sources and method

## Datasets

1. **Nationwide Automatic Identification System 2021** (MarineCadastre.gov daily AIS point files),
   NOAA Office for Coastal Management, BOEM, US Coast Guard Navigation Center.
   Files: https://coast.noaa.gov/htdata/CMSP/AISDataHandler/2021/AIS_2021_MM_DD.zip, 45 days,
   29 Aug to 12 Oct 2021 (about 316 MB zipped each; filtered on the fly, raw zips deleted).
   Metadata: NOAA InPort item 65082, https://www.fisheries.noaa.gov/inport/item/65082
2. **OpenStreetMap** breakwater and coastline ways (Overpass API, 29 Nov 2026): gate widths, the breakwater
   line, and the berth test (coastline within 250 m).

## Licence and credit

InPort 65082 states: Data Access Constraints "None"; Data Use Constraints "For coastal and ocean planning";
Distribution liability: https://www.marinecadastre.gov/about/disclaimer.html. No licence is listed. It is a
US federal government product, so public domain in the US (17 U.S.C. 105) is the usual reading; the record
itself does not use the words "public domain". "For coastal and ocean planning" reads as the intended use, not a
licence condition, but note it. Credit line given by the record:

> AIS data: U.S. Coast Guard Navigation Center, Bureau of Ocean Energy Management, NOAA Office for Coastal
> Management (MarineCadastre.gov). Breakwaters: © OpenStreetMap contributors (ODbL).

## Processing

1. Filter: stream each day; keep VesselType 70 to 89 (cargo and tankers) inside lon -119.60 to
   -117.40, lat 32.70 to 34.10; one fix per vessel per 5 minutes; vessel name, IMO and call sign dropped.
2. Gates: Angels Gate 640 m (San Pedro Breakwater way 1312790328 to Middle Breakwater 4883616),
   Queens Gate 530 m (Middle Breakwater to Long Beach Breakwater 4883682): shortest distance between the ways,
   sampled every 3 m. The three breakwaters make the inside/outside line.
3. Visits: drop position glitches (a fix over 35 kn from the last kept fix, 13,668 dropped) and
   ships under 80 m. A **berth** is a fix under 0.5 kn inside the breakwater within 250 m of the coastline.
   For each berth arrival: **entered** = breakwater crossing (midpoint of the fixes either side; gate =
   nearest gate within 2.5 km, else "other"), or for the 16 ships that anchored inside the breakwater first,
   the last stopped fix there. **arrived** = first fix under 3 kn in the approach run (in the box, outside the
   breakwater, no gap over 12 h); none means it came straight in (wait 0). Dropped: shifts between berths,
   AIS gaps over 3 h at the crossing, and approach runs starting in the first 3 h of the data.
   **Arrivals 1 to 15 Sep 2021 only (local time)**: that leaves at least 27 days to 12 Oct to see them berth.
   Ships that first slowed between 30 Aug and 19 Sep and were still waiting outside on 12 Oct: 6 (left out;
   possibly not bound for a berth).
   **Size** = AIS length overall in metres (median of reports; no DWT in the data). `draft_m` is given too
   (as reported, so it reflects loading). `port` = Long Beach east of lon -118.235, else Los Angeles
   (coarse). Ships are numbered V001 to V151 in arrival order; vessel identifiers are not published.
4. Way in: open sea leg from the dominant arrival sector (west-north-west, through the Santa Barbara
   Channel; 16,371 of 19,755 fixes), median per 4 km from the waiting centre; approach leg to Queens Gate,
   median per 1 km; both smoothed with backtracking vertices removed. Harbour leg = the real track closest to
   the point-wise median of 65 Queens Gate visits to Long Beach berths. 70 points, 160 km.
   `spread` = median waiting position of the 100 ships that waited outside (-118.158, 33.628, 10.8 km south
   of Queens Gate). `narrowest` = Queens Gate (530 m, 85 visits); Angels Gate as role `gate` (640 m, 58 visits).

## Headline numbers (151 visits arriving 1 to 15 Sep 2021)

- 117 container or cargo ships, 34 tankers; Long Beach 76, Los Angeles 75.
- 116 waited (over 2 h), 35 came straight in.
- Wait: median 2.65 days, 90th percentile 14.2 days, longest 20.02 days.
- Cargo ships of 250 m or more (a stand-in for container ships, which AIS type 70 does not separate):
  69 visits, mean wait 7.98 days; the 58 that waited, mean 9.49 days.
- Total size: 36,594 m of ship length (140 visits with a length); median ship 260 m.

## Sanity check against reports at the time

- Bloomberg, 17 Sep 2021 (https://www.bloomberg.com/news/articles/2021-09-17/this-port-logjam-has-enough-containers-to-cross-half-the-u-s),
  citing Port of Los Angeles data: average wait 8.7 days, against 6.2 in mid-August (figures as given in search
  summaries; the articles are paywalled and were not read in full);
  Bloomberg, 11 Sep 2021: "wait exceeds eight days"
  (https://www.bloomberg.com/news/articles/2021-09-11/los-angeles-port-logjam-tops-50-ships-wait-exceeds-eight-days).
  Our 7.98 to 9.49 days for large cargo ships matches.
- S&P Global, 15 Sep 2021: a record 60 container ships waiting
  (https://www.spglobal.com/commodity-insights/en/news-research/latest-news/shipping/091521-container-ship-queue-at-los-angeleslong-beach-grows-to-record-60-vessels).
  In this data, on 15 Sep 2021, 68 cargo ships of 150 m or more had a fix under 1 kn outside the breakwater
  (this includes non-container cargo ships).
- The overall median (2.65 days) is lower because tankers, car carriers and bulk ships did not queue like
  container ships.

## Caveats

- MarineCadastre 2021 is terrestrial AIS (US Coast Guard receivers). Coverage fades tens of km offshore, so
  ships waiting far out can drop out; AIS gaps over 12 h end the approach run and can shorten a wait.
- Fixes are thinned to 5 minutes here, so times are good to a few minutes.
- "Waiting" means under 3 kn anywhere in the box outside the breakwater, drift areas included.
- 8 visits have gate "other" (an hour-long gap at the crossing).
- Times are America/Los_Angeles (PDT, -07:00).
