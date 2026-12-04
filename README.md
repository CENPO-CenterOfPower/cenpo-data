# cenpo-data

[CenPo](https://cenpo.com) xəritəsini quran pipeline-in xam girişləri: 19 fayl, 149 MB. Fayllar mənbələrdən endirildiyi kimidir; yalnız `dsk/api/` cədvəlləri DSK API-sinin JSON cavabının CSV formasıdır (bəzilərindən yalnız lazım olan illər və ya sətirlər götürülüb, aşağıda), rəqəmlər dəyişməyib. Kod və emal: [CENPO-CenterOfPower/cenpo](https://github.com/CENPO-CenterOfPower/cenpo).

*Raw inputs of the CenPo map pipeline: unmodified copies of their sources (the `dsk/api/` tables are the DSK API's JSON written as CSV, some cut to the years or rows used, values unchanged). Each file keeps its source's licence.*

## İstifadə

Pipeline faylları özü endirir və hər birinin sha256-ını yoxlayır:

```
git clone https://github.com/CENPO-CenterOfPower/cenpo
cd cenpo
python3 pipeline/fetch_raw.py
```

Birbaşa link: `https://raw.githubusercontent.com/CENPO-CenterOfPower/cenpo-data/<commit>/<yol>`. Son versiya (v4) commit-i `066587afc3f232932e54e84a4d6ca774b9dec112`-dir, məsələn `https://raw.githubusercontent.com/CENPO-CenterOfPower/cenpo-data/066587afc3f232932e54e84a4d6ca774b9dec112/ne/ne_10m_lakes.geojson`. Bu repo-nu klonlayıbsa: `sha256sum -c SHA256SUMS`.

## Fayllar (v4, 04.12.2026)

| Yol | Ölçü | Mənbə | Versiya | Lisenziya |
|---|---|---|---|---|
| [`ne/ne_10m_admin_0_countries.geojson`](ne/ne_10m_admin_0_countries.geojson) | 13.3 MB | [Natural Earth](https://www.naturalearthdata.com/) | v5.1, nvkelso/natural-earth-vector geojson/ | İctimai mülkiyyət |
| [`ne/ne_10m_admin_1_states_provinces.geojson`](ne/ne_10m_admin_1_states_provinces.geojson) | 40.7 MB | [Natural Earth](https://www.naturalearthdata.com/) | v5.1 | İctimai mülkiyyət |
| [`ne/ne_10m_lakes.geojson`](ne/ne_10m_lakes.geojson) | 5.0 MB | [Natural Earth](https://www.naturalearthdata.com/) | v5.1 | İctimai mülkiyyət |
| [`ne/ne_10m_lakes_europe.geojson`](ne/ne_10m_lakes_europe.geojson) | 1.0 MB | [Natural Earth](https://www.naturalearthdata.com/) | v5.1 | İctimai mülkiyyət |
| [`ne/ne_10m_rivers_lake_centerlines.geojson`](ne/ne_10m_rivers_lake_centerlines.geojson) | 7.3 MB | [Natural Earth](https://www.naturalearthdata.com/) | v5.1 | İctimai mülkiyyət |
| [`ne/ne_10m_rivers_europe.geojson`](ne/ne_10m_rivers_europe.geojson) | 2.5 MB | [Natural Earth](https://www.naturalearthdata.com/) | v5.1 | İctimai mülkiyyət |
| [`ne/ne_10m_urban_areas.geojson`](ne/ne_10m_urban_areas.geojson) | 27.9 MB | [Natural Earth](https://www.naturalearthdata.com/) | v5.1 | İctimai mülkiyyət |
| [`nasa/gebco_08_rev_elev_21600x10800.png`](nasa/gebco_08_rev_elev_21600x10800.png) | 18.4 MB | [NASA Visible Earth (GEBCO_08)](https://visibleearth.nasa.gov/) | 2008 | İctimai mülkiyyət |
| [`etopo10/earth-topography-10arcmin.nc`](etopo10/earth-topography-10arcmin.nc) | 2.7 MB | [NOAA NCEI ETOPO1 · Fatiando a Terra](https://github.com/fatiando-data/earth-topography-10arcmin) | release v1 | İctimai mülkiyyət |
| [`geonames/package/cities.json`](geonames/package/cities.json) | 17.3 MB | [GeoNames (npm cities.json 1.1.67)](https://www.geonames.org/) | 2025 | CC BY 4.0 |
| [`dsk/2_4en.xls`](dsk/2_4en.xls) | 0.1 MB | [Azərbaycan Respublikasının Dövlət Statistika Komitəsi, cədvəl 2.4](https://www.stat.gov.az/source/demoqraphy/ap/) | 01.01.2026 | DSK-nın istifadə şərtləri |
| [`dsk/api/DT_AB_080.csv`](dsk/api/DT_AB_080.csv) | 7.3 KB | [Azərbaycan Respublikasının Dövlət Statistika Komitəsi, açıq data API, cədvəl DT_AB_080 (orta aylıq nominal əmək haqqı)](https://www.azstat.gov.az/AsisOpenDataApi/data?table_id=DT_AB_080&lang=az) | 2015–2025 | CC0 (opendata.az) |
| [`dsk/api/DT_AB_076.csv`](dsk/api/DT_AB_076.csv) | 5.5 KB | [Azərbaycan Respublikasının Dövlət Statistika Komitəsi, açıq data API, cədvəl DT_AB_076 (işsizlik səviyyəsi)](https://www.azstat.gov.az/AsisOpenDataApi/data?table_id=DT_AB_076&lang=az) | 2015–2025 | CC0 (opendata.az) |
| [`dsk/api/DT_BA_362.csv`](dsk/api/DT_BA_362.csv) | 9.7 KB | [Azərbaycan Respublikasının Dövlət Statistika Komitəsi, açıq data API, cədvəl DT_BA_362 (əhalinin gəlirləri, min manat)](https://www.azstat.gov.az/AsisOpenDataApi/data?table_id=DT_BA_362&lang=az) | 2015–2025 (API-də 2003-dən) | CC0 (opendata.az) |
| [`dsk/api/DT_BG_025.csv`](dsk/api/DT_BG_025.csv) | 8.5 KB | [Azərbaycan Respublikasının Dövlət Statistika Komitəsi, açıq data API, cədvəl DT_BG_025 (pərakəndə ticarət dövriyyəsi, min manat)](https://www.azstat.gov.az/AsisOpenDataApi/data?table_id=DT_BG_025&lang=az) | 2015–2025 (API-də 1991-dən) | CC0 (opendata.az) |
| [`dsk/api/DT_BE_039-118_002001.csv`](dsk/api/DT_BE_039-118_002001.csv) | 9.3 KB | [Azərbaycan Respublikasının Dövlət Statistika Komitəsi, açıq data API, cədvəllər DT_BE_039–DT_BE_118 (ərazilər üzrə əsas kapitala investisiyalar)](https://www.azstat.gov.az/AsisOpenDataApi/data?table_id=DT_BE_039&lang=az) | 2016–2025 | CC0 (opendata.az) |
| [`gb/AZE-ADM2.geojson`](gb/AZE-ADM2.geojson) | 0.5 MB | [geoBoundaries (mənbə: Wikipedia)](https://www.geoboundaries.org/) | build 2023-12-12; sınaq üçün, saytda istifadə olunmur | CC BY-SA 3.0 |
| [`etsn/azrbaycan_rayonlar.geojson`](etsn/azrbaycan_rayonlar.geojson) | 10.4 MB | [Azərbaycan Respublikasının Ekologiya və Təbii Sərvətlər Nazirliyi, Geodeziya və Kartoqrafiya Agentliyi](https://opendata.az/@azerbaycan-respublikasinin-ekologiya-ve-tebii-servetler-nazirliyi/azerbaycanin-rayonlari) | 22.07.2025 | CC BY |
| [`etsn/azrbaycann_hrlri_v_inzibati_razi_vahidlri.geojson`](etsn/azrbaycann_hrlri_v_inzibati_razi_vahidlri.geojson) | 2.0 MB | [Azərbaycan Respublikasının Ekologiya və Təbii Sərvətlər Nazirliyi, Geodeziya və Kartoqrafiya Agentliyi](https://opendata.az/@azerbaycan-respublikasinin-ekologiya-ve-tebii-servetler-nazirliyi/azerbaycanin-seherleri-ve-inzibati-erazi-vahidleri) | 22.07.2025 | CC BY |

## Lisenziyalar

Hər fayl öz mənbəyinin lisenziyası ilədir (cədvəldə). Bu repo-nun özünün ayrıca lisenziyası yoxdur. İstifadə edərkən mənbəni göstərin: Ekologiya və Təbii Sərvətlər Nazirliyi (CC BY, opendata.az), GeoNames (CC BY 4.0), geoBoundaries və Wikipedia (CC BY-SA 3.0), Azərbaycan Respublikasının Dövlət Statistika Komitəsi (`dsk/api/`: açıq data, CC0). Natural Earth, NASA Visible Earth və NOAA ETOPO dataları ictimai mülkiyyətdir.

`etsn/` faylları dövlətin açıq məlumat portalından (opendata.az) endirilib: rayon sərhədləri və yaşayış məntəqələri, rəsmi.

`dsk/api/` faylları DSK-nın açıq data API-sindən (`https://www.azstat.gov.az/AsisOpenDataApi/data?table_id=<cədvəl>&lang=az`) 04.12.2026-da alınıb. API JSON qaytarır; fayl onun CSV formasıdır: hər DSK bəndi üçün bir sətir (`level_1_id`, bəndin adı, illər üzrə qiymət; DSK rəqəm vermirsə xana boşdur). Rəqəmlər API-dəki kimidir.

- `DT_AB_080.csv`, `DT_AB_076.csv`: cədvəl bütövdür (API 2015–2025 verir).
- `DT_BA_362.csv`, `DT_BG_025.csv`: yalnız 2015–2025 illəri götürülüb.
- `DT_BE_039-118_002001.csv`: DSK investisiyanı hər ərazi üçün ayrıca cədvəldə verir (DT_BE_039 Bakı … DT_BE_118 Salyan: Naxçıvandan kənar 67 şəhər və rayon, 12 iqtisadi rayon və Naxçıvan MR, 80 cədvəl). Faylda hər cədvəldən bir sətir var, bənd `002001`: əsas kapitala yönəldilmiş investisiyalar, min manat. Sütunlar: `table_id`, cədvəlin adından ərazi, `level_1_id`, 2016–2025.

## Versiyalar

Hər versiya bir commit-dir. `cenpo` repo-sundakı `data/manifest.json` konkret commit-ə bağlanır (`base_url`) və hər faylın sha256-ını saxlayır, ona görə köhnə versiyalar da həmişə endirilir. Fayl dəyişəndə və ya yeni fayl əlavə olunanda yeni commit edilir və manifest yenilənir. Tarixçə yenidən yazılmır (force push yoxdur), köhnə fayllar silinmir.

| Versiya | Commit | Tarix | Tərkib |
|---|---|---|---|
| v1 | `53976a3` | 04.12.2026 | 12 fayl, 137 MB |
| v2 | `46bce93` | 04.12.2026 | v1 + ETSN-in rayon sərhədləri və yaşayış məntəqələri (14 fayl, 149 MB) |
| v3 | `bf866ed` | 04.12.2026 | v2 + DSK açıq data: əmək haqqı və işsizlik cədvəlləri (16 fayl, 149 MB) |
| v4 | `066587a` | 04.12.2026 | v3 + DSK açıq data: əhalinin gəlirləri, pərakəndə ticarət, investisiyalar (19 fayl, 149 MB) |
