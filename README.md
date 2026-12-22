# Liberia — OpenStreetMap places and cities

The named places and the cities of **Liberia** (LR), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 36,205 places in 3 part(s) of this repository
- 15,940 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- 74 transport stops and 0 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **2 cities**, **47 towns** and 15,891 smaller settlements, 15,940 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Gbarnga | city | 6.9963 | -9.4709 |
| Monrovia | city | 6.3204 | -10.8061 |
| Barclayville | town | 4.6804 | -8.2333 |
| Belefanai | town | 7.2611 | -9.4352 |
| Bo Waterside | town | 7.0121 | -11.3745 |
| Bong Mine Town | town | 6.8150 | -10.3506 |
| Botota | town | 6.6524 | -9.3729 |
| Buchanan | town | 5.8813 | -10.0494 |
| Camp 4 | town | 7.5448 | -8.5635 |
| Fairo | town | 7.0909 | -11.4046 |
| Fish Town City | town | 5.1979 | -7.8760 |
| Foya City | town | 8.3587 | -10.1960 |
| Ganta | town | 7.2335 | -8.9861 |
| Gbah Jakeh | town | 6.7139 | -10.9710 |
| Gbartala | town | 6.8834 | -9.6766 |
| Gbesseh Fahnbulleh | town | 6.9360 | -11.3309 |
| Grand Cess | town | 4.5714 | -8.2231 |
| Greenville | town | 5.0111 | -9.0389 |
| Harbel City | town | 6.2767 | -10.3447 |
| Harper | town | 4.3789 | -7.7061 |
| Kakata | town | 6.5323 | -10.3488 |
| Klay | town | 6.6952 | -10.8736 |
| Marshall | town | 6.1486 | -10.3836 |
| New Solo | town | 6.1463 | -8.2411 |
| Nyenyen | town | 6.8006 | -10.3621 |
| Pleebo | town | 4.5888 | -7.6735 |
| River Cess | town | 5.4522 | -9.5817 |
| Robertsport | town | 6.7526 | -11.3669 |
| S.G. Kollie | town | 7.0099 | -9.5651 |
| Saclepea | town | 6.9638 | -8.8409 |
| Sakonedu | town | 8.4642 | -9.6680 |
| Salala | town | 6.7482 | -10.1063 |
| Sanniquellie | town | 7.3613 | -8.7139 |
| Sinje | town | 6.8167 | -11.1357 |
| Suacoco | town | 6.9895 | -9.5816 |
| Tappita City | town | 6.4918 | -8.8607 |
| Taï | town | 5.8755 | -7.4563 |
| Toe | town | 6.4071 | -8.5571 |
| Totota | town | 6.8098 | -9.9413 |
| Tubmanburg | town | 6.8687 | -10.8248 |
| Voinjama | town | 8.4224 | -9.7526 |
| Volomeni | town | 7.0818 | -9.9427 |
| William Town | town | 6.6984 | -10.2000 |
| Yalenzou | town | 7.7094 | -8.6889 |
| Yekepa | town | 7.5753 | -8.5419 |
| Zayglay | town | 7.0512 | -8.7010 |
| Zleh Town | town | 6.2267 | -8.4334 |
| Zowieta | town | 6.8148 | -9.1892 |
| Zwedru | town | 6.0687 | -8.1343 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
