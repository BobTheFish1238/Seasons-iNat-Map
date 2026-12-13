# Seasons iNat Map

An interactive, single-page map that plays the seasons day by day — NOAA snow rasters and the USA National
Phenology Network's Spring Index, growing degree days, weather and satellite green-up maps, on their own or
together — and overlays [iNaturalist](https://www.inaturalist.org/) observations of any species you choose. Use it to
see how sightings line up with snowmelt and the arrival of spring — for example, spring king boletes
(*Boletus rex-veris*) fruiting along the retreating snow line as spring moves uphill — and, with sightings
from every year, when a species usually turns up.

Open `seasons-inat-map.html` in a browser. There is no build step, server or API key. (The old
`snow-inat-map.html` forwards to it, keeping any shared view in the link.)

## Features

- **A menu in four tabs:** *Sightings* (species, observations, dates & filters), *Layers* (snow, season layer,
  base map), *Analyze* (perimeters, elevation) and *Share*, with the *Maps / Sightings* switch above them.
  Fine-tuning controls sit under *More options*, and explanations open from the small **?** buttons. A dot
  on *Analyze* shows when an outline or band is on.
- **Show what you need:** *Maps + sightings*, *Maps only* (no observations are drawn, and none are
  downloaded if the page opens this way) or *Sightings only* (no snow or season maps).
- **Several species at once.** Search iNaturalist's taxonomy (species, genus, family…) by common or
  scientific name and add up to 8 to the list. Each gets its own colour (change it with the colour dot
  next to its name), and can be hidden or removed. The default is *Boletus rex-veris*, the spring king
  bolete. When a group and one of its members are both listed (say *Morchella* and *Morchella
  esculenta*), each sighting is drawn once, in the more specific one's colour. A key appears on the map
  when two or more species are visible, and the timeline's bars are stacked by species colour.
- **A snow layer and a season layer at the same time**, each with its own on/off choice and opacity. The
  season layer is drawn under snow, so the snow line stays visible.
- **11 snow rasters** from NOAA NOHRSC: snow depth, snow water equivalent (SWE), snow cover, snowpack
  density, average snowpack temperature, 24-hour SWE change, snowmelt, snowfall precipitation, non-snow
  precipitation, surface sublimation and blowing-snow sublimation.
- **Every layer in USA-NPN's request builder**, grouped in one menu with a one-line explanation of the
  chosen layer:
  - *Spring Index:* first leaf, first bloom and late bloom as they spread up to the current day; days
    early or late against the 30-year average; the 30-year average (2.5 km and 4 km), which also spreads as
    you play; and the return interval (how unusual a year was). Choose the plant model (the Spring Index, or
    lilac, Arnold Red or Zabelii honeysuckle alone) and the data (automatic, NCEP daily or yearly, PRISM
    yearly from 1981, BEST yearly from 1880).
  - *Growing degree days* (warmth built up since January 1) at base 32 °F and 50 °F, compared with the
    30-year average, and the 30-year average for each day of the year.
  - *Daily weather:* high and low temperature, precipitation.
  - *Satellite green-up and green-down* (MODIS, 2001–2017): typical date, year-to-year variation and trend,
    and season greenness. These are fixed maps.
  - *Pheno forecast:* buffelgrass green-up (Arizona).

  Alaska versions are used automatically when the map is centred on Alaska. When a layer has no map for the
  current day, the key on the map says why and what range it covers. Keys for NPN-styled layers are drawn as
  a horizontal colour bar from GeoServer's JSON legend (NPN's legend image, at full size, if that can't be
  read); touch or hold a colour in any key to read its value, and drag along the bar (your finger can leave the
  key) to read the others.
- **Suggested layers** are marked ★: for the spring king bolete, snow depth (the retreating snow line) with
  first bloom underneath (where spring has properly arrived).
- **Timeline playback.** Play, pause, step a day at a time, drag across the per-day histogram, or use
  the keyboard (<kbd>Space</kbd> plays/pauses, <kbd>←</kbd>/<kbd>→</kbd> step a day).
- **Time window.** Sightings within ±8 days of the current date are shown by default (adjustable
  0–30). Today's sightings are drawn larger, and others can fade with distance in time.
