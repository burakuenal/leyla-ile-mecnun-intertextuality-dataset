# *Leyla ile Mecnun* Intertextuality & Multiverse Open Dataset (2011–2026)

> **Language / Dil:** **English** | [Türkçe Sürüm için tıklayın (`README.tr.md`)](README.tr.md)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![ORCID](https://img.shields.io/badge/ORCID-0000--0002--8661--9300-A6CE39.svg)](https://orcid.org/0000-0002-8661-9300)
[![DOI](https://zenodo.org/badge/github/1512507700.svg)](https://doi.org/10.5281/zenodo.25662304)
[![Episodes Verified](https://img.shields.io/badge/TRT%201%20Episodes-104%2F104%20(100%25)-blue.svg)](data/bolum_01_104_master_korpus.csv)
[![Coded Records](https://img.shields.io/badge/Verified%20Records-735%20(666%20Confirmed)-brightgreen.svg)](data/bolum_01_104_master_korpus.csv)

## Overview

This open research dataset provides the first complete, timestamp-verified, episode-by-episode scholarly corpus of intertextuality, ontological metalepsis, canonical crossovers, actor *ghosting*, literary references, and broadcast censorship euphemisms across the Turkish cult television series ***Leyla ile Mecnun*** (**TRT 1, 2011–2014, Episodes 1–104**; **Exxen, 2021–2023, Seasons 4–7 / Episodes 105–144**), together with its verified cross-series ecosystem (**2007–2026**).

The repository is structured bilingually (English and Turkish) to support two independent companion research tracks:
1. **Domestic Turkish Multiverse Track (`TR` + `Ortak`):** Turkish television serials (*Behzat Ç.*, *Çalgı Çengi*, *Ben de Özledim*, *Parmaklıklar Ardında*, *Hangimiz Sevmedik*, *Tuzlu Kahve*, *Gerçek Kesit*, *Uzaylı Zekiye*, *Ezel*, *Aşk-ı Memnu*, etc.), Yeşilçam & post-1990 Turkish cinema, classical-to-contemporary Turkish literature, Turkish music, RTÜK broadcast euphemisms, Burak Aksak’s 2018 novel, and the Exxen platform transition.
2. **Global Screen & Literary Intertextuality Track (`EN` + `Ortak`):** Foreign television series (*Lost* across 10 episodes, *Bob Ross*, *House M.D.*, *Star Trek*, *Teletubbies*, *Sherlock*, *Prison Break*, *Desperate Housewives*, *Narcos / Pablo Escobar*), Hollywood & world cinema (*The Matrix*, *Inception*, *A Clockwork Orange*, *The Godfather*, *The Third Man*, *Reservoir Dogs*, *A Nightmare on Elm Street*, *Kill Bill*, *Batman: 1989 & 2008 Jokers*, *Edward Scissorhands*), world literature & philosophy (*Dostoyevsky* across 7 confirmed episodes + Exxen, *Shakespeare* across 12+ scenes, *Saint-Exupéry*, *Marx*, *Kafka*, *Sartre*, *Orwell*, *Douglas Adams*, *Gogol*), visual art, comics, and global digital culture.

---

## Dataset Inventory

| File Path | Format | Rows | Scope & Description |
| :--- | :---: | :---: | :--- |
| [`data/bolum_01_104_master_korpus.csv`](data/bolum_01_104_master_korpus.csv) / [`.json`](data/bolum_01_104_master_korpus.json) | CSV & JSON | **711** (`644` Confirmed, `67` Tentative) | Complete master corpus across **all 104 TRT 1 episodes** (100% episode coverage, deep-linked YouTube timestamps). |
| [`data/korpus_tr_01_104.csv`](data/korpus_tr_01_104.csv) / [`.json`](data/korpus_tr_01_104.json) | CSV & JSON | **456** (`405` Confirmed, `51` Tentative) | Domestic Turkish & hybrid subset (`TR` + `Ortak`) supporting the Turkish-language study. |
| [`data/korpus_en_01_104.csv`](data/korpus_en_01_104.csv) / [`.json`](data/korpus_en_01_104.json) | CSV & JSON | **343** (`322` Confirmed, `21` Tentative) | Foreign & glocal subset (`EN` + `Ortak`) supporting the English-language international study. |
| [`data/dis_evren_ve_exxen_korpus.csv`](data/dis_evren_ve_exxen_korpus.csv) / [`.json`](data/dis_evren_ve_exxen_korpus.json) | CSV & JSON | **24** (`22` Confirmed, `2` Tentative) | Primary timestamp/visual audit of **9 official external & Exxen videos** (*Behzat Ç.* Ep. 32, *Çalgı Çengi × Behzat Ç.*, *Ben de Özledim* Ep. 1 finale, *Tuzlu Kahve* Ep. 10, *Hangimiz Sevmedik*, *İşler Güçler* Ep. 2, and 3 official `@EXXEN` compilations). |
| [`data/exxen_105_144_catalog.csv`](data/exxen_105_144_catalog.csv) / [`.json`](data/exxen_105_144_catalog.json) | CSV & JSON | **40** | Structured episode catalog of the **Exxen revival (Seasons 4–7 / Episodes 105–144, 2021–2023)**: titles, air dates, guest stars, and metaleptic notes. |
| [`data/trt1_playlist_104_metadata.json`](data/trt1_playlist_104_metadata.json) | JSON | **104** | Official TRT 1 YouTube archive metadata (video IDs, titles, durations, URLs). |
| [`raw_audits/`](raw_audits/) | JSON (13 files) | — | Raw block-by-block verification JSON logs (Ep. 21–104 + External/Exxen), including transparent negative-result records (`ozel_sorular_yok`). |
| [`docs/DATA_DICTIONARY.md`](docs/DATA_DICTIONARY.md) | Markdown | — | Bilingual (EN / TR) field definitions, coding rubric, and verification tiers. |
| [`docs/FORENSIC_AUDIT_NOTES.md`](docs/FORENSIC_AUDIT_NOTES.md) | Markdown | — | Bilingual methodological notes, secondary-literature cross-check log, and copyright/fair-use notice. |

---

## Key Quantitative Summary (TRT 1 Episodes 1–104, Confirmed `n = 644`)

| Media Category (`Ana_Kategori`) | Confirmed Total | Pure Domestic (`TR`) | Pure Foreign (`EN`) | Hybrid (`Ortak`) | Dominant Cultural Axis |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Literature, Poetry, Fairy Tales & Philosophy | 138 | 50 | 64 | 24 | Global & Domestic Balanced (`63.8%` EN+Hybrid) |
| Cinema & Film Culture | 119 | 34 | 78 | 7 | **Foreign / World Cinema (`65.5%` pure EN)** |
| Television Series & Broadcast Culture | 111 | 68 | 31 | 12 | **Domestic Turkish TV (`61.3%` pure TR)** |
| Music & Song Culture | 83 | 69 | 9 | 5 | **Domestic Turkish Music (`83.1%` pure TR)** |
| Comics, Gaming, Advertising & Pop Culture | 52 | 24 | 21 | 7 | Balanced |
| History, Visual Art, Science & Politics | 49 | 14 | 23 | 12 | Global & Historical (`71.4%` EN+Hybrid) |
| RTÜK Broadcast Censorship & Euphemisms | 46 | 37 | 3 | 6 | **Domestic Regulatory Regime (`80.4%` pure TR)** |
| Miscellaneous Popular Idioms & Tropes | 40 | 21 | 10 | 9 | Domestic Leaning |
| Pure Production-Internal Metafiction | 6 | 5 | 0 | 1 | Domestic Self-Reference |
| **Total (TRT 1 Episodes 1–104)** | **644** | **322** | **239** | **83** | **50.0% Pure TR / 37.1% Pure EN / 12.9% Hybrid** |

*(In addition, `67` tentative/associative TRT 1 records are preserved transparently with `Dogrulama_Durumu = "Şüpheli"` and excluded from confirmed totals; `24` external crossover & Exxen records [`22` Confirmed, `2` Tentative] are stored separately in `dis_evren_ve_exxen_korpus.csv`.)*

---

## Quick Start (Python / Pandas)

```python
import pandas as pd

# Load all 711 TRT 1 records (Episodes 1-104)
df = pd.read_csv("data/bolum_01_104_master_korpus.csv")

# Filter to confirmed records only (n = 644)
confirmed = df[df["Dogrulama_Durumu"] == "Kesin"]
print(confirmed.groupby(["Ana_Kategori", "Makale_Hatti"]).size().unstack(fill_value=0))
```

---

## Copyright, Fair Use & Peer-Review Policy

- **License:** All original annotations, structured datasets, schemas, and documentation are released under **[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE)**.
- **Strict Copyright Compliance:** This repository contains **only** structured academic metadata, timestamps, analytical codes, and brief quotation excerpts strictly for scholarly verification and criticism (Turkish Law No. 5846 / international academic fair use). **No video files, no full episode transcripts/subtitles, and no third-party copyrighted PDF articles are hosted here.**
- **Double-Blind Peer Review:** Unpublished article manuscripts are intentionally excluded from this repository until after peer review and publication.

---

## How to Cite

GitHub renders citation buttons automatically from [`CITATION.cff`](CITATION.cff).

**APA 7:**
> Ünal, B. (2026). *Leyla ile Mecnun Intertextuality and Multiverse Open Dataset (2011–2026)* (Version 1.0.1) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25662304 (GitHub: https://github.com/burakuenal/leyla-ile-mecnun-intertextuality-dataset)

**Author:** Burak Ünal — Sakarya University, Institute of Social Sciences | ORCID: [0000-0002-8661-9300](https://orcid.org/0000-0002-8661-9300)
