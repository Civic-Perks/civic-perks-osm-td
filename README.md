# Chad — OpenStreetMap places and cities

The named places and the cities of **Chad** (TD), cut so
a map can read one part at a time. Every row is `[id, lat, lon, name, kind]`: the OSM id,
the point, the name and the tag pair that draws it.

- 26,682 places in 3 part(s) of this repository
- 22,671 cities, towns, villages and hamlets in 2 file(s) under `cities/`
- 105 transport stops and 1 route relations under `transport/` (stops `[id, lat, lon, name, kind, mode, routeIds[]]`; routes `[routeId, mode, ref, name, from, to, operator, colour, destinations[], stops[]]`)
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
| Sarh سارة | city | 9.1407 | 18.3938 |
| Yao ياؤ | city | 12.8510 | 17.5593 |
| أدري Adré | city | 13.4665 | 22.1977 |
| أركوم Arkoum | city | 13.1958 | 21.7073 |
| بتكين Bitkine | city | 11.9811 | 18.2177 |
| دوربالي Dourbali | city | 11.8064 | 15.8703 |
| كاليت Kalait | city | 15.8404 | 20.8961 |
| مانديليا Mandelia | city | 11.7284 | 15.2456 |
| نقوري Ngouri | city | 13.6368 | 15.3702 |
| نكو Nokou | city | 14.5827 | 14.7809 |
| Ab Koura | town | 12.9933 | 19.5713 |
| Abdoumboul | town | 12.7144 | 16.5152 |
| Abgodé | town | 13.0233 | 16.8337 |
| Abgué | town | 11.9580 | 19.5111 |
| Abkar Djombo | town | 13.1802 | 21.0823 |
| Abou Magal | town | 13.7864 | 15.5920 |
| Abougoudam بدينا | town | 13.6553 | 20.7472 |
| Abourda Ndoufa | town | 12.5354 | 17.2286 |
| Adikong | town | 13.4611 | 22.2303 |
| Al bout | town | 13.1344 | 15.4041 |
| Al Hadjer الحجر | town | 12.7974 | 14.6738 |
| Al-Allakh | town | 11.1569 | 19.9810 |
| Al-Zaki الزقي | town | 14.7218 | 15.7882 |
| Alako | town | 9.7975 | 18.8818 |
| Am Charamit | town | 12.4838 | 20.4728 |
| Am Dagachi | town | 12.3984 | 20.1399 |
| Am Dam أم دام | town | 12.7633 | 20.4667 |
| Am Djemena أم جمينا | town | 13.1115 | 17.3143 |
| Am Doback | town | 13.3340 | 15.6716 |
| Am Habilé | town | 11.4430 | 19.9055 |
| Am Sileb | town | 13.3769 | 16.7847 |
| Ambassana - Am Djénaba | town | 13.1481 | 17.7503 |
| Amleyouna | town | 13.7589 | 21.3582 |
| Amérom | town | 13.3535 | 15.2588 |
| Andji | town | 8.8408 | 15.8682 |
| Aouzou أوزو | town | 21.8161 | 17.4288 |
| Ara | town | 13.2320 | 21.1977 |
| Aradib مخيم قوز عامر | town | 12.0042 | 21.7348 |
| Arayourou | town | 13.6040 | 15.7021 |
| Arbouchatak | town | 12.1318 | 17.5571 |
| Ati Ardébé | town | 12.7473 | 17.6715 |
| Bagoua ( Bang-Bang) | town | 12.0638 | 18.3596 |
| Bah | town | 8.5486 | 15.8632 |
| Bakchoro | town | 9.5032 | 15.8159 |
| Baké-Centre | town | 8.1189 | 16.9156 |
| Baladja | town | 12.9800 | 15.4556 |
| Balimba | town | 9.1364 | 18.3458 |
| Baltoubay | town | 9.7743 | 18.6937 |
| Baltram بالترام | town | 12.9074 | 14.8392 |
| Banama | town | 11.6318 | 18.0071 |
| Bao | town | 9.0326 | 16.0871 |
| Baranga | town | 10.5776 | 17.0422 |
| Baro | town | 12.2046 | 18.9589 |
| Bebalem | town | 8.9906 | 16.4276 |
| Beboni | town | 8.7972 | 16.6560 |
| Bedara | town | 8.6967 | 16.2360 |
| Bedaya | town | 8.9178 | 17.8559 |
| Beissa | town | 8.7470 | 15.6149 |
| Bekamba | town | 8.6997 | 17.3642 |
| Bekiri | town | 8.8988 | 16.5567 |
| Belom بيلوم | town | 8.4444 | 18.7563 |
| Benassa | town | 8.8839 | 15.9981 |
| Berem | town | 9.4870 | 15.3879 |
| Bersiliba | town | 13.9745 | 22.3754 |
| Beti 2 | town | 8.5014 | 16.9047 |
| Bili | town | 11.7154 | 16.6947 |
| Biliam Oursi (Rigaza) | town | 10.5578 | 15.2319 |
| Bir Douane بئر دوان | town | 15.8338 | 22.7269 |
| Bitchotchi | town | 12.8361 | 19.5740 |
| Blani Bordari | town | 13.9613 | 14.9799 |
| Bodoro بدرو | town | 11.2169 | 16.4695 |
| Bogomoro | town | 10.8089 | 15.9942 |
| Bohobé | town | 9.4741 | 18.3816 |
| Bologo | town | 9.1391 | 15.7950 |
| Bongorey | town | 13.6036 | 15.5308 |
| Bonio-Komi | town | 10.7168 | 17.5997 |
| Borota | town | 13.0077 | 21.8488 |
| Boudamasa بوداماسا | town | 10.8984 | 16.7338 |
| Bougoumène | town | 11.4593 | 15.3562 |
| Boula Brin | town | 14.4258 | 13.4171 |
| Boulounkou | town | 14.1504 | 15.7846 |
| Boum-Kebbir | town | 10.1784 | 19.3909 |
| Bouna | town | 8.4941 | 17.4279 |
| Bouola | town | 10.4180 | 17.1628 |
| Bourgouma | town | 11.8980 | 15.0368 |
| Bourou | town | 9.0571 | 16.3616 |
| Bourou | town | 14.6643 | 14.6246 |
| Bourtail | town | 14.0602 | 20.6382 |
| Boutcham | town | 12.7734 | 15.3028 |
| Boutelfil | town | 12.5746 | 14.9489 |
| Buchar Burgo | town | 11.8566 | 22.5609 |
| Bä-Illi | town | 10.5127 | 16.4458 |
| Bébopen | town | 8.4726 | 17.2727 |
| Béboro | town | 8.6590 | 17.6459 |
| Bédjo | town | 8.3975 | 17.1239 |
| Békan | town | 7.8196 | 16.4207 |
| Békourou | town | 8.1185 | 17.5039 |
| Béladja | town | 8.7093 | 16.4214 |
| Bémangra | town | 8.9922 | 15.8876 |
| Béssada | town | 8.9672 | 17.7120 |
| Camp de Refugiés de Abgadam | town | 11.0435 | 22.7732 |
| Camp de Refugiés de Almarwaha | town | 11.0502 | 22.7699 |
| Camp de Refugiés de Moyo | town | 9.9129 | 20.8752 |
| Camp de réfugié de Bredjing مخيم بريجين | town | 13.4728 | 21.6988 |
| Camp de réfugié de Farchana مخيم فرشانة | town | 13.5948 | 21.7940 |
| Camp de réfugié de Treguine مخيم تريجين | town | 13.4393 | 21.6493 |
| Camp de réfugiés Alacha | town | 13.0670 | 21.6031 |
| Camp de Réfugiés de Am Nabak مخيم أم نباك | town | 14.7986 | 22.3427 |
| Camp de réfugiés de Amboko | town | 7.9402 | 16.5868 |
| Camp de réfugiés de Birak | town | 14.2256 | 22.4263 |
| Camp de réfugiés de Djabal مخيم الجبل | town | 12.2260 | 21.3862 |
| Camp de réfugiés de Doholo | town | 7.9957 | 16.6284 |
| Camp de Réfugiés de Gaga | town | 13.7638 | 21.4526 |
| Camp de réfugiés de Gondje | town | 7.9480 | 16.5496 |
| Camp de réfugiés de Goz Achies | town | 12.1256 | 22.4628 |
| Camp de Réfugiés de Iridimi مخيم إريديمي | town | 15.1226 | 22.1298 |
| Camp de réfugiés de Kobiteye | town | 7.9228 | 16.6791 |
| Camp de réfugiés de Kobiteye | town | 7.9354 | 16.7024 |
| Camp de réfugiés de Koukou | town | 12.0012 | 21.7555 |
| Camp de Réfugiés de Kounougou مخيم كونوغو | town | 14.4607 | 21.9402 |
| Camp de Réfugiés de Milé مخيم ميلي | town | 14.5915 | 21.9290 |
| Camp de Réfugiés de Oure Cassoni مخيم أوري كاسوني | town | 15.7080 | 23.0471 |
| Camp de Réfugiés de Touloum مخيم تولوم | town | 15.0018 | 22.2684 |
| Chaddra شادرا | town | 13.4419 | 16.0465 |
| Chokoyan | town | 13.3597 | 21.2344 |
| Daboua | town | 14.4137 | 13.6128 |
| Dafra | town | 9.0509 | 15.6057 |
| Daha | town | 9.2223 | 20.4806 |
| Daka | town | 12.9858 | 16.7020 |
| Danamadji | town | 8.7463 | 18.5486 |
| Dar Salam دار السلام | town | 13.6234 | 14.2973 |
| Daradir | town | 11.3210 | 19.0054 |
| Daranas | town | 11.3471 | 19.7794 |
| Delbiane | town | 9.1884 | 16.1936 |
| Delniom | town | 11.6409 | 17.4008 |
| Dembo | town | 8.1449 | 17.8272 |
| Dibinintchi | town | 13.5893 | 15.2887 |
| Dilbini | town | 12.0841 | 17.0681 |
| Dindjébo | town | 9.6276 | 18.7208 |
| Diona | town | 17.8472 | 22.6480 |
| Djaména | town | 11.3407 | 17.0982 |
| Djana Mougmo | town | 11.0162 | 17.5389 |
| Djermaya جرماية | town | 12.3969 | 15.0536 |
| Djodo Gasa | town | 9.4860 | 15.1628 |
| Djokhanat جوخانات | town | 12.6713 | 16.9819 |
| Djoli جلي | town | 9.2086 | 18.1714 |
| Djondjol | town | 12.5252 | 19.5041 |
| Djoroko | town | 13.3890 | 21.9432 |
| Djoukou | town | 13.8343 | 14.6231 |
| Djouman (Samga) | town | 9.8785 | 15.8131 |
| Djouna | town | 10.4546 | 20.0693 |
| Djéké Djéké | town | 8.4133 | 18.1959 |
| Dobiti | town | 8.1082 | 16.7499 |
| Dodinda | town | 8.4122 | 15.8109 |
| Dogdoré دوجوري | town | 12.0597 | 22.2962 |
| Dogou | town | 9.3329 | 15.6506 |
| Doguinndi | town | 8.8569 | 15.8999 |
| Dokora | town | 13.4233 | 15.8157 |
| Donia | town | 8.4035 | 16.4219 |
| Dono Manga | town | 9.2343 | 16.9210 |
| Dougouba | town | 14.7981 | 22.3338 |
| Dougoul Kréda | town | 13.3948 | 16.0118 |
| Dougoul Kréda | town | 13.3954 | 16.0129 |
| Douguia دوقيا | town | 12.6443 | 14.8244 |
| Doum Doum | town | 13.1951 | 15.3867 |
| Doumananga | town | 9.2849 | 17.9764 |
| Dourgoulanga | town | 14.3873 | 16.8813 |
| Dulotiaya | town | 12.8352 | 17.9142 |
| Déli | town | 8.7095 | 15.8738 |
| Déressia | town | 9.7602 | 16.2698 |
| Echbara | town | 12.9076 | 21.5860 |
| Eref | town | 12.3681 | 19.2284 |
| Fagangta | town | 13.1936 | 22.1650 |
| Farchana فرشانة | town | 13.5790 | 21.8194 |
| Forchirom bariti | town | 13.0399 | 15.0830 |
| Fzigui | town | 13.1534 | 16.5820 |
| Gagal | town | 9.0227 | 15.1323 |
| Galgas | town | 13.2725 | 21.2446 |
| Gambir | town | 12.5326 | 16.7491 |
| Gasri | town | 13.6201 | 15.4813 |
| Gassire قسيري | town | 12.2660 | 21.4600 |
| Gogmi | town | 11.1856 | 17.7851 |
| Goueygoudoum | town | 9.6133 | 15.0365 |
| Goulfey | town | 12.3816 | 14.9023 |
| Goundi | town | 9.3659 | 17.3699 |
| Goungour | town | 13.1844 | 22.0559 |
| Gouro | town | 19.5648 | 19.5952 |
| Goz Djarat | town | 10.9881 | 19.9329 |
| Gredaya | town | 12.9588 | 15.0646 |
| Guidari | town | 9.2721 | 16.6734 |
| Guitté | town | 12.8912 | 14.6319 |
| Guéné (Hollom Games) | town | 9.8868 | 15.4864 |
| Guérry | town | 14.1308 | 20.3502 |
| Gégou | town | 9.6004 | 14.0832 |
| Gélo | town | 9.5448 | 14.2767 |
| Hadjer Hadid هاجر حديد | town | 13.4405 | 21.6632 |
| Haouich | town | 12.3968 | 20.9102 |
| Haraze Djombo Kibit حراز | town | 13.9495 | 19.4363 |
| Ibir | town | 10.6877 | 19.3525 |
| Idjélidjé | town | 12.4961 | 19.5553 |
| Igranga | town | 14.9192 | 15.0387 |
| Isseirom | town | 13.4756 | 15.0512 |
| Ito إيتو | town | 16.3241 | 22.4699 |
| Kaiga Kindjiria | town | 13.9642 | 13.6965 |
| Kakoma | town | 11.9244 | 15.0632 |
| Kama | town | 12.8925 | 16.7676 |
| Kangalam كنقالم | town | 13.2366 | 14.1107 |
| Kangalam كنقالم | town | 13.2492 | 14.9747 |
| Kara | town | 8.9501 | 17.0871 |
| Karal كارال | town | 12.8400 | 14.7632 |
| Karmé كرمي | town | 12.5472 | 15.8977 |
| Karyari كارياري | town | 15.7028 | 23.0507 |
| Kasarus | town | 13.0099 | 21.9330 |
| Katoa | town | 10.8289 | 15.0745 |
| Kekekonkia | town | 12.9031 | 15.5545 |
| Kerfi كرفي | town | 11.8888 | 21.3039 |
| Kim | town | 9.7349 | 15.9192 |
| Kimré | town | 9.3620 | 16.9365 |
| Kinasserom | town | 12.9657 | 14.5576 |
| Kindiéra | town | 13.5718 | 15.4062 |
| Kirdimi | town | 18.0994 | 18.4770 |
| Kirdiourom | town | 13.5807 | 15.4836 |
| Kododol | town | 13.3393 | 22.2915 |
| Kola Kola | town | 14.4241 | 15.2920 |
| Kolon | town | 9.3999 | 15.9879 |
| Kolonga | town | 14.4227 | 21.6747 |
| Kome | town | 8.4949 | 16.6810 |
| Korbol | town | 10.0060 | 17.7106 |
| Kouka Marnié | town | 12.7707 | 19.8442 |
| Koukou | town | 11.3112 | 22.5916 |
| Kouloudia | town | 13.0265 | 15.2743 |
| Koumogo | town | 8.6702 | 18.2656 |
| Koundoul كندولي | town | 11.9761 | 15.1518 |
| Kouno | town | 9.8404 | 17.6603 |
| Koupor (Kéra) | town | 9.8104 | 15.1493 |
| Koyom | town | 9.8156 | 15.8608 |
| Kraska | town | 11.3382 | 15.2788 |
| Kulbus | town | 14.3657 | 22.4614 |
| La Loumia | town | 11.4248 | 15.3225 |
| Lagon | town | 9.4793 | 14.5300 |
| Lame | town | 9.2448 | 14.5416 |
| Laoukassy | town | 8.8497 | 15.6956 |
| Larmanaye | town | 8.0358 | 15.7040 |
| Linia | town | 12.0562 | 15.3038 |
| Logone Gana | town | 11.5597 | 15.1476 |
| Logone-Birni | town | 11.7806 | 15.1039 |
| Mabrone | town | 13.9280 | 21.7697 |
| Madana | town | 9.0074 | 16.6596 |
| Madoul | town | 12.3208 | 19.6216 |
| Magram Kebil | town | 12.8293 | 20.2549 |
| Maiba | town | 14.9415 | 22.5200 |
| Makarati Soutou | town | 13.1037 | 15.1653 |
| Manda ماندا | town | 9.1837 | 18.2085 |
| Mandjafa | town | 11.1794 | 15.4159 |
| Mandjoura | town | 13.8187 | 17.0795 |
| Mangueigne | town | 10.5135 | 21.3113 |
| Marfa | town | 13.3139 | 20.9586 |
| Massenya ماسينيا | town | 11.4033 | 16.1719 |
| Matadjana ماتاجانا | town | 15.1740 | 21.5781 |
| Maya مايا | town | 7.9623 | 17.9222 |
| Maï-Ache | town | 12.0016 | 15.7354 |
| Maïgana مائقانا | town | 12.1661 | 16.4600 |
| Mbalkabra | town | 8.8321 | 16.0937 |
| Mballa Banyo | town | 8.7761 | 16.1999 |
| Mbarlé | town | 10.3894 | 17.0949 |
| Mbaïkoro | town | 8.5321 | 16.2415 |
| Mbikou | town | 8.6009 | 16.3903 |
| Mbitoye | town | 7.5550 | 15.5588 |
| Mbursu | town | 9.9948 | 14.2213 |
| Miandoum | town | 8.5871 | 16.5738 |
| Mirsi | town | 12.7587 | 18.1092 |
| Mié | town | 11.6743 | 21.1591 |
| Moal | town | 13.5828 | 15.5762 |
| Modo 1 | town | 12.7650 | 17.5797 |
| Mogo | town | 10.4643 | 16.7338 |
| Mogororo | town | 12.0137 | 22.4828 |
| Molou | town | 13.7038 | 21.7399 |
| Motoa | town | 13.6748 | 15.4588 |
| Moudeina | town | 12.5683 | 22.3289 |
| Moudouga | town | 12.6247 | 22.1375 |
| Moulkou | town | 10.5456 | 15.5798 |
| Moura | town | 13.7934 | 21.2080 |
| Mouraye | town | 11.3466 | 20.8396 |
| Mouroum Goulaye | town | 9.0341 | 17.2512 |
| Moussa Foyo | town | 8.8464 | 18.7088 |
| Mouzougui | town | 13.6432 | 15.7071 |
| Mouzragui | town | 13.3337 | 15.9852 |
| Mouzrak | town | 13.2898 | 15.9717 |
| Moyto | town | 12.5837 | 16.5566 |
| Méchiméré مشيمري | town | 13.8235 | 15.7431 |
| Mélea | town | 14.2564 | 15.5558 |
| Mérékertoué | town | 9.1652 | 16.1637 |
| N'Djamena-Fara انجمينا فارا | town | 12.3895 | 14.9101 |
| Nanguigoto | town | 10.7504 | 15.8820 |
| Ndam | town | 9.7703 | 17.1817 |
| Ndjigidada | town | 13.5631 | 15.1590 |
| Ngam | town | 10.2049 | 16.1555 |
| Ngangara | town | 9.2075 | 17.4182 |
| Ngaragou | town | 13.5718 | 14.8315 |
| Ngondeye | town | 9.1534 | 19.3090 |
| Ngondong | town | 8.4210 | 15.7387 |
| Ngorom kosuk | town | 13.2407 | 22.1942 |
| Ngouboua-انغوبؤا | town | 13.5282 | 14.0176 |
| Niergui | town | 11.9679 | 18.8158 |
| Ntiona جونة | town | 14.4586 | 15.4350 |
| Orobo أروبو | town | 16.4644 | 23.0062 |
| Oualdi | town | 11.4028 | 16.4294 |
| Ouli | town | 13.7027 | 14.7757 |
| Oumérané | town | 12.1718 | 19.2757 |
| Ounianga Serir أونيانقا صغير | town | 18.9109 | 20.8798 |
| Pont Carol | town | 9.2997 | 15.4958 |
| Péni | town | 8.7882 | 17.3012 |
| Rakana | town | 13.7232 | 21.6196 |
| Regeyga رقيقى | town | 14.2648 | 14.3538 |
| Roro | town | 9.7049 | 19.0750 |
| Saar-Gogne | town | 9.0916 | 16.2695 |
| Salal سالل | town | 14.8465 | 17.2186 |
| Sidje | town | 13.0200 | 14.9645 |
| Sido | town | 8.2359 | 18.7142 |
| Sila | town | 11.3822 | 18.1123 |
| Singako | town | 9.8428 | 19.4738 |
| Tapol | town | 8.5061 | 15.6024 |
| Tari | town | 10.0928 | 17.4689 |
| Tataverom | town | 14.3843 | 13.6895 |
| Tchalta | town | 11.4083 | 17.0179 |
| Tcheli | town | 13.7309 | 15.4482 |
| Tchoua | town | 9.3100 | 16.0791 |
| Tchoukoutalia تشوكوتاليا | town | 13.6768 | 13.9389 |
| Tebi | town | 17.9235 | 21.8542 |
| Tendelti | town | 13.6718 | 22.1331 |
| Terbebe | town | 13.0670 | 21.9885 |
| Tikem | town | 9.8081 | 15.0561 |
| Tilégey | town | 12.3937 | 19.9808 |
| Tiné-Djagaraba تينا | town | 15.0269 | 22.7945 |
| Tirti ترتي | town | 13.3372 | 21.9503 |
| Tissi | town | 10.9459 | 22.8439 |
| Todou | town | 11.6142 | 22.3963 |
| Tomot | town | 13.6426 | 15.5991 |
| Torrock | town | 9.6590 | 15.0101 |
| Tosou | town | 14.0232 | 15.5346 |
| Tourané | town | 13.7773 | 21.5334 |
| Tourba | town | 12.8699 | 15.2838 |
| Troungna | town | 14.8804 | 21.3290 |
| Tréné | town | 9.6801 | 14.3366 |
| village | town | 12.9394 | 17.8578 |
| Wadjigui | town | 14.3224 | 15.4007 |
| Waraga | town | 12.6812 | 20.8722 |
| Yamodo | town | 7.8599 | 17.1042 |
| Yaouri | town | 13.8496 | 15.4361 |
| Yari | town | 13.7045 | 15.1051 |
| Ylla | town | 11.0790 | 16.7233 |
| Yourtou 1 | town | 13.3200 | 15.1662 |
| Youé | town | 9.9062 | 14.9251 |
| Zabout Refugee Camp | town | 12.4991 | 21.6435 |
| Zan | town | 10.5277 | 19.2508 |
| Zimado | town | 11.6674 | 15.0735 |
| أرادا Arada | town | 15.0222 | 20.6593 |
| أم زوير Am Zoer | town | 14.2172 | 21.3854 |
| أوادي جديد Ouadi Djedid | town | 14.2995 | 19.3394 |
| أوربا Ourba | town | 15.3883 | 22.4682 |
| باهأي Bahaï | town | 15.5472 | 22.9150 |
| بيريه Bieré | town | 12.7357 | 21.0103 |
| تيناTina | town | 15.0177 | 22.8186 |
| زوار Zouar | town | 20.4547 | 16.5337 |
| كوبا أولانغا Kouba Olanga | town | 15.7470 | 18.2950 |
| كوندجوروو Koundjourou | town | 13.0875 | 18.6114 |
| ماني Mani | town | 12.7338 | 14.6795 |
| نجمة Gama | town | 11.7914 | 17.1629 |
| ⵍⵎⴰⵍⵇⵉ المالقي | town | 23.3122 | 15.5705 |

Every settlement this country has — down to the hamlets and the neighbourhoods — is in `cities/`, one row per place, the same `[id, lat, lon, name, kind]` shape as `places/`.
