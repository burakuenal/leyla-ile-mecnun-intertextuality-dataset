# *Leyla ile Mecnun* Metinlerarasılık ve Çoklu Evren Açık Veri Seti (2011–2026)

> **Dil / Language:** [English Version (`README.md`)](README.md) | **Türkçe**

[![Lisans: CC BY 4.0](https://img.shields.io/badge/Lisans-CC%20BY%204.0-lightgrey.svg)](LICENSE)
[![ORCID](https://img.shields.io/badge/ORCID-0000--0002--8661--9300-A6CE39.svg)](https://orcid.org/0000-0002-8661-9300)
[![DOI](https://zenodo.org/badge/github/1512507700.svg)](https://doi.org/10.5281/zenodo.25662304)
[![Taranan Bölüm](https://img.shields.io/badge/TRT%201%20B%C3%B6l%C3%BCmleri-104%2F104%20(%25100)-blue.svg)](data/bolum_01_104_master_korpus.csv)
[![Doğrulanmış Kayıt](https://img.shields.io/badge/Toplam%20Kay%C4%B1t-735%20(666%20Kesin)-brightgreen.svg)](data/bolum_01_104_master_korpus.csv)

## Genel Bakış

Bu açık akademik veri seti, Türk televizyon tarihinin kült yapımı ***Leyla ile Mecnun*** dizisinin **TRT 1 dönemindeki 104 bölümünün tamamı (2011–2014)**, **Exxen dönemindeki 40 bölümlük kataloğu ve resmî derlemeleri (2021–2023, 105–144. bölümler)** ile dizinin dış Türk dizileriyle kurduğu **kanonik çaprazlamalar ve oyuncu hayaletlemeleri (2007–2026)** için oluşturulmuş ilk tam zaman damgalı, doğrulanabilir açık veri arşividir.

Depo, biri Türkçe (yerli çoklu evren) diğeri İngilizce (küresel/yabancı ekran ve edebiyat metinlerarasılığı) olmak üzere **birbirinden bağımsız iki akademik makale hattını** destekleyecek biçimde **çift dilli (Türkçe / İngilizce)** tasarlanmıştır:
1. **Yerli Çoklu Evren Hattı (`TR` + `Ortak`):** Türk dizileri (*Behzat Ç.*, *Çalgı Çengi*, *Ben de Özledim*, *Parmaklıklar Ardında*, *Hangimiz Sevmedik*, *Tuzlu Kahve*, *Gerçek Kesit*, *Uzaylı Zekiye*, *Ezel*, *Aşk-ı Memnu* vb.), Yeşilçam ve 1990 sonrası Türk sineması, klasik ve modern Türk edebiyatı (Fuzûlî, Oğuz Atay, Sait Faik, Attilâ İlhan, Turgut Uyar, Edip Cansever, Cemal Süreya, Nilgün Marmara, İhsan Oktay Anar, Metin Üstündağ vb.), Türk müziği, RTÜK örtmece poetikası, Burak Aksak’ın 2018 romanı ve Exxen geçişi.
2. **Küresel Ekran ve Dünya Edebiyatı Hattı (`EN` + `Ortak`):** Yabancı diziler (*Lost* 10 bölüm / 16 kayıt, *Bob Ross*, *House M.D.*, *Star Trek*, *Teletubbies*, *Sherlock*, *Prison Break*, *Desperate Housewives*, *Narcos / Pablo Escobar*), Hollywood ve dünya sineması (*The Matrix*, *Inception*, *A Clockwork Orange*, *The Godfather*, *The Third Man*, *Reservoir Dogs*, *A Nightmare on Elm Street*, *Kill Bill*, *1989 & 2008 Joker*, *Edward Scissorhands*), dünya edebiyatı ve felsefesi (*Dostoyevski* 7 kesin bölüm + Exxen, *Shakespeare* 12+ sahne, *Saint-Exupéry*, *Marx*, *Kafka*, *Sartre*, *Orwell*, *Douglas Adams*, *Gogol*), görsel sanat, çizgi roman ve dijital kültür.

---

## Veri Dosyaları Envanteri

| Dosya Yolu | Biçim | Satır Sayısı | Kapsam ve Açıklama |
| :--- | :---: | :---: | :--- |
| [`data/bolum_01_104_master_korpus.csv`](data/bolum_01_104_master_korpus.csv) / [`.json`](data/bolum_01_104_master_korpus.json) | CSV & JSON | **711** (`644` Kesin, `67` Şüpheli) | **1–104. TRT 1 bölümlerinin tamamını** kapsayan ana korpus (%100 bölüm kapsamı, doğrudan zaman damgalı YouTube bağlantıları). |
| [`data/korpus_tr_01_104.csv`](data/korpus_tr_01_104.csv) / [`.json`](data/korpus_tr_01_104.json) | CSV & JSON | **456** (`405` Kesin, `51` Şüpheli) | Türkçe makale hattı için yerli ve ortak alt küme (`TR` + `Ortak`). |
| [`data/korpus_en_01_104.csv`](data/korpus_en_01_104.csv) / [`.json`](data/korpus_en_01_104.json) | CSV & JSON | **343** (`322` Kesin, `21` Şüpheli) | İngilizce uluslararası makale hattı için yabancı ve küyerel alt küme (`EN` + `Ortak`). |
| [`data/dis_evren_ve_exxen_korpus.csv`](data/dis_evren_ve_exxen_korpus.csv) / [`.json`](data/dis_evren_ve_exxen_korpus.json) | CSV & JSON | **24** (`22` Kesin, `2` Şüpheli) | **9 resmî dış evren ve `@EXXEN` videosunun** zaman damgalı/görsel doğrulaması (*Behzat Ç.* 32. blm, *Çalgı Çengi × Behzat Ç.*, *Ben de Özledim* 1. blm, *Tuzlu Kahve* 10. blm, *Hangimiz Sevmedik*, *İşler Güçler* 2. blm ve 3 resmî Exxen derlemesi). |
| [`data/exxen_105_144_catalog.csv`](data/exxen_105_144_catalog.csv) / [`.json`](data/exxen_105_144_catalog.json) | CSV & JSON | **40** | **Exxen dönemi (4–7. sezon / 105–144. bölümler, 2021–2023)** yapılandırılmış bölüm, tarih, konuk oyuncu ve üstkurmaca kataloğu. |
| [`data/trt1_playlist_104_metadata.json`](data/trt1_playlist_104_metadata.json) | JSON | **104** | Resmî TRT 1 YouTube arşivinin 104 bölümlük temel üstverisi (video ID, başlık, süre, URL). |
| [`raw_audits/`](raw_audits/) | JSON (13 dosya) | — | 21–104. bölüm ve dış/Exxen videolarının ham doğrulama kayıtları; bulunamayan sahneleri belgeleyen şeffaf `ozel_sorular_yok` günlükleri dâhil. |
| [`docs/DATA_DICTIONARY.md`](docs/DATA_DICTIONARY.md) | Markdown | — | Çift dilli (TR / EN) sütun sözlüğü, kodlama kuralları ve doğrulama düzeyleri. |
| [`docs/FORENSIC_AUDIT_NOTES.md`](docs/FORENSIC_AUDIT_NOTES.md) | Markdown | — | Yöntem notları, ikincil literatür çapraz doğrulama özeti ve telif/adil kullanım bildirimi. |

---

## Temel Nicel Özet (TRT 1, 1–104. Bölümler — Kesin `n = 644`)

| Ana Kategori (`Ana_Kategori`) | Kesin Toplam | Saf Yerli (`TR`) | Saf Yabancı (`EN`) | Melez (`Ortak`) | Baskın Kültürel Eksen |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Edebiyat, Şiir, Masal ve Felsefe | 138 | 50 | 64 | 24 | Küresel + Yerli Dengeli |
| Sinema ve Film Kültürü | 119 | 34 | 78 | 7 | **Yabancı / Dünya Sineması (%65,5 saf EN)** |
| TV Dizisi ve Televizyon Kültürü | 111 | 68 | 31 | 12 | **Yerli Türk Dizisi Ekosistemi (%61,3 saf TR)** |
| Müzik ve Şarkı Kültürü | 83 | 69 | 9 | 5 | **Yerli Müzik / Arabesk (%83,1 saf TR)** |
| Çizgi Roman, Oyun, Reklam ve Popüler Kültür | 52 | 24 | 21 | 7 | Dengeli |
| Tarih, Sanat, Siyaset ve Mekân | 49 | 14 | 23 | 12 | Küresel + Tarihsel |
| RTÜK / Yayın Sansürü ve Örtmece | 46 | 37 | 3 | 6 | **Yerli Yayın Rejimi (%80,4 saf TR)** |
| Popüler Kültür ve Diğer | 40 | 21 | 10 | 9 | Yerli Ağırlıklı |
| Üstkurmaca ve Dördüncü Duvar (Saf Yapım İçi) | 6 | 5 | 0 | 1 | Yerli Öz-Gönderge |
| **Toplam (TRT 1, 1–104. Bölümler)** | **644** | **322** | **239** | **83** | **%50,0 TR / %37,1 EN / %12,9 Ortak** |

---

## Telif Hakkı, Adil Kullanım ve Kör Hakemlik Politikası

- **Lisans:** Bu depodaki tüm yapılandırılmış veri setleri, kodlamalar ve belgeler **[Creative Commons Attribution 4.0 International (CC BY 4.0)](LICENSE)** lisansı altında açık erişime sunulmuştur.
- **Telif Güvenliği (5846 Sayılı FSEK & Akademik Alıntı İlkesi):** Depo yalnızca bilimsel inceleme, doğrulama ve eleştiri amacıyla hazırlanmış yapılandırılmış üstveri, zaman damgaları ve kısa alıntı parçacıkları içerir. **Hiçbir video dosyası, tam bölüm altyazısı/transkripti veya üçüncü taraf yayıncılara ait tam metin PDF makale bu depoda barındırılmaz.**
- **Kör Hakemlik Güvenliği:** Değerlendirme sürecindeki makale tam metinleri, hakemlik süreci tamamlanıp yayımlanana kadar bu açık depoya dâhil edilmemiştir.

---

## Atıf Bilgisi

GitHub, [`CITATION.cff`](CITATION.cff) dosyası üzerinden otomatik atıf bloğu üretmektedir.

**APA 7 (Türkçe):**
> Ünal, B. (2026). *Leyla ile Mecnun Intertextuality and Multiverse Open Dataset (2011–2026)* (Sürüm 1.0.1) [Veri seti]. Zenodo. https://doi.org/10.5281/zenodo.25662304 (GitHub: https://github.com/burakuenal/leyla-ile-mecnun-intertextuality-dataset)

**Yazar:** Burak Ünal — Sakarya Üniversitesi, Sosyal Bilimler Enstitüsü | ORCID: [0000-0002-8661-9300](https://orcid.org/0000-0002-8661-9300)
