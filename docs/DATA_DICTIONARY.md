# Bilingual Data Dictionary / Çift Dilli Veri Sözlüğü

## 1. Main TRT 1 Corpus Files (`bolum_01_104_master_korpus`, `korpus_tr_01_104`, `korpus_en_01_104`)

| Column / Sütun | Type | English Description | Türkçe Açıklama |
| :--- | :---: | :--- | :--- |
| `Kayit_ID` | String | Unique record identifier (`LM-0001`..`LM-0711`). | Benzersiz kayıt kimliği (`LM-0001`..`LM-0711`). |
| `Bolum_No` | Integer | Episode number (`1`–`104`) in the official TRT 1 broadcast/YouTube archive. | Resmî TRT 1 YouTube arşivindeki bölüm numarası (`1`–`104`). |
| `Sezon` | Integer | TRT 1 broadcast season (`1`: Ep. 1–20, `2`: Ep. 21–61, `3`: Ep. 62–104). | TRT 1 yayın sezonu (`1`: 1–20, `2`: 21–61, `3`: 62–104). |
| `Video_ID` | String | Official `@leylailemecnundizisitrt` YouTube video ID. | Resmî `@leylailemecnundizisitrt` YouTube video kimliği. |
| `Zaman_Damgasi` | String | Exact timestamp or range (`MM:SS` or `H:MM:SS`), or `GÖRSEL`/`BAŞLIK` for non-dialogue paratexts. | Kesin zaman damgası veya aralığı (`DD:SS` / `S:DD:SS`), diyalog dışı paratextler için `GÖRSEL`/`BAŞLIK`. |
| `Saniye` | Integer | Start time in seconds for deep-linking (empty for non-numeric markers). | Doğrudan atlama için başlangıç saniyesi. |
| `YouTube_Link` | URL | Deep-linked URL (`https://youtu.be/<id>?t=<sec>`) to verify the exact scene. | Sahneyi doğrudan açan zaman damgalı YouTube bağlantısı. |
| `Makale_Hatti` | Enum | Cultural/manuscript track: `TR` (domestic Turkish), `EN` (foreign/global), `Ortak` (hybrid/glocal). | Kültürel/makale hattı: `TR` (yerli), `EN` (yabancı/küresel), `Ortak` (melez/küyerel). |
| `Dogrulama_Durumu` | Enum | `Kesin` (confirmed explicit dialogue/visual evidence) vs. `Şüpheli` (associative/ambiguous; excluded from confirmed counts). | `Kesin` (açık diyalog/görsel kanıtlı) ve `Şüpheli` (çağrışım/belirsiz; kesin toplamların dışında tutulur). |
| `Ana_Kategori` | String | Normalized 9-class macro media category used in quantitative tables. | Nicel tablolarda kullanılan 9 sınıflı üst medya kategorisi. |
| `Kaynak_Evren` | String | Referenced source storyworld, author, film, TV series, song, or cultural entity. | Gönderme yapılan kaynak evren, yazar, film, dizi, şarkı veya kültürel öğe. |
| `Medya_Turu` | String | Fine-grained source medium label. | Ayrıntılı kaynak mecra etiketi. |
| `Temas_Turu` | String | Mode of intertextual/metaleptic contact (quotation, parody, visual paratext, ghosting, crossover, RTÜK euphemism, etc.). | Temas biçimi (doğrudan alıntı, parodi, görsel paratext, hayaletleme, crossover, RTÜK örtmecesi vb.). |
| `Somut_Alinti_veya_Gorsel_Sahne` | String | Brief verbatim Turkish quotation and/or concrete visual-frame description for verification. | Doğrulama amaçlı kısa birebir Türkçe replik ve/veya görsel kare betimlemesi. |
| `Aciklama` | String | Concise analytical note explaining narrative function. | Anlatısal işlevi açıklayan kısa analitik not. |
| `Kanit_Yontemi` | String | Verification method: `T` / `A+T` / `A` (Ep. 1–20 transcript/academic check), `T (Gemini Transkript)` or `T+G (Transkript + Görsel)` (Ep. 21–104). | Doğrulama yöntemi (transkript ve/veya görsel kare doğrulaması). |
| `Kaynak_Dosya` | String | Relative path to the audit source file within this repository. | Bu depo içindeki ham doğrulama dosyasının göreli yolu. |

---

## 2. External Crossovers & Official Exxen Clips (`dis_evren_ve_exxen_korpus`)

Includes `Kayit_ID` (`EXT-001`..`EXT-024`), `Video_Kodu` (`BehzatC_Ep32`, `CalgiCengi_BehzatC`, `BenDeOzledim_Ep01`, `TuzluKahve_Ep10`, `HangimizSevmedik`, `IslerGucler`, `Exxen_Kirecburnu`, `Exxen_Erdal`, `Exxen_Escobar`), `Zaman_Damgasi`, `Saniye`, `YouTube_Link`, `Makale_Hatti`, `Dogrulama_Durumu`, `Kaynak_Evren`, `Medya_Turu`, `Temas_Turu`, `Somut_Alinti_veya_Gorsel_Sahne`, and `Kisa_Aciklama`.

---

## 3. Exxen Revival Catalog (`exxen_105_144_catalog`)

| Column / Sütun | English Description | Türkçe Açıklama |
| :--- | :--- | :--- |
| `Genel_Bolum_No` | Overall series episode number (`105`–`144`). | Genel dizi bölüm numarası (`105`–`144`). |
| `Sezon` | Overall season (`4`–`7`; Exxen Seasons 1–4). | Genel sezon numarası (`4`–`7`; Exxen 1–4. sezon). |
| `Sezon_Ici_No` | Episode number within the season (`1`–`10`). | Sezon içi bölüm numarası (`1`–`10`). |
| `Bolum_Adi` | Official Turkish episode title. | Resmî Türkçe bölüm adı. |
| `Yayin_Tarihi` | Original Exxen release date (`YYYY-MM-DD`). | Exxen ilk yayın tarihi (`YYYY-AA-GG`). |
| `Konuk_Oyuncular` | Credited guest actors/musicians/director cameos. | Bölümün resmî konuk oyuncuları / müzisyenleri / yönetmen görünümü. |
| `Notlar` | Paratextual/intertextual metadata note. | Paratext / metinlerarası kısa not. |