- **All years.** Set *Years* to *All years* and the page loads sightings from all years
  in the months of your date range, then matches them to the timeline by day of year: on Apr 15 you see what
  has been found around Apr 15 in any year, and the histogram shows when the species usually appears.
- **Always on.** Tick *Always on* (under *Years*) to show every loaded sighting regardless of the slider, as dots, or as iNaturalist's own
  *points*, *grid* or *heatmap* map tiles. The tiles have no download limit (they cover every matching
  sighting, not just the ones loaded), but cannot be clicked for details.
- **Custom colours:** pick from presets, or any colour from hue / saturation / lightness sliders or a hex
  code (built in, so it works the same on Android, iOS and desktop).
- **Filters:** date range with quick presets, quality grade (all / verifiable / research grade) and
  "only the area currently on the map" (on by default). The area loaded reaches 10% past the edges of
  the view; move outside it and a **Search this area** button appears.
- **Saved observations.** Finished loads are kept in your browser (IndexedDB), one per species, so adding
  a species fetches only that one, and repeating a search —
  or searching a smaller area inside one already loaded — does not go back to iNaturalist. Saved copies
  expire after 6 hours when the dates reach into the last 30 days and after 7 days for older ranges.
  **Refresh from iNaturalist** forces a fresh download and **Clear saved observations** deletes them.
- **Source links.** Each popup links to the observation on iNaturalist. The panel links to the same
  search on iNaturalist, to NOHRSC's National Snow Analysis for the current day, and to the full NOHRSC
  image (with legend) for the selected raster.
- **Shareable links.** *Copy link to this view* makes a link with the species and their colours, dates,
  current day, layers, filters, map view and what is shown, so it reopens exactly what you see. Opening
  such a link applies it, then the address bar is cleared. The address bar stays plain (no view in it),
  so bookmarks, home-screen icons and the browser's address suggestions open your last view, not an
  old one.
