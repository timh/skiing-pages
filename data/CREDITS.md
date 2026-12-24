# Map data credits

The files in each resort's directory (e.g. `crystal_mountain/`) are made by `crates/fetch` from the sources below, which have their own licenses. All of them are modified: moved onto this project's own map grid and file formats, with other changes listed below.

## Runs, lifts, buildings and resort boundary: OpenStreetMap

* Files: `ski_area.json`
* © OpenStreetMap contributors: https://www.openstreetmap.org/copyright
* License: Open Database License (ODbL) 1.0, https://opendatacommons.org/licenses/odbl/1-0/. `ski_area.json` is derived from OpenStreetMap's database, and is available under the same license.
* Accessed 17 December 2026 (Crystal Mountain, but for its buildings), 19 December 2026 (Crystal's buildings and the next seven resorts) and 20 December 2026 (Mt. Baker, Steamboat, Revelstoke and Whistler Blackcomb) and 21 December 2026 (Kicking Horse, Breckenridge and Arapahoe Basin) and 23 December 2026 (Zermatt, Grands Montets and Gemsstock), through the Overpass API.

## Lift speeds and chair counts: Lift Blog

* Files: Crystal Mountain's `ski_area.json` (each lift's `line_mps`, `carriers` and `detachable`)
* Lift Blog, Crystal Mountain, WA: https://liftblog.com/crystal-mountain-wa/
* License: none stated (see `TODO.md`)
* Accessed 22 December 2026.
* Changes: speeds converted from feet per minute.

## Tree heights: Meta and World Resources Institute

* Files: `canopy_detail.*`, `canopy_background.*`
* Meta and World Resources Institute (WRI), 2024. High Resolution Canopy Height Maps (CHM). Source imagery for CHM © 2016 Maxar. Accessed 18 to 23 December 2026 from https://registry.opendata.aws/dataforgood-fb-forests/.
* License: Creative Commons Attribution 4.0 International (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/
* Changes: reprojected to the tallest height under each 1 m sample (`canopy_detail`), and reduced to the mean height under each 30 m sample (`canopy_background`). Trees above the tree line are taken out at Zermatt (2500 m), Grands Montets (2400 m) and Gemsstock (2200 m).

## Elevation: U.S. Geological Survey

* Files: `terrain_background.*` (but for the resorts in the Alps), and these lidar surveys in `terrain_detail.*`:
  * Crystal Mountain: Eastern Cascades 2019 (part of it)
  * Stevens Pass: Central Wildfire 2022, King County 2021 and Eastern Cascades 2019 (all of it)
  * Snoqualmie Pass: Central Wildfire 2022, King County 2021 and Eastern Cascades 2019 (all of it)
  * Snowbird / Alta: USFS Region 4 2023, Utah Statewide North Central 2020 and Utah Central 2018 (all of it)
  * Jackson Hole: Grand Teton National Park 2022 and North Converse 2020 (all of it)
  * Silver Mountain: North Central Idaho 2022 and Northern Idaho 2019 (all of it)
  * Red Mountain: no lidar, but what USGS's service has for the part of the margin outside British Columbia's survey
  * Mt. Baker: Western North 2016 (all but a strip of the margin, which is from USGS's service)
  * Steamboat: Northwest Colorado 2020 and Colorado / New Mexico Gaps 2024 (all of it)
  * Breckenridge and Arapahoe Basin: Central Western Colorado 2016 (all of both)
* Map services and data available from U.S. Geological Survey, National Geospatial Program.
* Public domain: https://www.usgs.gov/faqs/what-are-terms-uselicensing-map-services-and-data-national-map
* Accessed 17 to 21 December 2026.

## Elevation: Oregon Department of Geology and Mineral Industries (DOGAMI)

* Files: Mount Bachelor's `terrain_detail.*`
* Oregon Lidar Consortium, Deschutes 2011 (flown October 2009 to July 2010), bare earth, through DOGAMI's lidar service: https://www.oregon.gov/dogami/lidar/Pages/index.aspx
* License: none stated (see `TODO.md`)
* Accessed 19 December 2026.
* Changes: resampled from 3 ft to 1 m, and from feet to meters.

## Elevation: Province of British Columbia

* Files: Red Mountain's `terrain_detail.*` (most of it), and the west of Revelstoke's
* Contains information licensed under the Open Government Licence – British Columbia: https://www2.gov.bc.ca/gov/content/data/open-data/open-government-licence-bc
* LidarBC, bare earth: Kootenay-Columbia 2018 (Red Mountain) and 2019 (Revelstoke, map tile 082L100): https://lidar.gov.bc.ca
* Accessed 19 December 2026 (Red Mountain) and 20 December 2026 (Revelstoke).
* Changes: reprojected onto the game's 1 m grid.

## Elevation: Natural Resources Canada

* Files: the east of Revelstoke's `terrain_detail.*`, and all of Whistler Blackcomb's and Kicking Horse's
* Contains information licensed under the Open Government Licence – Canada: https://open.canada.ca/en/open-government-licence-canada
* High Resolution Digital Elevation Model (HRDEM), lidar-derived, 1 m, terrain model: BC Golden 2021 (Revelstoke and Kicking Horse) and BC Squamish 2016 (Whistler's valley floor): https://open.canada.ca/data/en/dataset/957782bf-847c-4644-a757-e383c0057995
* Medium Resolution Digital Elevation Model (MRDEM), 30 m, terrain model (the rest of Whistler, and part of the margin around Kicking Horse): https://open.canada.ca/data/en/dataset/18752265-bda3-498c-a4ba-9dfe68cb98da
* Accessed 20 and 21 December 2026.
* Changes: reprojected from Canada Atlas Lambert (EPSG:3979) onto the game's 1 m grid; MRDEM interpolated on a smooth (Catmull-Rom) surface.

## Elevation: Federal Office of Topography swisstopo

* Files: `terrain_detail.*` of Zermatt and Gemsstock, and `terrain_background.*` of those and Grands Montets
* Source: Federal Office of Topography swisstopo. Free to use, also commercially, if the source is named: https://www.swisstopo.admin.ch/en/conditions-geodata
* swissALTI3D, 0.5 m, 2024 (Zermatt, up to the Italian border) and 2019 (Gemsstock): https://www.swisstopo.admin.ch/en/height-model-swissalti3d
* swissALTIRegio, 10 m (the rest of Zermatt's `terrain_detail.*`, and `terrain_background.*`), which swisstopo makes from its own model and those of the countries around Switzerland: https://www.swisstopo.admin.ch/en/height-model-swissaltiregio
* Accessed 23 December 2026.
* Changes: reprojected from the Swiss map grid (EPSG:2056) onto the game's 1 m and 30 m grids.

## Elevation: Institut national de l'information géographique et forestière (IGN)

* Files: Grands Montets' `terrain_detail.*`
* IGN, LiDAR HD, bare ground (MNT), 0.5 m: https://www.data.gouv.fr/datasets/mnt-lidar-hd
* License: Licence Ouverte / Open Licence 2.0 (Etalab), https://www.etalab.gouv.fr/licence-ouverte-open-licence/
* Accessed 23 December 2026.
* Changes: reprojected from Lambert 93 (EPSG:2154) onto the game's 1 m grid.

## Not credited yet: Pierce County lidar

The rest of Crystal Mountain's `terrain_detail.*` is made from Pierce County's 2026 and 2011 lidar surveys, its `canopy_detail.*` (tree heights) from the 2026 survey's point cloud, and `crystal-pierce-2026.zip` is that survey's ground heights as downloaded. Their terms aren't settled (see `TODO.md`).
