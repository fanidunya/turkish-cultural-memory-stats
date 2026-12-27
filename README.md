# Fanidunya Turkish Cultural Memory Summary Dataset

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25697400.svg)](https://doi.org/10.5281/zenodo.25697400)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Source Archive](https://img.shields.io/badge/Archive-fanidunya.com-1f4e5f.svg)](https://fanidunya.com)

> **EN:** Open, aggregated summary statistics from **[Fanidunya](https://fanidunya.com)** — an independent, source-verified Turkish digital cultural memory archive documenting **11,498** notable deceased figures across cinema, literature, music, theater, sports, science, politics, and Ottoman and modern Turkish history.
>
> **TR:** Türkiye'nin bağımsız ve kaynak odaklı dijital kültürel hafıza arşivi **[Fanidunya](https://fanidunya.com)** tarafından derlenen, **11.498** yayımlanmış profili kapsayan açık özet istatistik veri setidir.

---

## Snapshot Overview (2026-12-27)

| Metric | Count |
| :--- | ---: |
| Published profiles ([fanidunya.com/kesfet](https://fanidunya.com/kesfet)) | **11,498** |
| Profiles with verified death date (378–2026) | **11,473** |
| Profiles with birth date | **11,272** |
| Profiles with burial place record | **7,137** |
| Profiles with publicly verified cause of death | **758** |
| Major cemeteries indexed (≥ 10 records) | **61** |
| Turkish birth provinces indexed | **81** |
| Cultural & historical categories | **18** |
| Distinct death years covered | **458** |

---

## Files Included

All tabular files use UTF-8 encoding with standard CSV headers and are formally described in [`datapackage.json`](./datapackage.json).

| File | Rows | Description | Live Hub |
| :--- | ---: | :--- | :--- |
| [`data/cemeteries_summary.csv`](./data/cemeteries_summary.csv) | 61 | Major cemeteries with ≥ 10 sourced burial records, city, and profile counts | [fanidunya.com/mezarliklar](https://fanidunya.com/mezarliklar) |
| [`data/birth_cities_summary.csv`](./data/birth_cities_summary.csv) | 81 | Distribution of notable figures across all 81 Turkish birth provinces | [fanidunya.com/sehirler](https://fanidunya.com/sehirler) |
| [`data/categories_summary.csv`](./data/categories_summary.csv) | 18 | Profile counts across 18 cultural, artistic, scientific, and historical domains | [fanidunya.com/kategoriler](https://fanidunya.com/kategoriler) |
| [`data/death_years_summary.csv`](./data/death_years_summary.csv) | 458 | Annual profile counts by death year (378–2026) | [fanidunya.com/yillar](https://fanidunya.com/yillar) |
| [`data/verified_causes_summary.csv`](./data/verified_causes_summary.csv) | 11 | Aggregated counts of causes of death verified via national/institutional sources | [fanidunya.com/olum-nedenleri](https://fanidunya.com/olum-nedenleri) |
| [`data/archive_overview.json`](./data/archive_overview.json) | 1 | Machine-readable snapshot overview and dataset metadata | [fanidunya.com](https://fanidunya.com) |

---

## Highlights from the Dataset

### Top 10 Cemeteries by Sourced Burial Records
| # | Cemetery | City | Profiles |
| :-: | :--- | :--- | ---: |
| 1 | [Zincirlikuyu Mezarlığı](https://fanidunya.com/mezarlik/zincirlikuyu-mezarligi) | İstanbul | 991 |
| 2 | [Karacaahmet Mezarlığı](https://fanidunya.com/mezarlik/karacaahmet-mezarligi) | İstanbul | 712 |
| 3 | [Cebeci Asri Mezarlığı](https://fanidunya.com/mezarlik/cebeci-asri-mezarligi) | Ankara | 534 |
| 4 | [Karşıyaka Mezarlığı](https://fanidunya.com/mezarlik/karsiyaka-mezarligi) | İzmir | 509 |
| 5 | [Edirnekapı Şehitliği](https://fanidunya.com/mezarlik/edirnekapi-sehitligi) | İstanbul | 202 |
| 6 | [Feriköy Mezarlığı](https://fanidunya.com/mezarlik/ferikoy-mezarligi) | İstanbul | 196 |
| 7 | [Aşiyan Mezarlığı](https://fanidunya.com/mezarlik/asiyan-mezarligi) | İstanbul | 145 |
| 8 | [Sahrayıcedid Mezarlığı](https://fanidunya.com/mezarlik/sahrayicedid-mezarligi) | İstanbul | 82 |
| 9 | [Merkezefendi Mezarlığı](https://fanidunya.com/mezarlik/merkezefendi-mezarligi) | İstanbul | 76 |
| 10 | [Gölbaşı Mezarlığı](https://fanidunya.com/mezarlik/golbasi-mezarligi) | Ankara | 72 |

### Top 10 Birth Provinces
| # | Province | Profiles |
| :-: | :--- | ---: |
| 1 | [İstanbul](https://fanidunya.com/sehir/istanbul) | 2,533 |
| 2 | [Ankara](https://fanidunya.com/sehir/ankara) | 380 |
| 3 | [İzmir](https://fanidunya.com/sehir/izmir) | 326 |
| 4 | [Trabzon](https://fanidunya.com/sehir/trabzon) | 192 |
| 5 | [Bursa](https://fanidunya.com/sehir/bursa) | 168 |
| 6 | [Adana](https://fanidunya.com/sehir/adana) | 158 |
| 7 | [Konya](https://fanidunya.com/sehir/konya) | 131 |
| 8 | [Erzurum](https://fanidunya.com/sehir/erzurum) | 118 |
| 9 | [Kayseri](https://fanidunya.com/sehir/kayseri) | 118 |
| 10 | [Rize](https://fanidunya.com/sehir/rize) | 118 |

### Top 10 Cultural & Historical Categories
| Category | Slug | Profiles |
| :--- | :--- | ---: |
| [Siyaset](https://fanidunya.com/kategori/siyaset) | `siyaset` | 4,543 |
| [Edebiyat](https://fanidunya.com/kategori/edebiyat) | `edebiyat` | 2,076 |
| [Sinema](https://fanidunya.com/kategori/sinema) | `sinema` | 1,408 |
| [Bilim](https://fanidunya.com/kategori/bilim) | `bilim` | 1,295 |
| [Müzik](https://fanidunya.com/kategori/muzik) | `muzik` | 758 |
| [Basın ve Medya](https://fanidunya.com/kategori/basin-ve-medya) | `basin-ve-medya` | 699 |
| [Askerî Tarih](https://fanidunya.com/kategori/askeri-tarih) | `askeri-tarih` | 681 |
| [Futbol](https://fanidunya.com/kategori/futbol) | `futbol` | 593 |
| [Hukuk](https://fanidunya.com/kategori/hukuk) | `hukuk` | 547 |
| [Yeşilçam](https://fanidunya.com/kategori/yesilcam) | `yesilcam` | 503 |

---

## Editorial Standards, Scope & Ethics

* **Aggregates only:** This repository publishes **aggregated summary tables and canonical links only**. Full editorial biographies, portrait media, and private editorial records are not redistributed here.
* **Strict verification:** Under [Fanidunya Editorial Principles](https://fanidunya.com/yayin-ilkeleri), birth dates, death dates, and causes of death are never guessed. A cause of death is marked publicly verified only when explicitly confirmed by reliable national news agencies, national publications, or official institutions; unconfirmed records remain undisclosed.
* **Corrections & transparency:** Data corrections or source suggestions can be submitted via [fanidunya.com/iletisim](https://fanidunya.com/iletisim).

---

## Citation

This dataset is released under **[CC BY 4.0](./LICENSE)**. If you use these statistics in academic research, data journalism, visualizations, or software, please cite:

> Fanidunya Editorial Archive (2026). *Fanidunya Turkish Cultural Memory Summary Dataset* (Version 2026.12) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25697400

* Latest version DOI (all versions): `10.5281/zenodo.25697400`
* Version `2026.12` DOI: `10.5281/zenodo.25697401`
* Zenodo record: https://zenodo.org/records/25697401

Machine-readable citation metadata is available in [`CITATION.cff`](./CITATION.cff).

## Related Links

* Website: https://fanidunya.com
* Editorial Principles: https://fanidunya.com/yayin-ilkeleri
* Interactive Map: https://fanidunya.com/harita
* AI / Machine-Readable Overview: https://fanidunya.com/llms.txt
* Zenodo DOI: https://doi.org/10.5281/zenodo.25697400
* LinkedIn: https://www.linkedin.com/company/fanidunya
* X: https://x.com/fanidunyacom
