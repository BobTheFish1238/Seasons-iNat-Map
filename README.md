# Seasons iNat Map

An interactive, single-page map that plays snowpack and spring arrival day by day — NOAA snow rasters and
the USA National Phenology Network's Spring Index, on their own or together — and overlays
[iNaturalist](https://www.inaturalist.org/) observations of any species you choose. Use it to see how
sightings line up with snowmelt and with the arrival of spring — for example, spring king boletes
(*Boletus rex-veris*) fruiting along the retreating snow line as spring warmth moves uphill.

Open `snow-inat-map.html` in a browser. There is no build step, server or API key. (The file keeps its
original name so existing links keep working.)

## Features

- **Show what you need:** *Maps + sightings*, *Maps only* (no observations are drawn, and none are
  downloaded if the page opens this way) or *Sightings only* (no snow or spring maps).
- **Several species at once.** Search iNaturalist's taxonomy (species, genus, family…) by common or
  scientific name and add up to 8 to the list. Each gets its own colour (change it with the colour dot
  next to its name), and can be hidden or removed. The default is *Boletus rex-veris*, the spring king
  bolete. When a group and one of its members are both listed (say *Morchella* and *Morchella
  esculenta*), each sighting is drawn once, in the more specific one's colour. A key appears on the map
  when two or more species are visible, and the timeline's bars are stacked by species colour.
- **Snow and spring layers at the same time**, each with its own on/off choice and opacity. Spring is
  drawn under snow, so the snow line stays visible.
- **11 snow rasters** from NOAA NOHRSC: snow depth, snow water equivalent (SWE), snow cover, snowpack
  density, average snowpack temperature, 24-hour SWE change, snowmelt, snowfall precipitation, non-snow
  precipitation, surface sublimation and blowing-snow sublimation.
- **Every Spring Index layer** from USA-NPN: first leaf, first bloom and late bloom as they spread up to the
  current day; days early or late against the 30-year average; the 30-year average itself; and the return
  interval (how unusual a year was). Choose the plant model (the Spring Index, or lilac, Arnold Red or
  Zabelii honeysuckle alone) and the data (best for each date, NCEP daily or yearly, PRISM yearly from 1981,
  BEST yearly from 1880). Alaska maps are used when the map is centred on Alaska. Press play to watch spring
  move north and uphill.
- **Suggested layers** are marked ★: for the spring king bolete, snow depth (the retreating snow line) with
  first leaf underneath (where spring warmth has arrived).
- **Timeline playback.** Play, pause, step a day at a time, drag across the per-day histogram, or use
  the keyboard (<kbd>Space</kbd> plays/pauses, <kbd>←</kbd>/<kbd>→</kbd> step a day).
- **Time window.** Sightings within ±8 days of the current date are shown by default (adjustable
  0–30). Today's sightings are drawn larger, and others can fade with distance in time.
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
- **Shareable links.** The address bar keeps the species and their colours, dates, current day, raster, quality filter and
  map view and what is shown, so *Copy link to this view* reopens exactly what you see.
- **Large datasets.** Load an iNaturalist export (`.zip` or `.csv`) when you need more than 10,000
  observations.
- **More map, less chrome:** compact timeline, zoom and scale tucked bottom-right above the timeline, map
  keys in the top-right corner, a small status pill at the top, and a panel you can hide on wide screens.
- Base maps: topographic, OpenStreetMap, satellite, light and dark. Works on phones (the controls
  become a bottom sheet you can drag down by its handle or close by tapping the map) and follows the
  system light/dark theme. Display preferences are remembered
  in your browser.

## Data sources

### NOAA NOHRSC snow model

Rasters come from the NOHRSC National Snow Analyses georeferenced Google Earth tiles:

```
https://www.nohrsc.noaa.gov/snow_model/GE/<YYYYMMDD>/<product>/<product>_<YYYYMMDD>05_R<row>C<col>_us.png
```

Each tile is 4.2667° square on a 7 × 15 grid covering the lower 48 states (~1 km model grid, valid
05 UTC). Only the tiles in view are requested, and the next two days are preloaded during playback.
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

### USA-NPN Spring Index

Spring Index (SI-x) maps come from the USA National Phenology Network's GeoServer WMS,
`https://geoserver.usanpn.org/geoserver/wms` (see NPN's
[request builder](https://data.usanpn.org/geoserver-request-builder/)). The page asks for one `GetMap` image per
day covering the view plus a 10% margin (EPSG:3857, at most 2048 px a side), preloads the next two days during
playback, and swaps each image in only once it has loaded, so playback does not flash blank.

`{plant}` is `average` (the Spring Index, the mean of the three plant models), `lilac`, `arnoldred` or `zabelli`;
`{ev}` is `leaf` or `bloom`. Year ranges are worked out from today's date.

| Layer | Data choice | Layers (`si-x:` workspace) | Dates |
|---|---|---|---|
| First leaf / first bloom — date reached | NCEP daily | `{plant}_{ev}_ncep`, `TIME=YYYY-MM-DD` | this year |
| | NCEP yearly | `{plant}_{ev}_ncep_historic`, `TIME=YYYY` | 2016 to two years ago |
| | PRISM yearly | `{plant}_{ev}_prism` | 1981 to last year |
| | BEST yearly | `average_{ev}_best` (Spring Index only) | 1880–2021 |
| | Alaska | `{plant}_{ev}_ncep_alaska` (daily), `{plant}_{ev}_ncep_alaska_historic` (yearly) | from 2017 |
| Late bloom — date reached | | `six_late_bloom_prism` (daily) | this year |
| Days early or late | NCEP daily / NCEP yearly / PRISM yearly | `{ev}_anomaly`, `{ev}_anomaly_historic`, `{ev}_anomaly_prism` | this year / 2016– / 1981– (to two years ago) |
| Late bloom — days early or late | | `six_late_bloom_anomaly_prism` (daily) | this year |
| 30-year average | | `30yr_avg_six_{ev}` | — |
| Return interval | | `{ev}_return_interval` (yearly, NPN's own style and legend) | 2020 to last year |

*Best for each date* uses NCEP daily for this year, PRISM yearly for 1981 to last year and BEST before 1981
(Alaska: NCEP daily). Test and provisional layers on the server (such as `late_bloom_2025` or
`average_leaf_prism_2015`) are left out.

The date-reached layers hold the day of year each place reached the index. The page draws them with its own
style, sent as `SLD_BODY`: half-month colour bins, transparent after the current day. That turns each single-year
map into a day-by-day spread and gives every year one key. Anomalies are that year's date minus the 30-year
average, so negative is early; they are drawn orange for early and purple for late, as on NPN's own maps. If the
server refuses `SLD_BODY`, the page switches to NPN's own styles and legend images (single-year maps are then
not cut at the current day). Days after today and years with no published map show a note in the map key.

### iNaturalist API

Observations are read from `https://api.inaturalist.org/v1/observations`, and species search uses
`/v1/taxa/autocomplete`. The client follows iNaturalist's
[API recommended practices](https://www.inaturalist.org/pages/api+recommended+practices):

- **Rate limit:** requests go through a single queue, one at a time and at most one per second, with
  exponential back-off on HTTP 429 and 5xx responses.
- **Fewer, larger requests:** `per_page=200`, the maximum.
- **No deep paging:** results are sorted with `order_by=id&order=asc` and paged with `id_above`, and
  loading stops at 10,000 observations. For more, the page points you to an iNaturalist export.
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
2. Open the export page from **Need more than 10,000 observations?** in the panel — it opens with your
   species and dates filled in.
3. Include at least `id`, `observed_on`, `latitude`, `longitude`. Optional: `url`, `image_url`,
   `place_guess`, `scientific_name`, `common_name`, `user_login`, `coordinates_obscured`.
4. Download the `.zip` when it is ready and choose it with **Open export file**. The file is added to
   the species list as its own entry with its own colour, and the date range switches to the dates in
   the file.

## Running locally

Open the HTML file directly, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000/snow-inat-map.html
```

Leaflet 1.9.4 and JSZip 3.10.1 load from cdnjs. Base map tiles come from OpenTopoMap,
OpenStreetMap, Esri and CARTO.

## Credits

- Snow data: [NOAA National Operational Hydrologic Remote Sensing Center (NOHRSC)](https://www.nohrsc.noaa.gov/)
- Spring Index: [USA National Phenology Network](https://www.usanpn.org/data/spring_indices) (USA-NPN)
- Observations: [iNaturalist](https://www.inaturalist.org/) and its contributors; photos remain under
  their owners' licenses
- Mapping: [Leaflet](https://leafletjs.com/)

## License

MIT — see [LICENSE](LICENSE).
