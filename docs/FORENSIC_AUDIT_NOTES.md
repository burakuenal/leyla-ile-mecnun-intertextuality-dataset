# Forensic Audit & Methodology Notes / Adli Doğrulama ve Yöntem Notları

## English Summary

### 1. Verification Protocol
- **Episodes 1–20 (`245` records):** Full chronological audit of `24,990` timestamped Turkish subtitle segments from the official TRT 1 YouTube archive (`@leylailemecnundizisitrt`).
- **Episodes 21–104 (`466` records: `399` Confirmed, `67` Tentative):** Full transcript screening paired with direct visual-frame inspection for posters, books, costumes, on-screen Russian subtitles, props, and chroma-key breaks.
- **External Crossovers & Exxen Compilations (`24` records: `22` Confirmed, `2` Tentative):** Direct timestamp and visual/audio verification of 9 official YouTube videos (*Behzat Ç.* Ep. 32, *Çalgı Çengi × Behzat Ç.*, *Ben de Özledim* Ep. 1 finale revelation, *Tuzlu Kahve* Ep. 10, *Hangimiz Sevmedik*, *İşler Güçler* Ep. 2, and 3 official `@EXXEN` compilations).
- **Exxen Seasons 4–7 (Episodes 105–144):** Because full episodes sit behind Exxen’s subscription paywall, this era is transparently kept out of the 1–104 quantitative counts and documented via [`data/exxen_105_144_catalog.csv`](../data/exxen_105_144_catalog.csv) and verified `@EXXEN` compilation records.

### 2. Transparent Negative Verification (`ozel_sorular_yok`)
A core methodological principle of this dataset is **anti-hallucination transparency**. Every raw block file in [`raw_audits/`](../raw_audits/) logs `ozel_sorular_yok` entries for secondary-literature claims (e.g., İbiş 2025; Zengin 2021) or fan attributions that did **not** appear in the official YouTube copies audited:
- **Corrected Episode Attributions:** *The Sixth Sense* confirmed in **Ep. 2 `[1:09:32]`** (not Ep. 3); *House M.D.* confirmed in **Ep. 4 `[40:40]`** & **Ep. 102 `[35:15]`** (absent in Ep. 24); *The Matrix* Morpheus/pill parody confirmed in **Ep. 5 `[34:28–45:55]`** (Ep. 10 `[1:13:04]` contains only the structural dilemma); *İffet* split resolved (**Ep. 30 `[12:40]`** car-window contract vs. **Ep. 34 `[1:13:01]`** burning-jacket taxi gag).
- **Verified Negative Checks (`YOK` in Audited Official Copies):** *Martin Luther King Jr. / "I Have a Dream"* (Ep. 44 & overall 1–104), *Desperado* (Ep. 63), *Şubat* explicit dialogue mention (Ep. 67), *The Ring / Samara* (Ep. 73), *Lale Devri* (Ep. 75), *Alexander Graham Bell* (Ep. 90), *Çocuklar Duymasın / Havuç*, *Çiçek Abbas*, *Zeki Müren*, *The Truman Show*, and explicit *Leyla ile Mecnun* ghosting in *İşler Güçler* Ep. 2 (Ahmet Mümtaz Taylan plays an unnamed bus driver). Possible reasons include TV-to-YouTube broadcast edits or episode-number drift; these items are transparently flagged rather than assumed.

---

## Türkçe Özet

### 1. Doğrulama Protokolü
- **1–20. Bölümler (`245` kayıt):** Resmî TRT 1 YouTube arşivinden (`@leylailemecnundizisitrt`) `24.990` zaman damgalı Türkçe altyazı satırının satır satır denetimi.
- **21–104. Bölümler (`466` kayıt: `399` Kesin, `67` Şüpheli):** Tam Türkçe transkript taraması ve kritik anlarda doğrudan görsel kare doğrulaması (posterler, kitap kapakları, kostümler, Rusça altyazılar, dekorlar).
- **Dış Evren & Exxen Derlemeleri (`24` kayıt: `22` Kesin, `2` Şüpheli):** 9 resmî YouTube videosunun (*Behzat Ç.* 32. blm, *Çalgı Çengi × Behzat Ç.*, *Ben de Özledim* 1. blm, *Tuzlu Kahve* 10. blm, *Hangimiz Sevmedik*, *İşler Güçler* 2. blm ve 3 resmî `@EXXEN` derlemesi) zaman damgalı görsel/sesli doğrulaması.
- **Exxen 4–7. Sezonlar (105–144. Bölümler):** Tam bölümler abonelik duvarı arkasında olduğundan 1–104 nicel tablolarından ayrı tutulmuş; [`data/exxen_105_144_catalog.csv`](../data/exxen_105_144_catalog.csv) kataloğu ve resmî `@EXXEN` kesitleriyle belgelenmiştir.

### 2. Şeffaf Negatif Doğrulama (`ozel_sorular_yok`)
[`raw_audits/`](../raw_audits/) altındaki her ham doğrulama dosyası, incelenen resmî YouTube kopyalarında bulunamayan ikincil literatür iddialarını `durum: "YOK"` biçiminde şeffafça kayıt altına alır:
- **Düzeltilen Bölüm Atıfları:** *Altıncı His* **Ep 2 `[1:09:32]`**; *Dr. House* **Ep 4 `[40:40]`** & **Ep 102 `[35:15]`** (Ep 24’te yok); *The Matrix* hap parodisi **Ep 5 `[34:28–45:55]`**; *İffet* ayrımı (**Ep 30 `[12:40]`** araba camı sözleşmesi ve **Ep 34 `[1:13:01]`** ceket yakma).
- **Resmî YouTube Kopyasında `YOK` Çıkanlar:** *Martin Luther King Jr. / Erdali* (Ep 44), *Desperado* (Ep 63), *Şubat* açık anması (Ep 67), *The Ring / Samara* (Ep 73), *Lale Devri* (Ep 75), *Graham Bell* (Ep 90), *Çocuklar Duymasın / Havuç*, *Çiçek Abbas*, *Zeki Müren*, *The Truman Show* ve *İşler Güçler* 2. bölümdeki Ahmet Mümtaz Taylan sahnesinde açık *L&M* hayaletlemesi (adsız İETT şoförü olarak yer alır).
