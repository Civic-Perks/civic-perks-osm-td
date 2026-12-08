# Chad — OpenStreetMap places and cities

The named places and the cities of **Chad** (TD), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 26,680 places in 3 part(s) of this repository
- 22,671 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- source: OpenStreetMap, Geofabrik extract
- licence: ODbL-1.0 — data © OpenStreetMap contributors

`index.json` lists every part with its count, its size and the latitude band it covers
(`south`/`north`), so a reader picks the band a street falls in. The dataset is built from the
country's OpenStreetMap extract by `mirror/country_jobs/` in the Civic Perks repository.

## Cities

The cities and towns this repository names — **70 cities**, **359 towns** and 22,242 smaller settlements, 22,671 rows in all:

| City | Kind | Latitude | Longitude |
| --- | --- | ---: | ---: |
| Abdi أبدي | city | 12.8082 | 21.3044 |
| Aboudéïa أبو ضياء | city | 11.4506 | 19.2776 |
| Abéché أبشي | city | 13.8280 | 20.8284 |
| Addé أدي | city | 12.6595 | 21.8936 |
| Am Timan أم تيمان | city | 11.0396 | 20.2826 |
| Amdjarass أم جرس | city | 16.0663 | 22.8350 |
| Ati أتي | city | 13.2126 | 18.3397 |
| Baga-Sola باغا سولا | city | 13.5371 | 14.3130 |
| Bardaï برداي | city | 21.3549 | 17.0005 |
| Baïbokoum بيبوكمم | city | 7.7448 | 15.6942 |
| Beboto 1 | city | 8.2672 | 16.9385 |
| Beïnamar بينامار | city | 8.6698 | 15.3801 |
| Biltine بلتن | city | 14.5252 | 20.9287 |
| Binder بندر | city | 9.9685 | 14.4655 |
| Bodo Centre بودو مركز | city | 8.2858 | 17.1371 |
| Bokoro بوكورو | city | 12.3763 | 17.0568 |
| Bol بول | city | 13.4677 | 14.7144 |
| Bongor | city | 10.2816 | 15.3713 |
| Bousso بوسو | city | 10.4857 | 16.7112 |
| Bébédjia بيبيجيا | city | 8.6805 | 16.5699 |
| Bédjondo بيجوندو | city | 8.6342 | 17.1866 |
| Bénoye بينوي | city | 8.9852 | 16.3184 |
| Béré بيري | city | 9.3232 | 16.1542 |
| Chinguil شنقيل | city | 10.5639 | 18.9640 |
| Doba | city | 8.6592 | 16.8539 |
| Fada فادا | city | 17.1931 | 21.5813 |
| Faya-Largeau فايا لارجو | city | 17.9209 | 19.0953 |
| Fianga فيانكا | city | 9.9152 | 15.1409 |
| Goré غوري | city | 7.9247 | 16.6342 |
| Gounou Gaya قونو قايا | city | 9.6315 | 15.5124 |
| Goz Beïda قوز بيضة | city | 12.2256 | 21.4102 |
| Guereda غيريدا | city | 14.5106 | 22.0884 |
| Guélendeng غيلندنك | city | 10.9203 | 15.5468 |
| Haraze حراز | city | 9.9486 | 20.9062 |
| Iriba إريبا | city | 15.1268 | 22.2463 |
| Kelo كيلو | city | 9.3135 | 15.7870 |
| Koukou Angarana كوكو أنغرانا | city | 12.0028 | 21.6610 |
| Koumra قمرة | city | 8.9189 | 17.5478 |
| Krim-Krim كريم كريم | city | 8.9751 | 15.7975 |
| Kyabé كيابي | city | 9.4539 | 18.9443 |
| Kékédina كيكيدينا | city | 13.8424 | 14.8408 |
| Laï لادي | city | 9.3957 | 16.3019 |
| Lioua ليوا | city | 13.8681 | 14.2645 |
| Léré ليري | city | 9.6587 | 14.2251 |
| Mangalmé مانكالمي | city | 12.3657 | 19.6152 |
| Mao ماو | city | 14.1234 | 15.3109 |
| Maro مارو | city | 8.4152 | 18.7677 |
| Massaguet مساقط | city | 12.4824 | 15.4396 |
| Massakory مسكوري | city | 12.9965 | 15.7349 |
| Melfi ملفي | city | 11.0637 | 17.9348 |
| Mondo موندو | city | 13.7816 | 15.5352 |
| Mongo منقو | city | 12.1843 | 18.6842 |
| Moundou موندو | city | 8.5655 | 16.0738 |
| Moussoro موسورو | city | 13.6406 | 16.4908 |
| Moïssala مويسالا | city | 8.3380 | 17.7653 |
| N'Djaména انجمينا | city | 12.1191 | 15.0503 |
| Ngoura نكورا | city | 12.8786 | 16.4497 |
| Oum Hadjer أم هاجر | city | 13.2937 | 19.6889 |
| Ounianga Kebir أونيانقا كبير | city | 19.0560 | 20.4882 |
| Pala بالا | city | 9.3663 | 14.9097 |

The other 369 towns are in the same files, in name order within their part.

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