- **Perimeters.** Tick *Outline the sightings on the map* to draw a line around the outermost sightings
  of each species (its convex hull), in the species' colour. Turning it on hides obscured locations, whose
  ±20 km fuzz would stretch the outlines (they can be turned back on under *Observations*). It follows the slider, or outlines every
  sighting when *Always on* is ticked.
  - *Join sightings up to* sets the largest gap (0.5–400 km in 30 steps, or no limit; 30 km by default) between neighbouring sightings in
    one outline. Sightings further apart get separate outlines, one per cluster (single-linkage: a chain of
    sightings each within that distance of the next counts as one cluster), and a lone sighting shows as a
    small circle. The setting also applies to saved live outlines; a saved fixed outline keeps its clusters.
  - *Outline shape* runs from *Convex* (straight lines across gaps) through *Loose*, *Medium* (the default)
    and *Tight* to *Very tight*: tighter outlines bend inwards to follow the sightings, so a curving band of
    sightings gets a curving outline. Concave outlines use [concaveman](https://github.com/mapbox/concaveman),
    bundled into the page.
  - *Ignore small clusters* (5+ sightings by default) leaves out clusters with fewer than 2–20 sightings, so stray records don't add
    circles or stretch an outline.
  - *Save one per year* (with *Years → All years*) saves a live outline for each year, each in its own
    colour and lined up by date, so playing the timeline compares where the species turned up each year.
  - Saving and the list of saved outlines are in the collapsible *Saved outlines* box (closed at first;
    it remembers whether you left it open, and shows how many are saved).
  - *Save outline* keeps the shape you see now (dashed).
  - *Save live outline* keeps the sightings themselves (dotted), so the outline still changes with the
    slider after you switch the species off or remove it. It uses the current ±days window.
  - Saved perimeters are listed in the panel, where you can show or hide, rename, share or delete each one.
    They are kept in your browser. *Export all* downloads them as a GeoJSON file; *Share* opens the phone's
    share sheet where the browser supports it (otherwise it downloads). *Import…* reads those files back,
    and any other GeoJSON with polygons, lines or points. A fixed outline with several clusters is exported
    as a MultiPolygon, or a GeometryCollection when it includes lone sightings or two-sighting lines.
  - Outlines saved cut to the elevation band are exported as the cut shape, so other apps (QGIS, Google
    Earth, CalTopo, …) show the same area as the map. The edge is traced on the same terrain tiles the map
    draws (zoom 11, or 13 with high detail, coarser for very large outlines) with
    [d3-contour](https://github.com/d3/d3-contour), bundled into the page, and simplified. The uncut outline is kept
    in `properties.uncutOutline` and the band used in `cutRangeM` (metres), with the cut area in
    `cutAreaKm2`. Importing the file here restores the uncut outline with its cut turned on. If the band
    misses the outline completely, the geometry is an empty GeometryCollection.
- **Elevation** (its own panel section):
  - Obscured sightings are left out of everything to do with elevation: their elevations are never looked
    up, and they don't count towards the band, the chart, the latitude trend or an outline's cut range.
    Their place is off by up to ~20 km. They can still shape outlines when *Show obscured locations* is
    on. The elevations download leaves their `elevation_m` blank.
  - Each sighting's elevation is looked up once (Copernicus DEM, 90 m, via Open-Meteo, about 100 places a
    second) and saved in your browser. It shows in the sighting's popup.
  - *Elevation chart* (the mountain button on the timeline): the sightings' elevations over the
    timeline, with the median and middle 80% of the sightings within ±days of each day. Its days line up
    with the timeline below; tap or drag across it to move through the days. With *All years*, every year's sightings are placed on the same season.
  - *Elevation band on the map*: shades the terrain within the elevation range of the sightings shown
    (middle 80%, middle 50%, a middle percentage you choose, or all, plus a margin that starts at 0, or a custom range you type in), in each species' colour, so you can watch the band
    climb as the timeline plays. Terrain comes from AWS Terrain Tiles: *Standard* reads them at zoom 10
    (~150 m, faster), *High* at zoom 13 (~19 m).
  - *Sightings used*: the band is worked out from the sightings within ±days of the current day (the
    default, so it keeps moving with the slider even with *Always on*), or from every sighting on the map.
    The line under the options says exactly which range is in use and from how many sightings.
  - *Only sightings in one area* works the band and the chart out from the sightings in that area: the map
    view as it moves, or a fixed area (*Use this view*, drawn as a dashed box) that stays put while you move
    the map, so you can study one mountain range.
  - *Adjust for latitude*: the same stage of the season happens higher further south, which mixes regions
    together (e.g. California sightings sit far above Washington ones). This fits elevation = a + b·latitude
    + c·day-of-year to the loaded sightings and shows every elevation as if it were at the latitude of the
    map's centre (or the fixed area's), so the chart and band compare like with like; the band on the map
    tilts to match, sitting higher in the south. The fitted trend is shown (e.g. "about 650 ft higher per
    degree further south"). It needs 20+ sightings with elevations spread over more than 1° of latitude.
  - *Weight regions equally*: normally each sighting counts once, so a region with many sightings
    (e.g. California) decides most of the band, the chart's median and middle 80%, and the outline cuts.
    With this on, each degree of latitude carries the same total weight, however many sightings it has
    (weighted quantiles). It works best together with *Adjust for latitude*.
  - *Follow the elevation band* (Perimeters): cuts each outline to the terrain at the elevations of its
    own sightings (the share set by *Band covers*, plus the margin), so a ridge or valley between two
    groups of sightings is left out. Changing *Band covers* updates the outlines straight away.
    Saved outlines keep the elevation range the map is cutting with at that moment (with *Around the
    current day*, from the sightings around the slider's date, even with *Always on*), also in exported
    GeoJSON as `elevRanges`. Tick *Cut to the
    elevation band* before saving to save outlines cut; the mountain button on each saved outline turns its
    cut on or off (`cutToElevationBand` in exports). With a custom
    range, outlines are cut to that range instead.
  - Outline areas: the live outline's area is shown under the perimeter options, and saved outlines note
    theirs (km² and mi²).
- **Positional accuracy** (Dates & filters): only sightings whose recorded location accuracy is within 100 m
  by default. Set it with the slider (5 m to 5 km, or any at the end) or type any number of metres. Sightings with no accuracy recorded are kept unless you untick that.
  Uses iNaturalist's `acc_below_or_unknown` / `acc_below`; export files are filtered by their
  `positional_accuracy` column. A file without that column is not filtered by accuracy (a note says so).
- **Large datasets.** Load an iNaturalist export (`.zip` or `.csv`) when you need more than 20,000
  observations of a species.
- **Smooth zoom:** pinch and scroll zoom stop wherever you leave them, not only at whole zoom levels.
- **More map, less chrome:** compact timeline, zoom and scale tucked bottom-right above the timeline, map
  keys in the top-right corner, a small status pill at the top, panel sections that collapse (and stay the
  way you left them), and a panel you can hide on wide screens.
- Base maps: OpenStreetMap, topographic and satellite. Works on phones: the controls become a
  bottom sheet that you resize by dragging its handle (it stays at the height you leave it), and that closes
  when dragged to the bottom or when you tap the map. Follows the system light/dark theme. Display
  preferences are remembered in your browser, and opening the page without a link reopens your last view
  (species, dates, day, layers and map position). Panel sections start collapsed; the ones you open stay
  open. The default base map is OpenStreetMap.

## Data sources

### NOAA NOHRSC snow model

Rasters come from the NOHRSC National Snow Analyses georeferenced Google Earth tiles:

```
https://www.nohrsc.noaa.gov/snow_model/GE/<YYYYMMDD>/<product>/<product>_<YYYYMMDD>05_R<row>C<col>_us.png
```

Each tile is 4.2667° square on a 7 × 15 grid covering the lower 48 states (~1 km model grid, valid
05 UTC). The tiles are plain latitude/longitude images, while the map is Web Mercator, so each one is
redrawn row by row at its true latitude on a canvas. Stretched evenly instead, a pixel lands up to ~5 km
too far north in the middle of a tile. Only the tiles in view are requested, and the next two days are preloaded during playback.
Pixels with a zero value are transparent. The page does not store tiles itself: a past day's tiles never
change, and the browser's own HTTP cache already keeps the ones it has shown. The legend for each raster is on NOHRSC's full national
image, linked from the panel.

| Product code | Raster |
|---|---|
| `nsm_depth` | Snow depth |
| `nsm_swe` | Snow water equivalent |
| `nsm_sc` | Snow cover |
| `nsm_density` | Snowpack density |
| `nsm_ave_temp_24hr` | Average snowpack temperature |
| `nsm_swe_change_24hr` | SWE change, 24 h |
| `nsm_melt_24hr` | Snowmelt, 24 h |
| `ruc_snow_precip_24hr` | Snowfall precipitation, 24 h |
| `ruc_nonsnow_precip_24hr` | Non-snow precipitation, 24 h |
| `nsm_surface_sub_24hr` | Surface sublimation, 24 h |
| `nsm_blowing_snow_sub_24hr` | Blowing-snow sublimation, 24 h |

### USA-NPN phenology maps

Season layers come from the USA National Phenology Network's GeoServer WMS,
`https://geoserver.usanpn.org/geoserver/wms` — every layer listed in NPN's
[request builder](https://data.usanpn.org/geoserver-request-builder/). The page asks for one `GetMap` image per
day covering the view plus a 10% margin (EPSG:3857, at most 2048 px a side), preloads the next two days during
playback, and swaps each image in only once it has loaded, so playback does not flash blank. Up to 240 loaded
images are kept in memory, so going back over days already seen needs no new request; between visits the
browser's own HTTP cache applies.

The date ranges are those the server listed in December 2026; they are set at the top of the season-layer
code (`SIX_RANGE` and `SEASON`) and need updating when NPN publishes new years. Several current-year layers
have not been updated by NPN: the lilac and honeysuckle daily Spring Index maps end on 2025-07-06, the Alaska
daily maps on 2025-06-12, and the daily temperature maps in January 2026.

**Spring Index** (`si-x:`). `{plant}` is `average` (the Spring Index, the mean of the three plant models),
`lilac`, `arnoldred` or `zabelli`; `{ev}` is `leaf` or `bloom`.

| Layer | Data choice | Layers | Dates |
|---|---|---|---|
| First leaf / first bloom — date reached | NCEP daily | `{plant}_{ev}_ncep`, `TIME=YYYY-MM-DD` | 2026 (Spring Index), 2025 (single plants) |
| | NCEP yearly | `{plant}_{ev}_ncep_historic`, `TIME=YYYY` | 2016–2024 |
| | PRISM yearly | `{plant}_{ev}_prism` | 1981–2025 |
| | BEST yearly | `average_{ev}_best` (Spring Index only) | 1880–2021 |
| | Alaska | `{plant}_{ev}_ncep_alaska` (daily), `{plant}_{ev}_ncep_alaska_historic` (yearly) | 2017–2025 / 2017–2024 |
| Late bloom — date reached | | `six_late_bloom_prism` (daily) | 2026 |
| Days early or late | NCEP daily / NCEP yearly / PRISM yearly | `{ev}_anomaly`, `{ev}_anomaly_historic`, `{ev}_anomaly_prism` | 2026 / 2016–2024 / 1981–2024 |
| Late bloom — days early or late | | `six_late_bloom_anomaly_prism` (daily) | 2026 |
| 30-year average | | `30yr_avg_six_{ev}` (2.5 km), `30yr_avg_4k_{ev}` (4 km) | — |
| Return interval | | `{ev}_return_interval` (NPN's own style and legend) | 2020–2025; other years show the nearest year, with a note |

*Automatic* uses the NCEP daily map when there is one for the date, then PRISM yearly, NCEP yearly, and BEST
before 1981 (Alaska: NCEP daily, then NCEP yearly). Test and provisional layers on the server (such as
`late_bloom_2025` or `average_leaf_prism_2015`) are left out.

The date-reached layers hold the day of year each place reached the index. The page draws them with its own
style, sent as `SLD_BODY`: half-month colour bins, transparent after the current day. That turns each single-year
map into a day-by-day spread and gives every year one key. Anomalies are that year's date minus the 30-year
average, so negative is early; they are drawn orange for early and purple for late, as on NPN's own maps. If the
server refuses `SLD_BODY`, the page switches to NPN's own styles and legend images (single-year maps are then
not cut at the current day).

**Other layers** use NPN's own styles, with NPN's legend image in the map key.

| Menu entry | Layer | Dates |
|---|---|---|
| Growing degree days, base 32 °F / 50 °F | `gdd:agdd`, `gdd:agdd_50f` (Alaska: `gdd:agdd_alaska`, `gdd:agdd_alaska_50f`) | 2016 to yesterday (Alaska 2017 – 2026-01-10) |
| … vs average | `gdd:agdd_anomaly`, `gdd:agdd_anomaly_50f` | 2016 to yesterday |
| … 30-year average | `gdd:30yr_avg_agdd`, `gdd:30yr_avg_agdd_50f`, with `ELEVATION` = day of year | — |
| High / low temperature | `climate:tmax`, `climate:tmin` (Alaska: `climate:tmax_alaska`, `climate:tmin_alaska`) | 2015 – Jan 2026 (Alaska from 2017) |
| Precipitation | `climate:prism_ppt` | 2018-01-01 – 2025-09-30 |
| Green-up / green-down date: median, variation, trend | `inca:midgup_{median,mad,tsslope}_nad83_02deg`, `inca:midgdown_…` | 2001–2017, fixed |
| Season greenness: median, variation, trend | `inca:EVIarea_Median_NAD83_02deg`, `inca:eviarea_mad_nad83_02deg`, `inca:eviarea_tsslope_nad83_02deg` | 2001–2017, fixed |
| Buffelgrass green-up (Arizona) | `precipitation:buffelgrass_prism` | 2019 – 2025 |

### iNaturalist API

Observations are read from `https://api.inaturalist.org/v1/observations`, and species search uses
`/v1/taxa/autocomplete`. The client follows iNaturalist's
[API recommended practices](https://www.inaturalist.org/pages/api+recommended+practices):

- **Rate limit:** requests go through a single queue, one at a time and at most one per second, with
  exponential back-off on HTTP 429 and 5xx responses.
- **Fewer, larger requests:** `per_page=200`, the maximum.
- **No deep paging:** results are sorted with `order_by=id&order=asc` and paged with `id_above` (the
  method iNaturalist recommends for going past 10,000 results), and loading stops at 20,000 observations per
  species (100 requests). For more, use *Always on → iNaturalist points* to see them, or an iNaturalist
  export to load them.
- **Map tiles for big views:** *iNaturalist points / grid / heatmap* use `/v1/points`, `/v1/grid` and
  `/v1/heatmap` tiles with the same filters, one tile layer per species in its colour.
- **Elevation:** `https://api.open-meteo.com/v1/elevation` with up to 100 coordinates per request, about
  one request a second; results saved in IndexedDB (`seasonsinatmap-elev`). If it can't be reached, the
  page samples the terrain tiles instead. Terrain tiles: `https://s3.amazonaws.com/elevation-tiles-prod/terrarium/{z}/{x}/{y}.png`,
  decoded in the browser (height = R×256 + G + B/256 − 32768 m).
- **All years:** the *All years* option sends `month=` (the months the date range covers) instead of
  `d1`/`d2`; those results are saved for 24 hours.
- **No repeat requests:** completed result sets are saved in the browser with an expiry (see
  *Saved observations*), individual responses are cached for the session; species search is debounced and drops
  superseded queries before they are sent; the default species' id is taken from the first page of
  results instead of an extra lookup.
- **Smaller queries:** an optional map-area filter (`swlat`/`swlng`/`nelat`/`nelng`) and quality
  filters reduce how much is fetched.
- **Attribution:** popups show the observer and the photo's license/attribution, and link back to the
  observation.

Browsers do not allow web pages to set a custom `User-Agent` header, so the app cannot send one; the
browser's normal `Referer` identifies the page instead. No sign-in or token is needed because only
public data is read.

Locations that iNaturalist obscures (threatened taxa or observer privacy) are only accurate to roughly
20 km. They are drawn as hollow dots and can be hidden.

## Loading an iNaturalist export

1. Sign in at inaturalist.org (exports need an account).
2. Open the export page from **Need more than 20,000 observations?** in the panel — it opens with your
   species and dates filled in.
3. Tick these columns: `id`, `observed_on`, `latitude`, `longitude`, `positional_accuracy`,
   `quality_grade`, `coordinates_obscured`, `url`, `image_url`, `place_guess`, `scientific_name`,
   `common_name`, `user_login`. Only the first four are required. Without `positional_accuracy` or
   `quality_grade`, the file is not filtered by accuracy or quality. With them, changing *Accuracy* or
   *Quality* re-filters the file straight away. Without `coordinates_obscured`, obscured sightings can't
   be told apart. The rest fill in the popups.
4. Download the `.zip` when it is ready and choose it with **Open export file** (under the species list). The file is added to
   the species list as its own entry with its own colour, and the date range switches to the dates in
   the file.

### Imported files are kept

Every export file you open is saved in this browser (IndexedDB), along with its colour. Files that
were in the species list come back when you reopen the page. Removing a file from the species list
doesn't delete it: it stays in **Imported files** (under the species list), where **Add** puts it back.
**Delete** (tap twice) removes the saved copy for good. Opening the same file again replaces its saved
copy. *Clear saved observations* doesn't touch imported files. If the browser refuses to store a file
(storage full or blocked), a note says so and the file lasts only until the page is closed.

### Sightings with elevations

**Download sightings with elevations (.csv)** (under the species list, next to *Open export file*) saves the loaded sightings (all species) with an
`elevation_m` column, using iNaturalist's column names (`id`, `observed_on`, `latitude`, `longitude`,
`positional_accuracy`, `quality_grade`, …). It looks up any missing elevations first. Open it in a spreadsheet, or load it
back with **Open export file**, for example on another device. The elevations are read from the file, so
none need looking up again. An `elevation` column also works.

## Running locally

Open the HTML file directly, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000/seasons-inat-map.html
```

Leaflet 1.9.4 and JSZip 3.10.1 load from cdnjs. Base map tiles come from OpenTopoMap,
OpenStreetMap and Esri.

## Credits

- Snow data: [NOAA National Operational Hydrologic Remote Sensing Center (NOHRSC)](https://www.nohrsc.noaa.gov/)
- Elevation: [Copernicus DEM GLO-90](https://doi.org/10.5270/ESA-c5d3d65) via [Open-Meteo](https://open-meteo.com/), and [AWS Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) (Mapzen)
- Spring Index, growing degree days, weather and green-up maps: [USA National Phenology Network](https://www.usanpn.org/data/maps) (USA-NPN)
- Observations: [iNaturalist](https://www.inaturalist.org/) and its contributors; photos remain under
  their owners' licenses
- Mapping: [Leaflet](https://leafletjs.com/)

## License

MIT — see [LICENSE](LICENSE).
