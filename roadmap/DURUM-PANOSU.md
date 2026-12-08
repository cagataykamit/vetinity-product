# Durum panosu

> **Son güncelleme:** 2026-12-08 04:00 (durum panosu oturumu; 03:50 yayını: güvenlik düzeltmesi, M7, kasa geniş düzen, rem ölçeği; koordinatör bildirimi). Tek bakışta neredeyiz: P0–P3 işleri, yürüyenler, onay ve dış yanıt bekleyenler.
> **Kaynak:** [backlog](../backlog/feature-backlog.md) + git. "Canlıda" = commit, canlı sürümün atası. Canlı (sunucuda okundu): API `b17a58cf` (2026-12-08 03:50), panel `main-MGCPZRJR.js` ve `styles-FOWSZCGQ.css` (FE main `2807fa33`, 2026-12-08 03:50), klinik sitesi `main-2CGNKZJK.js` (18:10), portal `main-ZOGX6TUK.js` (17:40). BE ve FE main origin'de. Son sürüm notu (2026-12-05'te belge deposu eşitlenmeden önce) origin'de [2026-11-30 yayın adayı](../release-notes/2026-11-30-denetim-kolayvet-kurucu.md); 12-01…12-03 yayınları koordinatörün iş sırası notunda (depo dışında); ürün belgeleri `C:\wt\main-docs` yerel main'de 27 commit ileride, origin'e gönderilmedi. Üç depoda main = origin = canlı (push edildi). Ekranlar canlıda denenmedi.
> **Güncelleme kuralı:** iş bitince, canlıya çıkınca ya da karar verilince bu dosya ve backlog'daki Durum satırı aynı dalda, ayrı commit'le güncellenir.

**Pilot klinik henüz canlıda değil** (kullanıcı, 2026-11-19). Kullanıcı E-vet aktarmasını canlıda kendisi denedi ve aktardı; pilot kliniğe henüz verilmedi. "Canlıda" etiketi kodun yayında olduğunu söyler, klinikte kullanıldığını değil.

Durum etiketleri: Canlıda · Canlıda (kısmen) · Main'de, canlıya çıkmadı · Dalda, birleşmedi · Geliştiriliyor · Karar bekliyor (kullanıcı) · Dış yanıt bekliyor · Planlandı · Araştırılacak · Ertelendi.

## Özet

| Öncelik | Toplam | Canlıda | Kısmen canlıda | Açık (yürüyen, karar, planlı, araştırılacak) | Ertelendi |
|---|---|---|---|---|---|
| P0 | 27 | 27 | 0 | 0 | 0 |
| P1 | 105 | 102 | 1 | 1 (MOBILE-002 geliştiriliyor) | 1 |
| P2 | 65 | 32 | 10 | 18 (8 planlı, 10 araştırılacak) | 5 |
| P3 | 11 | 0 | 1 | 9 (2 planlı, 7 araştırılacak) | 1 |

P4: 28 madde ve 5 ticari karar, rakipte olup bizde olmayanlar; kullanıcı önceliklendirecek (aşağıda [P4](#p4-şu-an-olmayanlar-28-madde-kullanıcı-önceliklendirecek)).

Backlog dışında yürüyen işler (E-vet aktarma düzeltmeleri, menü yolları, tasarım taslakları) aşağıda "Şu an yürüyenler"de.

## Şu an yürüyenler

| İş | Nerede | Durum | Not |
|---|---|---|---|
| E-vet pilot aktarma düzeltmeleri B1–B7 ([bulgular](../research/evet-pilot-aktarma-bulgulari-2026-11-14.md)) | BE `d56a01c5`, FE `9420ca94` | Canlıda (2026-11-14 02:40) | İkinci tur (ilerleme, yenileme, belirsiz hasta seçimi, atlananları indirme, kısa ad kuralı) BE `e0994451`, FE `5765fdc6` ile canlıda (2026-11-15 06:33). Kullanıcı aktarmayı yeniden deneyecek |
| Hasta sahibi mobil uygulaması (MOBILE-002) | FE main `fc24ebc0` (dal `feature/mobil-magaza` birleşti), portal canlıda | Geliştiriliyor | Web portalında davranış değişmez; yerel özellikler yalnız mağaza paketinde. Kalan: Firebase ve gerçek push, iOS (Mac), App Links, imzalı paket, mağaza kaydı |
| İlk hafta rehberi karşılama afişi (TIER-022) | FE main `9f49fb1c` (`feature/ilk-hafta-karsilama`) | Canlıda (2026-11-14 03:11) | Kart, karşılama afişi oldu; adımlara kısa ad ve simge |
| Tanıtım sitesinde e-belge bölümü (eski tasarım) | FE `feature/ozellikler-e-belge` (+3, 2026-11-12) | Dalda, birleşmedi | Aynı içerik C tasarımına uyarlanmış: `feature/tanitim-sitesi-c-e-belge`. C seçilirse bu dal gereksiz kalır (doğrulanmadı) |
| AI kota kararı (ADR-044 güncellemesi: her pakette kotalı AI, kullanıcı başına kota, ek kredi, pilotta Haiku ile erken deneme) | Ürün main (`docs/ai-kota` birleşti) | Karar verildi | Kod yok; Claude API hesabı kullanıcıda |
| Nilvera e-Fatura ticari senaryo | BE `6add514c`, panel `7b53100b` | Canlıda (2026-11-14 02:40) | Migration `AddEDocumentBuyerAnswer` canlı DB'de. Gerçek alıcı reddi akışı denenmedi |
| Birleşik kayıt modeli pilot öncesi dilimleri (RECORD-006, [ADR-043](../decisions/ADR-043-birlesik-klinik-kayit-modeli.md)) | BE `dc36b64d`, panel `da734556` | Canlıda (2026-11-15 03:35) | Gerekçeli iptal (yatış, aşı, tedavi), eşzamanlılık koruması, gerekçeli geç kayıt, hasta değişmezliği, görüntüleme geçmişi. 6 eklemeli migration; yedek 03:31. Kalan dilimler ADR-043'te; vital ölçümü HOSP-004 (P2) |
| Deneme kaydında kötüye kullanım önlemi (TRIAL) | BE `e0994451`, FE `5765fdc6`, ürün main | Canlıda (2026-11-15 06:33) | E-posta kodu, tek e-posta/vergi no kuralı ve Turnstile (anahtarlar 2026-11-16 gecesi girildi) çalışıyor |
| Kullanıcı dostu denetimi ([belge](../research/kullanici-dostu-denetim-2026-11-15.md)) | Ürün main (`docs/kullanici-dostu-denetim` birleşti) | Tamamlandı | Bulgular H1–H19, O4; düzeltmeler dalga dalga yapılıyor (aşağıda) |
| UX düzeltmeleri dalga 1 (H1–H19, O4) | BE `5f9a7307`, panel `5cb278f0` | Canlıda (2026-11-16 01:23) | Diyalogda Enter kaydeder, kaldırma onay ister, boş liste metinleri, ödeme al tek tıkla, Türkçe hata metinleri, müşteri telefonu yeni kayıtta zorunlu (H17), KVKK varsayılan metinleri klinik bilgisiyle dolar (H8), portalda iptal edilmiş aşı gösterilmez. Migration yok. |
| UX dalga 2 (O1 yerinde ekleme, O2 kaydedilmemiş değişiklik koruması, O3/B4 Kaydet hep etkin ve eksik alanlar gösterilir, O8 odak, Ctrl+Enter, kısayollar) | FE `7ad9e655` (`feature/ux-dalga2`) | Canlıda (2026-11-16 03:47) | Migration yok |
| Randevu iptalinde Geri al (B2), takvim hekim sütunları ve "Boş saat bul" (B1, taslak A) | BE `f0112187`, FE `7ad9e655` (`feature/randevu-iptal-geri-al`, `feature/takvim-izgara`) | Canlıda (2026-11-16 03:47) | Hekimli randevuda çakışma yalnız aynı hekim için. Migration yok |
| Muayene yazılanları tarayıcı taslağına kaydedilir, açılışta sürdürülsün mü sorulur (B3) | FE `7ad9e655` (`feature/muayene-taslak`) | Canlıda (2026-11-16 03:47) | Oturuma bağlı taslak; açık çıkışta silinir |
| UX 3. dalga (O5 tablette dokunma hedefi ve telefonda sabit Kaydet, O6 filtre korunur ve İptal geri döndürür, O7 paket dışı ve salt okunur nedenleri, O9 Bugün'den randevu al ve boş saat düğmeleri, O10 ücrette hizmet/ürün önerisi) | FE `7ad9e655` (`feature/ux-dalga3` birleşti) | Canlıda (2026-11-16 03:47) | Kısıtlı rollü hesapla ve paketi kilitli klinikle denenmedi |
| Aktarma doğrulama ekranı (taslak A) | FE `8e8b8d92` (`feature/aktarma-dogrulama-a`) | Canlıda (2026-11-15 20:53) | Sürüm notu main'de |
| Aktarma yükleme adımı (taslak B: her ekranda tek soru) ve E-vet aynı adlı hayvan ipucu | panel `5cb278f0` | Canlıda (2026-11-16 01:23) | Taslaklar `taslak/aktarma-yukleme` (A–D) |
| E-vet belirsiz hasta (doğum tarihi, aşı türü, mikroçip ile kendiliğinden bağlama; boş muayene geliş olarak; mükerrer anahtarına hekim, kilo, ateş) | BE `9930dd02`, panel `a41c7869` | Canlıda (2026-11-16 02:02) | Migration yok |
| Görsel hızlı düzeltmeler | Panel ve site `7fa375e8` (`feature/gorsel-hizli`) | Canlıda (2026-11-16 02:02) | |
| Virüs taraması (dosya yüklemeleri, ClamAV) | BE `f0112187` (`feature/virus-tarama`) | Canlıda (2026-11-16 03:47) | ClamAV 1.5.4 sunucuda çalışıyor, tarama açık, `/health/ready` 200 (sunucuda okundu). Gerçek dosya yüklenerek denenmedi; EICAR clamd'ye doğrudan gönderildi. [Kurulum](../operations/CLAMAV-KURULUM.md) |
| İlaç rehberi ve klinik başvuru bilgisi (ADR-049, REF-001, AI-105) | Ürün main (`docs/adr-049-klinik-basvuru` birleşti) | Tamamlandı (belgeler) | ADR-049 kabul edildi; DataVet benzeri ilaç rehberi; AI ayırıcı tanı desteği (karar 8). Bakanlığa ruhsatlı ürün listesi izin yazısı 2026-11-16'da CİMER'den "İstek" olarak gönderildi |
| KVKK metinleri v1.1 (köşeli parantezli alanlar kalktı, H8) | Ürün main (`docs/kvkk-yer-tutucu` birleşti) | Tamamlandı | Paneldeki varsayılan metinler 01:23 yayınında |
| Takvim ızgara taslağı | FE `taslak/takvim-izgara` | Karar verildi | Taslak A + "Boş saat bul" seçildi; canlıda (03:47) |
| Tanıtım sitesi yeni tasarım: C "Sıcak klinik" ve Özellikler'de e-belge bölümü | FE `bf166f4a` (`feature/tanitim-sitesi-c`, `feature/tanitim-sitesi-c-e-belge`) | Canlıda (2026-11-16 15:28) | `www` 200 (sunucuda okundu). Açık: `ux/tanitim-sitesi-tasarim.md` C'ye göre güncellenmedi. Eski `feature/ozellikler-e-belge` main'e alınmadı; yerine C dalı geçti |
| Hasta sahibi portalı ve portaldan randevu talebi tüm paketlerde, Temel dahil ([ADR-035](../decisions/ADR-035-paketler-ve-fiyat.md), kullanıcı kararı 2026-11-16) | BE `8cab1afe`, panel `43c2bff7` (`feature/portal-tum-paketler`) | Canlıda (2026-11-16 18:40) | Paket kapıları ileride yeniden kilitlemek için kodda kalır. Paket "Kimin için" metinleri düzeltildi |
| E-vet türü boş (Diğer) hastanın aşıları: tür aşılardan çıkarılır, çıkarılamazsa aşı uyarıyla gelir | BE `8cab1afe`, panel `43c2bff7` (`feature/evet-tur-asidan`) | Canlıda (2026-11-16 18:40) | |
| Aktarma notları paneli (taslak A): dosya notları partiye yazılır, sihirbazda satır satır panel | BE `8cab1afe`, panel `43c2bff7` (`feature/aktarma-notlari`) | Canlıda (2026-11-16 18:40) | Migration `AddImportBatchWarnings` (koordinatör bildirimi; canlı DB'de ben okumadım). `/health/ready` 200 |
| Aktarma geri alma süresi dolunca kesinleşir (2026-11-16'da 30 gün, 2026-11-17 22:50'den beri 15 gün), aktarma listesi sade | BE `6cda9ba7`, panel `3bdbb891` (`feature/geri-alma-15-gun`) | Canlıda (2026-11-17 22:50) | |
| Geçici SQL hatasında (kilitlenme, 1205) yeniden deneme ve komut DB'de RCSI ([ADR-050](../decisions/ADR-050-veritabani-okuma-surumleme-ve-gecici-hata.md)) | BE `b7afdfbf`; [işletim notu](../operations/veritabani-rcsi.md) | Canlıda (2026-11-16 22:38) | RCSI ayarını canlı DB'de ben okumadım (koordinatör bildirimi). `/health/ready` 200 |
| Takvim: planlı aşı katmanı, ayrıntı balonu, randevuyu pencerede açma, filtreler, ay görünümü | BE `d807f4bc`, panel `0c2ac5e7` (`feature/takvim-asi-katmani`) | Canlıda (2026-11-17 21:03) | |
| Eşzamanlılık açıkları: token yenileme, randevu çakışması, sınırlar | BE `d807f4bc`, panel `0c2ac5e7`, portal `main-IUS6NQD7.js` (`feature/eszamanlilik-aciklari`) | Canlıda (2026-11-17 21:03) | Migration `RefreshTokenRevokedAtConcurrencyToken` (yalnız model özeti, şema değişmez) |
| Aktarma geri almada kalan kayıtlar (adıyla, zincir hâlinde gruplu) ve kasa sayımında Ana kasa 500 hatası | BE `d807f4bc`, panel `0c2ac5e7` (`feature/geri-alma-kalan-kayitlar`, `fix/kasa-sayimi-kilit`) | Canlıda (2026-11-17 21:03) | |
| Güncelleme aktarması: kaynak kimliğiyle eşleme, bakiye farkı, önizleme özeti; aktarma satırı ve parti saklama kuralı ([ADR-051](../decisions/ADR-051-guncelleme-aktarmasi.md), kabul) | BE `6cda9ba7`, panel `3bdbb891` (`feature/guncelleme-aktarmasi`) | Canlıda (2026-11-17 22:50) | Migration `AddImportSourceLinks` uygulandı, yedek 22:50 (koordinatör bildirimi; DB'de ben okumadım). `/health/ready` 200 |
| Takvim yeniden tasarım ([belge](../ux/takvim-yeniden-tasarim.md)): ay doluluğu, açılıp kapanan sağ panel, aşı takviminde saat bilgisi | BE `0adbd22c`, panel `dffd1592` (`feature/takvim-yeniden-tasarim`) | Canlıda (2026-11-19 06:11) | Migration `AddVaccinationDueTimeSpecified` (koordinatör bildirimi; DB'de ben okumadım) |
| Bugün ekranında açık işler çipleri tıklanır (ücreti girilmemiş, önceki günden açık kalan gelişler) | BE `0adbd22c`, panel `dffd1592` (`feature/acik-isler-liste`) | Canlıda (2026-11-19 06:11) | |
| Bugün listesi sıkı tablo (taslak A): Muayeneye al, ücretsiz tamamlama uyarısı, satırda Ücret ekle | BE `0adbd22c`, panel `dffd1592` (`feature/bugun-liste-a`) | Canlıda (2026-11-19 06:11) | Migration `AddVisitNoChargeConfirmed` |
| e-Belge kes hazırlık listesi (taslak A): önizlemede eksik klinik ayarları liste olarak; VKN/TCKN zorunlu (kullanıcı kararı 2026-11-19) | BE `0adbd22c`, panel `dffd1592` (`feature/ebelge-hazirlik-listesi`) | Canlıda (2026-11-19 06:11) | |
| E-vet menü yolu metni: Rapor > Resmi > Aşı Bilgi | BE `0adbd22c`, panel `dffd1592` (`fix/evet-asi-bilgi-menu`) | Canlıda (2026-11-19 06:11) | |
| Sözlükte benzer terim önerisi ve Kaynak filtresi; Windows sesle yazma (Win+H) ipucu | BE `0adbd22c`, panel `dffd1592` | Canlıda (2026-11-19 06:11) | Sürüm notunda |
| Bugün akışı Karar 1 A ve Karar 2 A: bugünkü gelişsiz muayene açık gelişe bağlanır ya da yeni geliş açar; yatan hastanın gelişi taburcuya kadar açık sayılır ("Unutulmuş olabilir" dışında), taburcuda "Gelişi tamamla" önerisi | BE `a2c0ab2e`, panel `cd0ce138` (`feature/muayene-gelis-yatis`) | Canlıda (2026-11-20 01:43) | Denetim düzeltmeleriyle birlikte; migration yok. [Sürüm notu](../release-notes/2026-11-20-bugun-akisi-muayene-yatis.md). `/health/ready` 200 |
| Yapay zekâ serisi (AI-001…010, AI-006) ve KVKK metinleri: Gizlilik 1.2, VİS 1.1 (yeniden kabul), Anthropic PBC ile ABD'ye yurt dışı aktarım | BE `5a7e5b8e`, panel `944ac06f` (`feature/ai-birlesik`), ürün `071a921` | Canlıda (2026-11-20 06:30) | 4 AI migration uygulandı ve `Ai.Use` izni seed edildi, yedek 06:25 (koordinatör bildirimi; DB'de ben okumadım). Kullanıcılar izin için çıkış-giriş yapar. Doğrulanmadı: gerçek AI isteği, `anthropic-version` başlığı, KVKK m.9 mekanizması. `/health/ready` 200 |
| Randevuda çalışma saati kısıtı (klinik ayarı `EnforceWorkingHours`; kapalıyken panel randevusu çalışma saatine bağlanmaz) | BE `42d907f2` (`feature/calisma-saati-kisiti`), panel `87ccf7a4` | Canlıda (2026-11-20 08:20) | Migration `AddClinicEnforceWorkingHours` uygulandı, seed yok, yedek 08:16 (bildirim; DB'de ben okumadım). Ekran canlıda tarayıcıda denenmedi |
| Takvim ve randevu listesi düzeltmeleri: ay görünümünde kapalı ve boş gün, aşı listesi kaydırma, saat alanı, listede Yaklaşan / Geçmiş / Tümü | panel `87ccf7a4` (`claude/takvim-saatsiz-liste-fa8f8d`) | Canlıda (2026-11-20 08:20) | Ekranlar canlıda tarayıcıda denenmedi |
| Panelde yeni sürüm bildirimi ("Yeni sürüm hazır · Yenile"; yeni sürüm Ctrl+F5'siz yüklenir) | panel `87ccf7a4` (`claude/panel-surum-guncelleme-525ae1`), kılavuz §5.3 | Canlıda (2026-11-20 08:20) | `ngsw.json` no-cache ve hash doğrulandı (bildirim). Açık eski sekmenin kendiliğinden güncellenmesi uçtan uca denenmedi; bu sürümden önce açılmış sekmede bir kez Ctrl+F5 gerekebilir |
| Rapor Merkezi B (sorularla ana ekran, Bugün sayıları) ve Özet sayfasının kaldırılması ([ADR-052](../decisions/ADR-052-ozet-kaldirilir-rapor-merkezi-sorular.md)) | BE `799e1cc7`, panel `ea668ab9` | Canlıda (2026-11-20 11:09) | Migration yok; `/panel/dashboard` Raporlar'a yönlenir; Özet'teki uyarılar Rapor Merkezi'ne taşındı ([sürüm notu](../release-notes/2026-11-20-rapor-merkezi-b-ozet-kaldirma.md)). Taslak dalı `claude/raporlar-tasarim-7ebf18` birleşmedi (taslaktı). Ekranlar canlıda tarayıcıda denenmedi |
| Hesabı kapat ([CHECKOUT-001](../backlog/feature-backlog.md#checkout-001--ziyaret-kapanışı-ve-tahsilat-orkestrasyonu)), aşı formunda saat (vade saati saatli kalır), takvim ve talep listesinde kayıtlı filtreler (APPT-026) | BE `6931231a`, panel `209307f8` | Canlıda (2026-11-20 API 20:27, panel 20:28) | [Sürüm notu](../release-notes/2026-11-20-hesabi-kapat-asi-saati.md). Migration yok |
| Eşzamanlılıkta hayalet geçmiş satırı kalmaz; posta başlığında makine adı yerine vetinity.com | BE `e667628d` | Canlıda (2026-11-21 13:31) | Vital backend'iyle aynı yayın ([sürüm notu](../release-notes/2026-11-21-vital-olcumu-posta-basligi.md)) |
| Vital ölçümü ve yatış izlemi ([HOSP-004](../backlog/feature-backlog.md#hosp-004--vital-ölçümü-ve-yatış-izlemi)): yatış detayı, muayene ve hasta kartında eğilim bölümü (tasarım B) | BE `e667628d`, panel `dd8ad7e2` (`feature/vital-olcumu-ekrani`) | Canlıda (2026-11-21 14:55) | Backend 13:31 (migration `AddVitalMeasurements` ve izin seed'i), ekran 14:55. [Sürüm notu](../release-notes/2026-11-21-panel-vital-asi-saati.md). Sekreter, salt okunur hesap ve koyu tema tarayıcıda denenmedi |
| Gecikmiş aşı yalnız vadeden sonraki 1 takvim ayı görünür (daha eskiler takvimden ve uyarılardan düşer) | BE `a7d548e0`, panel `f8fb7ec5` | Canlıda (2026-11-21 15:14) | Migration yok ([sürüm notu](../release-notes/2026-11-21-asi-gecikme-1-ay.md)) |
| Posta günlüğü (başarılı gönderim günlüğe yazılır), gelişe bağlı olmayan borç etiketi, kayıtlı filtre penceresi karartması | BE `ab708f5a`, panel `614647a0` | Canlıda (2026-11-22 07:40) | İnceleme: son 14 günde hiç e-posta gönderilmedi; kiracının hatırlatma ayarlarında e-posta kapalı, **pilot açılışında açılmalı** ([sürüm notu](../release-notes/2026-11-22-posta-gunlugu-ve-kucuk-duzeltmeler.md)) |
| Tam test düzeltmeleri (aşı vadesi tek kural `VaccinationDueRule`, çalışma saatleri ilk kayıt, davet e-postası, rol düzeltmeleri, istek sınırı, fiş, biçimler, portal koyu tema), lab işareti ve ilaç rehberi (REF-001 dilim 2–3), talep geçmişi (APPT-024), oda ve cihaz takvimi (APPT-025 dilim 1) | BE `9e75d4e7`, panel `48431432`, portal `main-MDTQ5ZKD.js` | Canlıda (2026-11-22 22:45) | Migration `AddLabResultLines`, `AddDrugGuideCatalog`, `AddAppointmentResources`; seed 7 yetki bağı; yedek 22:41 (sürüm notu; DB'de ben okumadım). Entegrasyonda 1 aralıklı eşzamanlılık testi, panelde 1 zaman aşımı testi tekrarda geçti ([sürüm notu](../release-notes/2026-11-22-tam-test-ref001-appt024-appt025.md)) |
| Tasarım taraması düzeltmeleri (Fable taraması: 172 ekran, 71 bulgu): liste tabloları 1280 px'e sığar, hastalar listesinde müşteri adı, kurum üyelerinde rol ve klinik, telefonda tek satır sekme, takvim mesai başından açılır, randevuda "Geldi", portal turkuaz, tek terim (geliş, klinik, kurum, yöntem, ırk) | BE `1649c2ea`, panel `6dbe352a` (`fix/tasarim-taramasi`) | Canlıda (2026-11-23) | Migration ve seed yok ([sürüm notu](../release-notes/2026-11-23-tasarim-taramasi-duzeltmeleri.md)) |
| Hasta kartı zaman çizelgesi A (gün başlıklı gruplar, tür renk ve ikonu, bekleyen sarı / iptal kırmızı, "Eski programdan" etiketi); ürün adı aktarmasında noktasız "ı" sözlüğü ve `fix-product-names` komutu | BE `bcc964eb`, panel `1ee56528` (`feature/zaman-cizelgesi-a`, `fix/urun-adi-noktasiz-i`) | Canlıda (2026-11-23 02:31) | Canlıda pilot kiracısında 949 ürün adı düzeltildi, ikinci çalıştırmada 0 (sürüm notu; DB'de ben okumadım). Migration yok, yedek 02:32 ([sürüm notu](../release-notes/2026-11-23-zaman-cizelgesi-ve-urun-adlari.md)) |
| 13 düzen işi (B-01, B-02 → [ADR-052](../decisions/ADR-052-ozet-kaldirilir-rapor-merkezi-sorular.md) eki, G-02, G-04, S-03, R-02, M-02, A-04, S-05, L-01, T-04, W-01/K-01 klinik sitesi yenilemesi; T-03 hariç), küçük tasarım maddeleri, para birimi alanı kalktı, "Boş saat bul" açık günden, Raporlar açılışı, APPT-025 takvimden gelen saat, aşı çift sayımı, kamerayla barkod tüm paketlerde ([ADR-035](../decisions/ADR-035-paketler-ve-fiyat.md) eki), hukuki metin yer tutucuları ve yeni sürümler (kullanıcılar bir kez yeniden onaylar), ürün adı sözlüğü, müşteri ve hasta yumuşak silme backend ([ADR-054](../decisions/ADR-054-musteri-hasta-yumusak-silme.md)) | BE `3ac749d1`, panel/portal/site `498bafa9`, docs `a5d2ba1` | Canlıda (2026-11-23 09:45) | Migration: komut ve sorgu DB'ye yalnız ekleme (yumuşak silme sütunları); 4 yetki bağı; yedek 09:42. Pilot kiracısında 49 ürün adı düzeltildi (sürüm notu; DB'de ben okumadım). Ekranlar canlıda girişle denenmedi ([sürüm notu](../release-notes/2026-11-23-tasarim-duzen-isleri-ve-gece-duzeltmeleri.md)) |
| Müşteri ve hasta silme ekranı ([ADR-054](../decisions/ADR-054-musteri-hasta-yumusak-silme.md)): kartta "…" › Sil (engel nedenleri, Geri al), silinmiş kartta bant ve Geri yükle, Müşteri ve Hasta › Silinenler sekmesi | BE `60f84e5d`, panel `9e017c08`, docs `11756e8` | Canlıda (2026-11-23 11:00) | Migration yok. Canlıda girişle silme ve geri yükleme denenmedi ([sürüm notu](../release-notes/2026-11-23-musteri-hasta-silme-paneli.md)) |
| Pilot kiracı kalıcı silindi (kullanıcı kararı): canlıdaki tek klinik kiracısı, E-vet aktarması dahil (138.020 satır, 1 kullanıcı). Canlıda yalnız Platform kiracısı kaldı; pilot klinik aynı e-postayla sıfırdan kaydolup içe aktarmayı kendisi yapacak | Silme aracı BE `feature/kiraci-kalici-silme` (+3: `purge-tenant` komutu), main'e alınmadı | Yapıldı (2026-11-23 ~12:37) | Öncesi yedek 12:35 (komut ve sorgu DB `.bak` sunucuda görüldü). Satır sayısı ve kalan kiracı koordinatör bildirimi; DB'de ben okumadım |
| Giriş sayfaları L-01 A (sabah onaysız çıkan A2 geri alındı); tanıtım telefon T-03 B "Günün saatleri"; T-02 güncel ürün görselleri; yapay zekâ tanıtımı ve paket kredisi satırı; olumlu dil ([ADR-035](../decisions/ADR-035-paketler-ve-fiyat.md) eki: "bizde yok" cümleleri kalktı, kırmızı çarpı kaldı); SSS "Nasıl destek alırım?" | BE `6d6542ec`, panel/tanıtım `143e1385`, docs `c53348d` | Canlıda (2026-11-23 ~14:25) | Migration yok. Canlıda girişle denenmedi ([sürüm notu](../release-notes/2026-11-23-giris-a-tanitim-telefon-yapay-zeka.md)) |
| Klinik sitesi dört tasarım (Modern, Zarif, Samimi, Doğal) kendi düzenleriyle geri geldi, K-01 düzeltmeleri her birinde (kullanıcı kararı: tek görünüm yok) | Panel/site `b71bcc55`, docs `ff7644e` | Canlıda (2026-11-24 10:25) | Migration yok. Yayınlanmış klinik sitesi olmadığı için gerçek sitede ve site oluşturucuda tarayıcıda görülmedi ([sürüm notu](../release-notes/2026-11-24-klinik-sitesi-dort-tasarim.md)) |
| Klinik sitesi: online randevu kapalıyken girişte "Ara · numara" | Panel/site `c872ba21` | Canlıda (2026-11-24, 2. yayın) | Üst çubuk ve hizmet ayrıntısında hâlâ "Hemen ara" ([sürüm notu](../release-notes/2026-11-24-klinik-sitesi-giris-ara-numara.md)) |
| Deneme kaydı: eksik alanlar adlarıyla, onay kutusu hizası; robot kontrolü (Turnstile) geçici kapalı | Panel `b071ce53` | Canlıda (2026-11-26) | Doğru Turnstile gizli anahtarı girilince açılacak (kullanıcı) ([sürüm notu](../release-notes/2026-11-26-kayit-formu-eksik-alan.md)) |
| e-Belge entegratör kartı yerleşimi | Panel `69688b10` | Canlıda (2026-11-28) | [sürüm notu](../release-notes/2026-11-28-e-belge-yerlesim.md) |
| Ayarlar › Yapay zekâ (klinik açar/kapatır, kullanım); Kolayvet'ten geçiş; kayıt sonrası otomatik giriş; lab Değerlendir; Bugün grup kartları; demo klinik komutu | BE `6358a6d6`, panel `2db3001d` | Canlıda (2026-11-28) | Migration `AddClinicAiAcknowledgement`, yedek 16:22. Kayıt sonrası giriş ve AI ayarları canlıda tarayıcıda denenmedi ([sürüm notu](../release-notes/2026-11-28-ai-ayari-kolayvet-kayit-lab.md)) |
| Süreç denetimi P1'leri ve kararsız P2/P3'ler; Paketler: yıllıkta 2 ay hediye, "+ KDV", geçiş desteği tüm paketlerde ücretsiz | BE `d326ecdc`, panel `d3159aaa` | Canlıda (2026-11-29) | [sürüm notu](../release-notes/2026-11-29-denetim-duzeltmeleri-paketler.md) |
| Toplu yayın: denetim A (ücret, lab test kataloğu, stok sayımı; [ADR-056](../decisions/ADR-056-ucret-lab-stok-sureci.md)), denetim B (hızlı kayıt, kısırlaştırma üç durumlu, KVKK anonimleştirme [ADR-055](../decisions/ADR-055-kvkk-musteri-anonimlestirme.md), gerekçeli "Yine de kaydet", yatış ilaç çizelgesi, bakım talimatı e-postası), Kolayvet denetimi (aşı kayıpları, gecikmiş aşıların tümü görünür), denemede içe aktarma sınırı kalktı, kurucu klinik | `release/denetim-2026-11-30` main'de, canlı sürümün atası | Canlıda (2026-11-30/12-01) | 9 migration; kısırlaştırma "Hayır" → Bilinmiyor dönüşümü veri değiştirir ([sürüm notu](../release-notes/2026-11-30-denetim-kolayvet-kurucu.md); not "yayın adayı" olarak kaldı) |
| Tek tık WhatsApp hatırlatma (Randevular › Hatırlatmalar, hasta kartında aşı satırı) | BE `8f280578`, panel `72ba828b` | Canlıda (2026-12-01 12:20) | Migration `AddWhatsAppReminderSends`, yedek 12:16 (koordinatör notu) |
| Tanıtım: anlatılmayan özellikler eklendi; sitede başka firma ve program adı yazılmaz | Panel `8f513f4b` | Canlıda (2026-12-01 12:35) | Koordinatör notu: canlıda rakip adı 0 |
| Otomatik WhatsApp, kliniğin kendi Meta hesabı ([ADR-057](../decisions/ADR-057-whatsapp-cloud-api-klinik-hesabi.md)); kiracı kapatma ve kalıcı silme önlemleri ([ADR-058](../decisions/ADR-058-kiraci-kapatma-ve-kalici-silme-onlemleri.md), TRIAL-010); denetim P3 | BE `c3424768`, panel `a0b783f2`, portal `main-XFJWGZNW.js`, docs `3a0b5d6` | Canlıda (2026-12-01 19:03) | Migration `AddWhatsAppCloudApi`, `AddTenantClosureAndDeletionRequests`, yedek 19:02. Gerçek Meta hesabıyla gönderim ve `purge-tenant` Linux'ta denenmedi (koordinatör notu) |
| Kurucu klinik: 24 ay %20 indirim (kod ILK10, kart başlığı "Açılış teklifi"), koda özel indirim süresi | BE `02d134cc`, panel `3317682c`, docs `871a9f6` | Canlıda (2026-12-01 20:48) | Migration `AddDiscountCodeDurationMonths`, yedek 20:48. ILK10 canlıda tanımlandı (2026-12-05 ~23:55): %20, 24 ay, 3 ay ücretsiz, limit 10, komisyon 0; ortak "Vetinity (kurucu klinik teklifi)" (koordinatör bildirimi) |
| Satış ortağı komisyonu paket başına (Temel %20, Profesyonel %15, Kurumsal %10; 12 ay) | BE `9ba7ab3e`, panel `664b8313`, docs `24cc859` | Canlıda (2026-12-02 00:14) | Migration `AddPlanCommissionRates`, yedek 00:14 ([ADR-037](../decisions/ADR-037-satis-ortagi-indirim-kodu.md) eki) |
| İçe aktarma: numaralı yönerge, Kolayvet ayrıntılı hasta listesi yolu; `clear-example-clinic` komutu; örnek veri rozeti ve uyarısı, aktarım notları görünümü | BE `7d63935b`, panel `3a0a618e` | Canlıda (2026-12-02 14:03 ve 14:45) | Sürüm notu yok |
| Pilot klinik Kolayvet aktarımı: 52 müşteri, 61 hasta, 318 aşı (23 bilerek atlandı), 9 randevu, başarısız 0; Kolayvet ile karşılaştırmada fark 0 (tek eksik aşı elle eklendi) | — | Tamamlandı (2026-12-02 16:18) | Geri alma 2026-12-17 16:18'e kadar açık. Hatırlatmalar kapalı. Hekime verilebilir; notlar: 9 randevu 10:00 varsayılan, 1 aydan eski gecikmişler Excel listesinde, Kolayvet'e artık kayıt girilmesin (koordinatör notu) |
| Kolayvet aşı dozu kuralı ve hasta notları | BE `228e0ee6` | Canlıda (2026-12-02 16:14) | Migration yok |
| Aşı zinciri gelecek plan; takvimde saatsiz aşılar düğmesiz; klinik adresleri; deneme kayıtları; kiracıda "iç hesap" işareti | BE `6d82ad53`, panel `4916a728` | Canlıda (2026-12-02 21:55) | Migration `AddTenantIsInternal`, yedek 21:39. Vetinity Demo iç hesap işaretlendi |
| Web sayfası sihirbazı: önce tasarım, sonra marka | Panel `b8eb3201` | Canlıda (2026-12-02 23:00) | Kullanıcı görünümü onayladı |
| Klinik sitesi ve sihirbaz düzeltmeleri (12:45, 13:20, 14:05, 18:10): site başlıkları ve boyutu, logo görünümü, "Diğer" menüsü, kısa ortalı alt sayfa başlığı, son adımda Yayınla, anlaşılır randevu nedenleri, son 3 site sürümü saklanır | FE `59f92e8b`…`66e6268f`, BE `2a9080b3` | Canlıda (2026-12-03) | Logo kaybının kök nedeni düzeltildi; kullanıcı logoyu yeniden yüklemeli |
| Portal: randevu başlığı logo görünümüne uyar; giriş kodu mesajı; hizalama ve "Siteyi aç" | BE `44985ac7`, `5654f7fd`, FE `0467999b`, `3d23bad4`, `3585dc9a` | Canlıda (2026-12-03 14:20, 17:40) | "Siteyi aç" 1280 px altında yalnız simge; her ekranda yazılı gösterilmesi öneriliyor |
| Yerinde köprüler 1–5: sihirbazda online randevu anahtarı, Talepler boş durumu, Ayarlar'da özellik durum etiketleri, aşı sonrası hatırlatma uyarısı | FE `2ff4732f`, BE `ea9aeab5`, FE `3c71f26f` | Canlıda (2026-12-03 14:45, 15:05) | Migration yok |
| Portal daveti akışta (PORTAL-009): yeni müşteride davet kutusu, toplu davet yalnız hiç davet almamışa; Sekreter ve Veteriner davet edebilir | BE `1ccaf47d`, `1bb8296f`, FE `cacdf18d` | Canlıda (2026-12-03 15:30, 16:30) | Seed: `OwnerPortal.Invite` 4 rol bağı |
| Portalda lab ve görüntüleme sonuçları, hekim "Sahibiyle paylaş" (PORTAL-012; ADR-031 AK-8 eki) | BE `1bb8296f`, FE `5dbbeabe` | Canlıda (2026-12-03 16:30) | Migration `AddOwnerResultShares`, yedek 16:25. Belge dalı yalnız yerel main-docs'ta |
| Demo: portal vitrini müşterisi, gerçekçi röntgen ve notları, yenileme (her gün 00:05 ve 09:35, `/etc/cron.d/vetinity-demo-sifirla`; 2026-12-08'e kadar 05:00), demo talep birikmesi düzeltmesi | BE `35882313`, `04000d37`, `d89f0cc8`; sıfırlama düzeltmesi `e450c719` (main `e9716260`) | Canlıda (2026-12-03); sıfırlama düzeltmesi 2026-12-05 23:29 | 12-04 ve 12-05 gece sıfırlamaları çift açık geliş hatasıyla düşmüştü; düzeltmeden sonra elle çalıştırma 23:28:46–23:29:04 "bitti" (sunucu günlüğünde görüldü). Betik `api.env` 13. satırında hâlâ iki "command not found" uyarısı veriyor, sıfırlamayı durdurmuyor |
| Muhasebe menü adı: "Para" → "Muhasebe", "Ödemeler" → "Tahsilatlar", Kasa başa | FE `bb92f005` (main `7ca4d6d7`) | Canlıda (2026-12-03 21:02) |  |
| Gider kaydı (M1) ve gelir-gider raporu (M2), her pakette | BE `cc844534`, FE `f6c08a9b` (main `7ca4d6d7`); belge `docs/gider-kaydi-backlog` `f0e2d84` (main-docs yerel) | Canlıda (2026-12-03 21:02) | Migration `AddExpenses`, yedek 21:00; seed 3 yeni izin. Canlıda girişle denenmedi |
| Banka ve POS hesapları (M3, FIN-012) | BE `c7bf19a0`, FE `7b50106e`; belge `docs/banka-pos-backlog` `3066c9d` (main-docs yerel `5489ea8`) | Canlıda (2026-12-04 10:20) | Migration `AddBankAndPosAccounts`, yedek 10:18. Canlıda girişle denenmedi |
| Müşteri hesap ekstresi (M4, FIN-013) | BE `75ea4d04`, FE `c482f4e4`; belge `docs/musteri-ekstresi-backlog` `7b3e949` (main-docs yerel) | Canlıda (2026-12-04 12:08) | Migration yok. Canlıda girişle denenmedi |
| Kalan muhasebe eksikleri: M5 tedarikçi cari (E8 ile) | Analiz `docs/muhasebe-esik-analizi` `65dba79` | Sırada (M7 bitti) | Kullanıcı kararı 2026-12-07: önce M7, sonra M5; cihaz işi gecikebilir. M6 ve M7 canlıda (aşağıda) |
| Cihaz entegrasyonu ([ADR-059](../decisions/ADR-059-cihaz-entegrasyonu-klinik-koprusu.md); kliniğe kurulan köprü programı bizde). Pilot klinik cihazları: MNCHIP biyokimya, Hasvet VH3 hemogram, Regius Σ II CR | BE `56c2d4f9`, FE `1f0e12b8`, `8543d9d1`; VH3 cihaz numarasında baştaki sıfırlar atılır BE `ea80aec8` (main `c7addf5e`), ADR-059 eki docs `3707361` | Canlıda (2026-12-04 19:55; köprü kurulum paketi 20:20; VH3 düzeltmesi 2026-12-06 00:11) | Köprü zip'i yeniden paketlenmedi. Migration `AddDeviceIntegration`. Köprü 0.1.1 kurulum paketi panelden indirilir (Ayarlar › Cihazlar ve köprü). Gerçek cihaz bağlantısı klinik bilgisi bekliyor (koordinatör bildirimi) |
| Geniş ekran: panel 27" ekranda tüm alanı kullanır ve büyür, tanıtım sitesi orantılı büyür | FE `d9a87dd5` (`feature/genis-ekran`) | Canlıda (2026-12-05 21:25) | Yalnız stil; canlı stil dosyası değişti (sunucuda görüldü) |
| Tanıtım: önerilen paket kartı hizası; büyük ekranda giriş sayfası kayması | FE `8be0410d` | Canlıda (2026-12-05 22:25) | Canlı stil dosyası değişti (sunucuda görüldü) |
| Veteriner bul sayfasında üst çubuk hizası | FE `5964b417` | Canlıda (2026-12-05 22:36) | Site servisi 22:36'da yeniden başladı (sunucuda görüldü) |
| Veteriner bul: koyu tema ve tema düğmesi; tercih tanıtım sitesiyle ortak, Windows ayarını artık izlemez | FE `5d03af47` (main `8340464d`) | Canlıda (2026-12-05 ~22:53) | Site servisi 22:53'te yeniden başladı (sunucuda görüldü); panel derlemesi değişmedi |
| Çıktılar (P4-1): reçete, aşı kartı ve muayene özeti A5 "sıcak cep kartı"; hekim unvanı, diploma no ve oda sicil no Hesabım'da | BE `e5ecaee7`, FE `cdf1c75d` | Canlıda (2026-12-06 02:47) | Migration `AddDocumentSignatories`, yedek 02:44. Gerçek yazıcıda ve canlıda girişle denenmedi |
| Tarih aralığı seçicisi (A): tek alan, solda hazır dönemler, iki aylık takvim; 11 liste, raporlar, giderler, stok, zaman çizelgesi | FE `e3284bf6` | Canlıda (2026-12-06 19:00) | Yalnız panel; API değişmedi. Kullanıcı denedi (koordinatör, 2026-12-06) |
| Aşı sihirbazı ve kontrol/borç hatırlatıcısı tüm paketlerde (uzun süredir gelmeyen hasta hatırlatması Pro ve üstünde kalır; ADR-035 eki) | BE `34d5fcb0`, FE `d48bae6d`, docs `79914ba` | Canlıda (2026-12-08 00:58) | Canlıda girişle denenmedi |
| Muhasebeci dönem dökümü (M6, FIN-014): Raporlar › Muhasebe, dönem seçilir, tek Excel (Özet, e-Belgeler, Tahsilatlar, Giderler, Kasa ve Banka) | BE `34d5fcb0`, FE `d48bae6d` | Canlıda (2026-12-08 00:58) | Migration yok. Canlıda girişle denenmedi |
| Demo klinikte dolu takvim (±14 gün, 2 hekim, planlı aşılar); örnek klinik randevuları çalışma saatine uyar | BE `e9c75127` | Canlıda (2026-12-08 01:25) | Yenileme saatleri 00:05 ve 09:35 (sunucuda cron görüldü); 01:24:41 çalıştırması "bitti" |
| Kasa ekranı geniş ekran düzeni (A): geniş ekranda geniş kutular | FE `fe8b6165` | Canlıda (2026-12-08 03:50) | Canlıda girişle denenmedi |
| Borca vade ve vadesi geçen borçlar raporu (M7, FIN-015); borç hatırlatıcısı vadeli ücrette vadeden sonraki gün | BE `b17a58cf`, FE `4ddd6167`; belge `6028377` | Canlıda (2026-12-08 03:50) | Migration `AddChargeDueDate` (yalnız ekleyici) uygulandı (koordinatör). Canlıda girişle denenmedi |
| Güvenlik: çıkışta yenileme jetonu denetim kaydına açık yazılmaz | BE `1361ac3a` (main `a6ac8483`) | Canlıda (2026-12-08 03:50) | Canlıdaki 32 eski kayıt maskelendi (koordinatör; pano DB'ye bakmadı) |
| Geniş ekran ölçeği px→rem: tüm ölçüler kökle birlikte büyür, Chrome %125 ile aynı görünüm | FE `2807fa33` | Canlıda (2026-12-08 03:50) | Önceki orantılı büyütme `d4c796d3`, `4f0d4c18`. Yalnız stil |
| PORTAL-013: yatıştaki hastayı kamera bağlantısıyla izleme (Vetinity görüntü almaz) | Belge `docs/portal-yatis-kamera` (main-docs yerel) | Planlandı (P2) |  |
| WhatsApp otomatik kanal araştırması | — | Karar bekliyor | Araştırma bitti, ADR yazılacak (koordinatör bildirimi 2026-11-23) |

Taslak dallar (main'e alınmaz, bilgi için): FE `taslak/hesabi-kapat` (CHECKOUT-001 tasarımı; uygulandı, canlıda), `taslak/vital-olcumu` (HOSP-004, B seçildi), `claude/raporlar-tasarim-7ebf18` (Rapor Merkezi taslakları, B uygulandı), `taslak/klinik-web-sayfasi` (kliniğe özel web sayfası sihirbazı), `taslak/ozellik-tablosu`, `taslak/talep-baslik`.

Boşta, işi bitmiş oturumlar: Paraşüt e-belge oturumu (Paraşüt canlıda kapalı), E-fatura görüşmesi oturumu, Sistem katalogları oturumu (2026-11-14'te canlıya çıktı).

## Açık uçlar (unutulmasın)

Kaynak: eski koordinatörün arşivden önceki devir notu (`C:Vetinitykoordinator-notlaridevir-2026-11-23-gece.md`, 2026-11-23; depo dışında). Arşivlenen oturumların dallarının hepsi main'de (koordinatör doğruladı; pano oturumu da 2026-11-23'te taradı: main dışında yalnız taslak ve deneme dalları var). Bir madde bitince burada üstünü çiz.

**Olası hatalar (bak)**
1. ~~APPT-025: odayı temizleyip ikinci randevuyu kaydetme denemesi başarısız oldu, nedeni incelenmedi.~~ Düzeltildi, canlıda 2026-11-23 09:45 (takvimden gelen saat silinmiyor; oda boşaltma testi).
2. ~~Aşı çift sayımı: aynı aşı için hem sonraki tarihli hem planlı kayıt varsa listede iki kez sayılıyor.~~ Canlıda 2026-11-23 09:45: planlı kayıt aynı aşının önceki sonraki tarihini kapatır.

**Bu gece başlayanlar (2026-11-23 09:45 yayınında çoğu kapandı)**
1. Düzen değiştiren 13 tasarım işi (B-01, B-02, G-02, G-04, R-02, M-02, A-04, S-03, S-05, L-01, T-03, T-04, W-01): Fable 3 seçenek, kullanıcı seçer. ~~**B-02, S-05, L-01 kullanıcı kararı istiyor.**~~ Kararlar verildi; T-03 dışında hepsi canlıda 2026-11-23 09:45. **T-03 B canlıda 2026-11-23 ~14:25.**
2. ~~Küçük tasarım maddeleri: G-10 ortak rapor filtre çubuğu, G-11 masaüstünde yapışkan Kaydet, G-12, B-03, M-03, K-02, S-01, S-04, A-06, L-02, PO-02…04, W-02, W-03, T-02, D bulguları, KVKK yer tutucu düğmeleri, muayene başlığında "Hasta: … · —".~~ Canlıda 2026-11-23 09:45. **T-02 canlıda 2026-11-23 ~14:25** (klinik sitesi görselleri dört tasarım kararını bekliyor).
3. ~~Formlardan para birimi seçimi kalkacak (yalnız TRY, ADR-012); "Boş saat bul"da başka gün açıkken "Bugün" etiketi; `date-input-datetime` testi yük altında zaman aşımı.~~ Canlıda 2026-11-23 09:45.
4. ~~Ürün adı sözlüğüne ek kelimeler (İp, İyot, İyodür, İntrameduller; Senior, Indoor, Sensitive, Digestive). "Irk" ve "Irak" doğru kalır.~~ Canlıda 2026-11-23 09:45 (pilot kiracısında 49 ad düzeltildi).
5. Kullanıcı kılavuzu yeni terimlerle (geliş, klinik, kurum, yöntem, ırk; "Muayeneye al" / "Muayene başlat").

**Sonraki dilimler**
1. APPT-025 (ADR-053): boş saat bulmada, online talepte, telefonda takvimde ve randevu ayrıntısında oda ve cihaz.
2. APPT-024: randevudan talebe geri bağlantı; portal "taleplerim"de geçmiş.
3. REF-001: global aramada rehber sonucu (ADR-049 açık karar 6); farmasötik şekil, ATCvet, terapötik grup alanları; katalog Bakanlık izniyle.
4. Telefon ajandası: hâlâ ayrı aşı şeridi kullanıyor; pilot listesinde "hekim telefondan bakacaksa ilk hafta" (0,5–1 gün).
5. ~~Müşteri ve hasta silme panel ekranı ([ADR-054](../decisions/ADR-054-musteri-hasta-yumusak-silme.md)).~~ Canlıda 2026-11-23 11:00. Yöneticiler yeni yetki için bir kez çıkış yapıp yeniden girmeli; canlıda girişle denenmedi.
6. [TRIAL-010](../backlog/feature-backlog.md#trial-010--kiracı-kapatma-ve-veri-imha-akışı) (P2, yeni): hukuki metindeki 30 gün dışa aktarma + 90 gün silme taahhüdü için kapatma ve imha akışı; portal giriş kayıtlarının 2 yıl sonra silinmesi de yok.
7. Küçük P3 kalanları: kayıt sonrası "Aşağıdaki tarihlerle giriş yapabilirsiniz" cümlesi, kayıttan sonra otomatik giriş yok, Hesabı kapat çekmecesinde yeni hizmet/ürün kalemi eklenemiyor, panelden abonelik iptali yok, panel tema seçilmezse hep açık (portal cihazı izliyor).

**Karar bekleyen küçük sorular**
1. Zaman çizelgesi: ödeme satırına backend `clinicId` döndürsün mü; etiketler kısaltılsın mı ("Sonuç bekleniyor", "Sonradan eklendi").
2. REF-001: rehberdeki "Bakanlık ruhsat listesinden alınmıştır" notu kaynağa göre değişsin mi (yalnız yerelde önemli).
3. WhatsApp otomatik kanal: araştırma bitti, ADR bekliyor.
4. Outbox'taki en eski kayıt 2026-11-16, kiracılar 2026-11-10'dan beri var: temizlik mi var?

**Denenmeyenler**
1. Canlıda kısa tur (kullanıcı girişiyle): gerçek e-posta (Şifremi unuttum, davet); yeni ekranlar: ilaç rehberi, oda ve cihazlar, takvimde kaynak görünümü, lab değer satırları, sonraki doz, zaman çizelgesi A ("Eski programdan" etiketi gerçek veriyle), davet e-postası ve rol adları, tasarım düzeltmeleri; 09:45 yayınının yeni düzenleri (Bugün, Kasa sekmesi, telefon listeleri, giriş ekranları), yenilenen klinik sitesi ve site oluşturucu önizlemesi, hukuki metin yeniden onay ekranı, gerçek telefon ve Safari.
2. Koordinatör turu: alan adı ve SSL süreleri, e-Belge bağlantısı, gece yedeği günlüğü, panelin kendini güncellemesi, API günlüğünde hata.
3. Klinik yöneticisi rolü ve çok klinikli işletme tarayıcıda gezilmedi; 11 Kasım sonrası kod için güvenlik ve yük incelemesi yapılmadı.
4. Tarayıcıda denenmeyen akışlar: APPT-024 red, vazgeçme, süre dolması; APPT-025 kapasite 2 ve telefon görünümü; REF-001 sekreter rolü ve telefon; davetle katılımda ad-soyad.
5. Tasarım taramasının taramadıkları: portal 1280 px ve koyu tema oturumlu ekranlar, davet kabulü, talebin 2.–3. adımları, dolu Veteriner bul, klinik sitesinin diğer konseptleri, Web sayfam sihirbazı 2.–7. ve içe aktarma 2.–4. adımları, salt okunur durum, AI ve platform sayfaları, borçlu Hesabı kapat, yazdırma ve PDF, e-posta şablonları, 768 px, klavye ve ekran okuyucu. Portal stil bütçesi 2,70 kB (sınır 2 kB).

**Pilot verisi**
1. ~~Pilot verisinde 9 gündür açık kalmış eski bir geliş kaydı.~~ Konu kapandı: pilot kiracı 2026-11-23 ~12:37 kalıcı silindi (yedek 12:35).
2. Pilot klinik aynı e-postayla yeniden kaydolup E-vet içe aktarmasını kendisi yapacak; ürün adı sözlüğü ve aktarma düzeltmeleri bu yeni aktarmada denenmiş olur.
3. ~~Silme aracı main'e alınmadı.~~ Kalıcı silme önlemleriyle canlıda (2026-12-01 19:03, ADR-058); Linux'ta denenmedi.
4. Pilot klinik 2026-11-27'de canlıda kaydoldu; örnek veri 2026-12-02 temizlendi; aktarım Kolayvet aşı dozu düzeltmesini bekliyor.

**2026-11-24…12-02 yayınlarından kalanlar**
1. ~~Turnstile (robot kontrolü) kapalı~~ 2026-11-29'dan beri açık (koordinatör; API günlüğünde 2026-12-04 12:05 ve 19:53'te "Cloudflare Turnstile insan doğrulaması etkin", pano oturumu da gördü).
2. ~~Kurucu indirim kodu ILK10 canlıda tanımlı değil~~ Tanımlandı 2026-12-05 ~23:55 (koordinatör; kamuya açık doğrulama geçerli).
3. Gerçek Meta hesabıyla otomatik WhatsApp gönderimi denenmedi; kliniğin ayrı numarası ve şirket kaydı bekleniyor.
4. Klinik sitesinde üst çubuk ve hizmet ayrıntısında "Hemen ara" kaldı.
5. `date-input-datetime` testi gece yarısına yakın kırılıyor (CI düzeltmesi `077ce2e6` main'de); 00:xx'te "Önceki saat" değeri değiştirmiyor (ürün davranışı, bakılacak).
6. Kayıt sonrası otomatik giriş, AI ayarları, paketler sayfası ve Kolayvet gerçek dosyası canlıda denenmedi.
7. 2026-11-30 notu "yayın adayı" olarak kaldı; 12-01 ve 12-02 yayınlarının sürüm notu yazılmadı.
8. Koordinatörün karar listesi (`karar-bekleyenler-2026-11-30.md`, depo dışında): oda indirimi, SMS modeli, AI ek kredi satışı, P4 önceliklendirme ve diğerleri.

**2026-12-03 devrinden kalanlar**
0. ~~Demo gece sıfırlaması 12-04 ve 12-05'te başarısız~~ Düzeltildi 2026-12-05 23:29; elle çalıştırma hatasız bitti.
1. ~~`C:\wt\main-docs` yerel main origin'den ayrışık~~ Eşitlendi ve push edildi (2026-12-05, `5113837`).: ADR-045 eki, portal davet/sonuç belgeleri, PORTAL-013, muhasebe analizi gönderilmedi. Ayrışma çözülmeli.
2. ADE Endüstriyel test kiracısı 2026-12-02 15:09'da kullanıcı tarafından kapatıldı (koordinatör sunucuda doğruladı); kalıcı silme kapanıştan 30 gün sonra, ~2027-01-01 (ADR-058).
3. ~~Demo sitesi düzeltmeleri~~ Yapıldı 2026-12-05: logo kaldırıldı, gerçek WhatsApp ve harita silindi, 5 başlık boşaltıldı, klinik adı "Vetinity Demo Klinik", telefon ve adres örnek bilgi (koordinatör; sitede "Vetinity Demo Klinik" adı pano kontrolünde görüldü).
4. ~~Satış ortağı daveti ve demo portal parolası~~ Zaten yapılmış: davet 2026-12-03'te kabul edildi, portal parolası 12-03'te kondu (koordinatör).
5. Sitede kullanıcı sihirbazdan kendi sitesine gidemediğini söyledi: "Siteyi aç" 1280 px altında yalnız simge.
6. Arşivlenmemiş eski oturumların durumu devirde kontrol edilmedi (bakanlik-ats-basvuru, paketler-tasarim, takvim-saatsiz-asilar, bigg-basvuru, kolayvet-karsilastirma, kolayvet-asi-kurali, site-tasarim-once, aktarim-notlari-gorunum, asi-fazlasi-tartisma, gecis-destegi-ucretsiz).
7. Gider kaydı oturumunun bildirimleri eski koordinatöre gidiyor; yeni koordinatör dallardan izleyecek.

**Yerel temizlik (acele yok)**
1. `.claude/launch.json`'da biriken deneme girdileri; `C:wt` altındaki birleşmiş worktree'ler (silmeden önce her birinde `git status` boş olmalı); yerel dev DB'deki deneme verileri (5 örnek ilaç kaydı dahil). `seed-dev-drug-guide` yalnız Development içindir, canlıda çalıştırılmaz.
2. Bu pano dalı (`docs/durum-panosu-4`) main'e alınmadı.

## Kullanıcının onayını bekleyenler

**Canlıya çıkış**
Yapıldı: 2026-11-16 03:47, 15:28, 18:40, 2026-11-17 21:03, 22:50, 2026-11-19 06:11, 2026-11-20 01:43, 06:30, 08:20, 11:09, 20:27, 2026-11-21 13:31, 14:55, 15:14 2026-11-22 07:40, 22:45 ve 2026-11-23 gecesi (tasarım taraması, 02:31 zaman çizelgesi), 2026-11-23 09:45, 11:00, ~14:25, 2026-11-24 10:25, 11-24 2. yayın, 11-26, 11-28 (iki), 11-29, 11-30/12-01 toplu, 12-01 12:20, 12:35, 19:03, 20:48, 12-02 00:14, 14:03, 14:45, 16:14, 21:55, 23:00, 2026-12-03 12:45, 13:20, 14:05, 14:20, 14:45, 15:05, 15:30, 16:30, 17:25, 17:40, 18:10, 18:50, 21:02, 2026-12-04 10:20, 12:08, 19:55, 20:20, 2026-12-05 21:25, 22:25, 22:36, ~22:53, 23:29, 2026-12-06 00:11, 02:47, 19:00, 2026-12-08 00:58, 01:25, 03:50 yayınları (ayrıntı "Şu an yürüyenler"de ve sürüm notlarında). Bekleyen yayın yok.

**Ürün kararı**
1. ~~RECORD-006 / ADR-043~~ Karar verildi (2026-11-14, Fable önerileri kabul). ADR dalı `docs/adr043-fable-degerlendirme` main'e alınmadı; kodlama "Şu an yürüyenler"de.
2. Mobil mağaza hesapları (ADR-031 AK-4): **ertelendi** (2026-11-15, kullanıcı: şimdilik masraf yok). Apple ve Google Play hesapları sonra açılacak.
3. [Canlı işletim kılavuzu](../operations/CANLI-ISLETIM-KILAVUZU.md) bölüm 12: önem derecesi süreleri, destek kanalı ve mesai, nöbet, bakım penceresi, olay notlarının yeri, gölge dönem ölçütleri, RPO/RTO, ClamAV.
4. ~~İlk hafta rehberi kartı~~ Seçildi ve canlıda (karşılama afişi, 03:11).
5. Çalışma varsayımı olarak canlıda olan kurallar: TIER-004 kırılımlar, TIER-007 şubeler özeti, TIER-010 özel geliştirme talebi sınırı ve yetkisi.
6. ~~Takvim tasarımı~~ Karar verildi (2026-11-16): taslak A + "Boş saat bul" paneli.
7. ~~Randevu çakışma kuralı~~ Karar verildi (2026-11-16): hekimli randevularda yalnız aynı hekimin randevuları çakışma sayılır.
8. ~~Model kullanımı~~ Karar verildi (2026-11-16): Fable yalnız tasarım işlerinde.

**Sunucu ve hesap işleri (kullanıcıda)**
1. iyzico canlı anahtarı yok: vergi kaydı ve üye işyeri başvurusu. Bu olmadan denemeden ücretli plana geçiş (TRIAL-007, BILL-*) canlıda çalışmaz.
2. Claude Console API hesabı: açıldı (kullanıcı ekranı, 2026-11-20); bakiye ve anahtar yok. Yapay zekâ kodu canlıda (06:30) ama anahtar girilene ve klinikte açılana kadar kapalı.
3. Firebase projesi ve FCM anahtarı (ücretsiz, ama yalnız mağaza uygulamasıyla anlamlı; MOBILE-002/003).
4. ~~SSH~~ Yapıldı (2026-11-16 gecesi): parolayla giriş kapalı, root yalnız anahtarla (sunucuda doğrulandı).
5. ~~SQL Server güncellemesi~~ Yapıldı (2026-11-16 gecesi): CU28 (16.0.4325).
6. Veteriner bul site haritasını `robots.txt`'ye ekleme.
7. ~~Virüs taraması~~ Yapıldı (2026-11-16 03:47): ClamAV 1.5.4 sunucuda, tarama açık.
8. Canlıdan gerçek e-posta (davet, hatırlatma, parola sıfırlama) gidişi denenmedi.
9. Hukuki metinlerdeki yer tutucular dolduruldu (2026-11-23, taraf "Vetinity", canlıda 09:45). Şahıs işletmesi unvanı ve vergi numarası gelince yalnız taraf adı yazılır.
10. ~~SMTP uygulama parolasını döndürmek~~ Yenilendi 2026-12-06 ~00:25: kullanıcı betikle girdi, API yeniden başladı, Gmail girişi ve deneme e-postası başarılı (koordinatör). Eski uygulama parolaları Google hesabından silindi (kullanıcı, 2026-12-06).
11. Pilot açılışında kiracının hatırlatma ayarlarında e-posta kanalı, randevu ve aşı hatırlatmasını açmak (şu an kapalı; canlıda hiç uygulama e-postası gitmedi).
12. Rol bazlı testleri canlıda yapmak (yeni izinler için 2026-11-23'te çıkış-giriş yapıldı).
13. ~~Alan adı geçişi (ADR-033)~~ Yapıldı: www, panel, portal, api canlı; www'deki panel yolları panel.vetinity.com'a 301 ile yönleniyor (2026-12-05 pano kontrolü). WEB-008 (tanıtımın ayrı derlemesi) ayrı iş olarak kalır.
14. ~~Robot kontrolünü açmak~~ 2026-11-29'dan beri açık.
15. ~~ILK10'u tanımlamak~~ Tanımlandı 2026-12-05.
16. WhatsApp otomatik gönderim için şirket kaydı ve Meta doğrulaması (ADR-057).
17. ~~Muhasebe menü adı görünüm onayı~~ Canlıda 2026-12-03 21:02.
18. ~~ADE Endüstriyel test kiracısını kapatmak~~ Kapatıldı 2026-12-02 15:09; kalıcı silme ~2027-01-01.
19. ~~Demo sitesi, satış ortağı daveti, portal demo parolası~~ Yapıldı (2026-12-03 / 12-05).

## Dış yanıt bekleyenler

| Kim | Ne | Durum |
|---|---|---|
| Nilvera | Test hesabı; iş birliği / gelir payı programı | Test hesabı geldi (2026-11-12), canlıya Nilvera ile çıkıldı. İş birliği yanıtının durumu belgelerde yok, teyit edilecek |
| Paraşüt | Staging'de e-Arşiv iş hatası ve e-SMM'nin açılması | Yanıt geldi (2026-11-16): staging'de e-SMM hesabı açılmıyor. Paraşüt canlıda kapalı kalır; e-SMM Nilvera ile. Paraşüt yalnız klinik isterse, kendi gerçek hesabıyla doğrulanır |
| Uyumsoft | Ortaklık | Sözleşmeli teklif reddedildi. Uyumsoft "sözleşmesiz, hak edişsiz iş ortaklığı" önerdi; plan: "desteklenen" sağlayıcı, API dokümanı ve test hesabı istenecek, entegrasyon Nilvera'dan sonra |
| NES | Test hesabı, API dokümanı, kontör fiyatı | Test hesabı istendi (2026-11-12), ekler gelmedi |
| BirFatura | Entegrasyon başvurusu | Yanıt bekleniyor (2026-11-12 yeniden gönderildi) |
| Sovos (Digital Planet) | İş ortaklığı | Yanıt bekleniyor (2026-11-10'dan beri) |
| Apple / Google | Geliştirici hesapları | Ertelendi (2026-11-15, masraf yok) |
| Tarım ve Orman Bakanlığı | HBS web servis sorusu (ADR-036 D9); ruhsatlı ürün listesi izin talebi (ADR-049) | Gönderildi (2026-11-16, CİMER, başvuru türü "İstek"): HBS web servisi ve ruhsatlı veteriner ilaçları listesinin kullanım izni tek yazıda. Yanıt bekleniyor (en geç 30 gün) 2026-11-28: yanıt geldi; ATS ve e-Reçete işlem prosedürü ve iş planı başvurusu CİMER'e gönderildi, yanıt bekleniyor |

## Öncelik başına durum

## P0 (27 madde)

Canlıda: 27


<details><summary>Canlıda olanlar (27)</summary>

| Kimlik | Başlık | Durum | Not |
|---|---|---|---|
| [TRIAL-001](../backlog/feature-backlog.md#trial-001--14-günlük-self-service-trial) | 14 günlük self-service trial | Canlıda |  |
| [TRIAL-007](../backlog/feature-backlog.md#trial-007--trialdan-ücretli-plana-dönüşüm) | Trial'dan ücretli plana dönüşüm | Canlıda | Ödeme canlıda çalışmaz: iyzico canlı anahtarı yok (vergi kaydı + üye işyeri başvurusu kullanıcıda) |
| [REPORT-001](../backlog/feature-backlog.md#report-001--rapor-merkezi) | Rapor Merkezi | Canlıda |  |
| [REPORT-002](../backlog/feature-backlog.md#report-002--rapor-kategorileri) | Rapor kategorileri | Canlıda |  |
| [UX-001](../backlog/feature-backlog.md#ux-001--sidebar-sadeleştirme) | Sidebar sadeleştirme | Canlıda |  |
| [UX-002](../backlog/feature-backlog.md#ux-002--ayarlar--tanımlar-merkezi) | Ayarlar > Tanımlar merkezi | Canlıda |  |
| [UX-003](../backlog/feature-backlog.md#ux-003--türlerin-tanımlar-altına-alınması) | Türlerin Tanımlar altına alınması | Canlıda |  |
| [UX-004](../backlog/feature-backlog.md#ux-004--irkların-tanımlar-altına-alınması) | Irkların Tanımlar altına alınması | Canlıda |  |
| [UX-005](../backlog/feature-backlog.md#ux-005--ürün-kategorilerinin-tanımlar-altına-alınması) | Ürün kategorilerinin Tanımlar altına alınması | Canlıda |  |
| [EXAM-001](../backlog/feature-backlog.md#exam-001--modern-muayene-çalışma-alanı) | Modern muayene çalışma alanı | Canlıda |  |
| [EXAM-002](../backlog/feature-backlog.md#exam-002--şikâyet-ve-anamnez-bölümü) | Şikâyet ve anamnez bölümü | Canlıda |  |
| [EXAM-003](../backlog/feature-backlog.md#exam-003--klinik-bulgular-ve-vital-değerler) | Klinik bulgular ve vital değerler | Canlıda |  |
| [EXAM-004](../backlog/feature-backlog.md#exam-004--değerlendirme--tanı-alanı) | Değerlendirme / tanı alanı | Canlıda |  |
| [EXAM-005](../backlog/feature-backlog.md#exam-005--tedavi-planı) | Tedavi planı | Canlıda |  |
| [HOSP-001](../backlog/feature-backlog.md#hosp-001--yatış-yaşam-döngüsü-ve-aktif-yatışlar) | Yatış yaşam döngüsü ve aktif yatışlar | Canlıda |  |
| [HOSP-002](../backlog/feature-backlog.md#hosp-002--yatış-konum-ataması) | Yatış konum ataması | Canlıda |  |
| [HOSP-003](../backlog/feature-backlog.md#hosp-003--hasta-yatış-geçmişi-ve-klinik-bağlam) | Hasta yatış geçmişi ve klinik bağlam | Canlıda |  |
| [CHECKIN-006](../backlog/feature-backlog.md#checkin-006--hafif-geliş-ve-bekleme-akışı-visit-randevulurandevusuz) | Hafif geliş ve bekleme akışı (Visit, randevulu/randevusuz) | Canlıda |  |
| [CHECKIN-007](../backlog/feature-backlog.md#checkin-007--bugün-yüzeyi-günlük-operasyon-görünümü) | Bugün yüzeyi (günlük operasyon görünümü) | Canlıda |  |
| [SEARCH-001](../backlog/feature-backlog.md#search-001--günlük-hastasahip-arama) | Günlük hasta/sahip arama | Canlıda |  |
| [CHECKIN-009](../backlog/feature-backlog.md#checkin-009--yanlış-geliş-işaretini-geri-alma) | Yanlış geliş işaretini geri alma | Canlıda |  |
| [CHECKIN-011](../backlog/feature-backlog.md#checkin-011--uzun-bekleme-uyarısı) | Uzun bekleme uyarısı | Canlıda |  |
| [CHECKIN-008](../backlog/feature-backlog.md#checkin-008--randevusuz-gelişte-hızlı-müşteri-ve-hasta-kaydı) | Randevusuz gelişte hızlı müşteri ve hasta kaydı | Canlıda |  |
| [FIN-001](../backlog/feature-backlog.md#fin-001--ücret-borç-kaydı-ve-manuel-ücret-satırı) | Ücret (borç) kaydı ve manuel ücret satırı | Canlıda |  |
| [FIN-002](../backlog/feature-backlog.md#fin-002--tahsilatücret-ilişkilendirme-ve-bakiye) | Tahsilat–ücret ilişkilendirme ve bakiye | Canlıda |  |
| [FIN-003](../backlog/feature-backlog.md#fin-003--ücret-ve-tahsilat-düzeltme) | Ücret ve tahsilat düzeltme | Canlıda |  |
| [FIN-004](../backlog/feature-backlog.md#fin-004--bugün-ve-muayeneden-ücretödeme-akışı-arayüz) | Bugün ve muayeneden ücret/ödeme akışı (arayüz) | Canlıda | Tarayıcıda elle denenmedi |

</details>

## P1 (105 madde)

Geliştiriliyor: 1 · Canlıda (kısmen): 1 · Canlıda: 102 · Ertelendi: 1

| Kimlik | Başlık | Durum | Not |
|---|---|---|---|
| [MOBILE-002](../backlog/feature-backlog.md#mobile-002--hasta-sahibi-mobil-uygulaması-capacitor-mağaza) | Hasta sahibi mobil uygulaması (Capacitor, mağaza) | Geliştiriliyor | Kod FE main'de, web portalı canlıda (`fc24ebc0`); Apple/Google hesap türü kararı ve Firebase bekliyor |
| [INT-005](../backlog/feature-backlog.md#int-005--e-fatura--e-smm) | e-Fatura / e-SMM | Canlıda (kısmen) | Nilvera ile canlıda (2026-11-14); ticari senaryo + "Alıcı reddetti" de canlıda (02:40); Paraşüt kapalı |
| [AI-005](../backlog/feature-backlog.md#ai-005--speech-to-text) | Speech-to-text | Ertelendi | Kullanıcı kararı 2026-11-20: şimdilik gereksiz masraf, gerekirse bakılacak. Değerlendirme taslağı ürün dalı `docs/ai-005-ses-degerlendirme` (+1) duruyor |

<details><summary>Canlıda olanlar (102)</summary>

| Kimlik | Başlık | Durum | Not |
|---|---|---|---|
| [INT-007](../backlog/feature-backlog.md#int-007--otomatik-fatura--e-belge-oluşturma) | Otomatik fatura / e-belge oluşturma | Canlıda | Elle "Belge kes", ödeme alırken kesme, otomatik kesme (varsayılan kapalı) ve ziyaret kapanınca öneri Nilvera ile canlıda. Bugün ekranında ziyaret "Tamamla" ile kapanınca belgesi kesilmemiş ücret varsa "Ziyaret kapandı: e-belge kes" penceresi kendiliğinden açılır (FE `dc97e7d2`, 2026-11-11; sekreter izni düzeltmesi `81dd69e0`, 2026-11-20 01:43). Önceki "eksik" notu yanlıştı (2026-11-20 düzeltildi). "Hesabı kapat" ekranı (CHECKOUT-001) gelince aynı öneri orada da çıkacak. Canlıda gerçek belge kesimi denenmedi |
| [AI-001](../backlog/feature-backlog.md#ai-001--ai-muayene-notu-yapılandırma) | AI muayene notu yapılandırma | Canlıda (2026-11-20 06:30) | Kod yayında (BE `5a7e5b8e`, panel `944ac06f`; [sürüm notu](../release-notes/2026-11-20-yapay-zeka-ve-kvkk.md)). Hiçbir klinikte açık değil, fon yok; Claude API anahtarı girilene kadar kapalı çalışır. Gerçek AI isteği denenmedi |
| [AI-002](../backlog/feature-backlog.md#ai-002--ai-hasta-geçmişi-özeti) | AI hasta geçmişi özeti | Canlıda (2026-11-20 06:30) | Kod yayında (BE `5a7e5b8e`, panel `944ac06f`; [sürüm notu](../release-notes/2026-11-20-yapay-zeka-ve-kvkk.md)). Hiçbir klinikte açık değil, fon yok; Claude API anahtarı girilene kadar kapalı çalışır. Gerçek AI isteği denenmedi |
| [AI-003](../backlog/feature-backlog.md#ai-003--ai-hasta-sahibi-bilgilendirmesi) | AI hasta sahibi bilgilendirmesi | Canlıda (2026-11-20 06:30) | Kod yayında (BE `5a7e5b8e`, panel `944ac06f`; [sürüm notu](../release-notes/2026-11-20-yapay-zeka-ve-kvkk.md)). Hiçbir klinikte açık değil, fon yok; Claude API anahtarı girilene kadar kapalı çalışır. Gerçek AI isteği denenmedi |
| [AI-004](../backlog/feature-backlog.md#ai-004--ai-taburcu-talimatı) | AI taburcu talimatı | Canlıda (2026-11-20 06:30) | Kod yayında (BE `5a7e5b8e`, panel `944ac06f`; [sürüm notu](../release-notes/2026-11-20-yapay-zeka-ve-kvkk.md)). Hiçbir klinikte açık değil, fon yok; Claude API anahtarı girilene kadar kapalı çalışır. Gerçek AI isteği denenmedi |
| [AI-007](../backlog/feature-backlog.md#ai-007--ai-kullanım-kotası) | AI kullanım kotası | Canlıda (2026-11-20 06:30) | Kod yayında (BE `5a7e5b8e`, panel `944ac06f`; [sürüm notu](../release-notes/2026-11-20-yapay-zeka-ve-kvkk.md)). Hiçbir klinikte açık değil, fon yok; Claude API anahtarı girilene kadar kapalı çalışır. Gerçek AI isteği denenmedi. Denemedeki klinik 0 kredi alır (kullanıcı kararı 2026-11-20) |
| [AI-008](../backlog/feature-backlog.md#ai-008--ai-maliyet-takibi) | AI maliyet takibi | Canlıda (2026-11-20 06:30) | Kod yayında (BE `5a7e5b8e`, panel `944ac06f`; [sürüm notu](../release-notes/2026-11-20-yapay-zeka-ve-kvkk.md)). Hiçbir klinikte açık değil, fon yok; Claude API anahtarı girilene kadar kapalı çalışır. Gerçek AI isteği denenmedi. Platform yönetiminde klinik ve kullanıcı bazlı kullanım dökümü |
| [AI-009](../backlog/feature-backlog.md#ai-009--ai-çıktı-onay-akışı) | AI çıktı onay akışı | Canlıda (2026-11-20 06:30) | Kod yayında (BE `5a7e5b8e`, panel `944ac06f`; [sürüm notu](../release-notes/2026-11-20-yapay-zeka-ve-kvkk.md)). Hiçbir klinikte açık değil, fon yok; Claude API anahtarı girilene kadar kapalı çalışır. Gerçek AI isteği denenmedi |
| [AI-010](../backlog/feature-backlog.md#ai-010--ai-audit-metadatası) | AI audit metadatası | Canlıda (2026-11-20 06:30) | Kod yayında (BE `5a7e5b8e`, panel `944ac06f`; [sürüm notu](../release-notes/2026-11-20-yapay-zeka-ve-kvkk.md)). Hiçbir klinikte açık değil, fon yok; Claude API anahtarı girilene kadar kapalı çalışır. Gerçek AI isteği denenmedi |
| [REPORT-008](../backlog/feature-backlog.md#report-008--işletme-performansı-panosu) | İşletme performansı panosu | Canlıda | Tamamlandı sayıldı (kullanıcı, 2026-11-16): üç bölüm canlıda; yeni gösterge istenirse ayrı iş açılır |
| [EXAM-015](../backlog/feature-backlog.md#exam-015--medical-note-lock) | Medical note lock | Canlıda | Tamamlandı sayıldı (kullanıcı, 2026-11-16): kilit ve ek not var; kilit açma bilerek yok (ADR-013) |
| [RECORD-006](../backlog/feature-backlog.md#record-006--birleşik-record-modeli-ve-tip-bazlı-dinamik-form) | Birleşik record modeli ve tip-bazlı dinamik form | Canlıda | ADR-043 pilot öncesi dilimleri 2026-11-15 yayınında (BE `dc36b64d`, panel `da734556`) |
| [TRIAL-002](../backlog/feature-backlog.md#trial-002--örnek-klinik-onboarding-seçimi) | Örnek klinik onboarding seçimi | Canlıda |  |
| [TRIAL-003](../backlog/feature-backlog.md#trial-003--örnek-klinik-sentetik-seed-verileri) | Örnek klinik sentetik seed verileri | Canlıda |  |
| [TRIAL-004](../backlog/feature-backlog.md#trial-004--trial-kısıtlama-politikası) | Trial kısıtlama politikası | Canlıda |  |
| [TRIAL-005](../backlog/feature-backlog.md#trial-005--opsiyonel-canlı-demo-akışı) | Opsiyonel canlı demo akışı | Canlıda | Gerçek SMTP ile demo e-postası denenmedi |
| [TRIAL-006](../backlog/feature-backlog.md#trial-006--trial-kullanım-kotası) | Trial kullanım kotası | Canlıda |  |
| [TRIAL-008](../backlog/feature-backlog.md#trial-008--trial-aktivasyon-ölçümleri) | Trial aktivasyon ölçümleri | Canlıda |  |
| [REPORT-003](../backlog/feature-backlog.md#report-003--rapor-favorileri) | Rapor favorileri | Canlıda |  |
| [REPORT-004](../backlog/feature-backlog.md#report-004--kaydedilmiş-rapor-filtreleri) | Kaydedilmiş rapor filtreleri | Canlıda |  |
| [REPORT-005](../backlog/feature-backlog.md#report-005--ortak-rapor-filtre-çubuğu) | Ortak rapor filtre çubuğu | Canlıda |  |
| [REPORT-006](../backlog/feature-backlog.md#report-006--claim-bazlı-rapor-görünürlüğü) | Claim bazlı rapor görünürlüğü | Canlıda | Uç başına yetki ayrıntısı doğrulanmadı |
| [REPORT-007](../backlog/feature-backlog.md#report-007--excelpdf-dışa-aktarma-politikası) | Excel/PDF dışa aktarma politikası | Canlıda |  |
| [UX-006](../backlog/feature-backlog.md#ux-006--global-search-ve-recent-navigation) | Global search ve recent navigation | Canlıda |  |
| [UX-008](../backlog/feature-backlog.md#ux-008--kişiye-özel-bildirimler-ve-onay-akışı-kalıcı-bildirim-modeli) | Kişiye özel bildirimler ve onay akışı (kalıcı bildirim modeli) | Canlıda |  |
| [EXAM-006](../backlog/feature-backlog.md#exam-006--muayene-şablonları) | Muayene şablonları | Canlıda |  |
| [EXAM-007](../backlog/feature-backlog.md#exam-007--tedavi-bundlepaketleri) | Tedavi bundle/paketleri | Canlıda |  |
| [EXAM-008](../backlog/feature-backlog.md#exam-008--doz-hesaplayıcı) | Doz hesaplayıcı | Canlıda |  |
| [EXAM-009](../backlog/feature-backlog.md#exam-009--kalıcı-alerji-ve-dikkat-uyarıları) | Kalıcı alerji ve dikkat uyarıları | Canlıda |  |
| [EXAM-010](../backlog/feature-backlog.md#exam-010--muayene-sırasında-hızlı-labreçetegörüntüleme-bağlantısı) | Muayene sırasında hızlı lab/reçete/görüntüleme bağlantısı | Canlıda |  |
| [EXAM-011](../backlog/feature-backlog.md#exam-011--klinik-snippet-sistemi) | Klinik snippet sistemi | Canlıda |  |
| [EXAM-012](../backlog/feature-backlog.md#exam-012--klinik-bazlı-snippet-yönetimi) | Klinik bazlı snippet yönetimi | Canlıda |  |
| [CHECKIN-001](../backlog/feature-backlog.md#checkin-001--check-in-workflow) | Check-in workflow | Canlıda |  |
| [CHECKIN-002](../backlog/feature-backlog.md#checkin-002--check-in-sırasında-medical-note-şablonu) | Check-in sırasında medical note şablonu | Canlıda |  |
| [CHECKIN-003](../backlog/feature-backlog.md#checkin-003--check-in-sırasında-bundle-seçimi) | Check-in sırasında bundle seçimi | Canlıda |  |
| [CHECKIN-004](../backlog/feature-backlog.md#checkin-004--check-in-sırasında-invoiceestimate-seçimi-veya-oluşturma) | Check-in sırasında invoice/estimate seçimi veya oluşturma | Canlıda |  |
| [CHECKIN-005](../backlog/feature-backlog.md#checkin-005--ziyaret-yaşam-döngüsü-ve-durum-geçişleri) | Ziyaret yaşam döngüsü ve durum geçişleri | Canlıda |  |
| [CHECKIN-010](../backlog/feature-backlog.md#checkin-010--randevulu-hasta-gelmedi-no-show-işareti) | Randevulu hasta gelmedi (no-show) işareti | Canlıda |  |
| [CHECKIN-012](../backlog/feature-backlog.md#checkin-012--acil-işareti) | Acil işareti | Canlıda |  |
| [CHECKIN-013](../backlog/feature-backlog.md#checkin-013--bugün-satırında-hasta-uyarı-rozetleri) | Bugün satırında hasta uyarı rozetleri | Canlıda |  |
| [CHECKIN-014](../backlog/feature-backlog.md#checkin-014--hekim-için-benim-hastalarım-filtresi) | Hekim için "Benim hastalarım" filtresi | Canlıda |  |
| [FIN-005](../backlog/feature-backlog.md#fin-005--müşteri-kredisi-ve-mahsup-fazla-ödeme) | Müşteri kredisi ve mahsup (fazla ödeme) | Canlıda |  |
| [FIN-008](../backlog/feature-backlog.md#fin-008--hizmet-kataloğu) | Hizmet kataloğu | Canlıda |  |
| [RECORD-001](../backlog/feature-backlog.md#record-001--recordfinans-bağlantısı-görünürlüğü) | Record–finans bağlantısı görünürlüğü | Canlıda |  |
| [RECORD-002](../backlog/feature-backlog.md#record-002--record-audit-history) | Record audit history | Canlıda |  |
| [RECORD-005](../backlog/feature-backlog.md#record-005--lot-expiry-route-ve-site-izlenebilirliği) | Lot, expiry, route ve site izlenebilirliği | Canlıda |  |
| [RECORD-008](../backlog/feature-backlog.md#record-008--reçete-iptali-ve-kesinleşmiş-muayenede-düzeltme-yolu) | Reçete iptali ve kesinleşmiş muayenede düzeltme yolu | Canlıda |  |
| [PORTAL-001](../backlog/feature-backlog.md#portal-001--hasta-sahibi-portalı) | Hasta sahibi portalı | Canlıda |  |
| [PORTAL-006](../backlog/feature-backlog.md#portal-006--portal-kimliği-davet-ve-müşteri-bağı) | Portal kimliği, davet ve müşteri bağı | Canlıda |  |
| [PORTAL-007](../backlog/feature-backlog.md#portal-007--portal-kvkk-sürümlü-kabul-bildirim-tercihi-veri-talebi) | Portal KVKK: sürümlü kabul, bildirim tercihi, veri talebi | Canlıda |  |
| [PORTAL-008](../backlog/feature-backlog.md#portal-008--portal-api-ayrımı-ve-kiracı-izolasyonu) | Portal API ayrımı ve kiracı izolasyonu | Canlıda | Çapraz kiracı test kapsamı doğrulanmadı |
| [PORTAL-009](../backlog/feature-backlog.md#portal-009--klinik-panelinde-portal-yönetimi) | Klinik panelinde portal yönetimi | Canlıda | 2026-12-03: davet akışta, toplu davet, Sekreter ve Veteriner de davet eder |
| [PORTAL-010](../backlog/feature-backlog.md#portal-010--portal-bildirimleri-e-posta-whatsapp-bağlantısı-push) | Portal bildirimleri (e-posta, WhatsApp bağlantısı, push) | Canlıda |  |
| [PORTAL-011](../backlog/feature-backlog.md#portal-011--portal-hesabını-silme-self-servis) | Portal hesabını silme (self-servis) | Canlıda | Migration 2026-11-10 canlı kurulumda uygulandı |
| [TIMELINE-001](../backlog/feature-backlog.md#timeline-001--hasta-timeline) | Hasta timeline | Canlıda |  |
| [TIMELINE-002](../backlog/feature-backlog.md#timeline-002--timeline-olay-modeli) | Timeline olay modeli | Canlıda |  |
| [TIMELINE-003](../backlog/feature-backlog.md#timeline-003--timeline-filtreleri) | Timeline filtreleri | Canlıda |  |
| [TIMELINE-004](../backlog/feature-backlog.md#timeline-004--timeline-derin-bağlantıları) | Timeline derin bağlantıları | Canlıda |  |
| [IMG-001](../backlog/feature-backlog.md#img-001--görüntüleme-kayıtları) | Görüntüleme kayıtları | Canlıda | Tarayıcı denemesi doğrulanmadı |
| [IMG-002](../backlog/feature-backlog.md#img-002--röntgen-yükleme-ve-görüntüleme) | Röntgen yükleme ve görüntüleme | Canlıda |  |
| [IMG-003](../backlog/feature-backlog.md#img-003--ultrason-kayıtları) | Ultrason kayıtları | Canlıda |  |
| [IMG-004](../backlog/feature-backlog.md#img-004--klinik-fotoğraf-ve-video) | Klinik fotoğraf ve video | Canlıda |  |
| [IMG-007](../backlog/feature-backlog.md#img-007--görüntüleme-ile-muayene-bağlantısı) | Görüntüleme ile muayene bağlantısı | Canlıda |  |
| [IMG-008](../backlog/feature-backlog.md#img-008--görüntüleme-ile-timeline-bağlantısı) | Görüntüleme ile timeline bağlantısı | Canlıda |  |
| [APPT-001](../backlog/feature-backlog.md#appt-001--kliniğe-özel-online-randevu-sayfası) | Kliniğe özel online randevu sayfası | Canlıda |  |
| [APPT-002](../backlog/feature-backlog.md#appt-002--klinik-bazlı-benzersiz-randevu-bağlantısı) | Klinik bazlı benzersiz randevu bağlantısı | Canlıda |  |
| [APPT-003](../backlog/feature-backlog.md#appt-003--hasta-sahibi-kayıtlı-hayvan-seçimi) | Hasta sahibi kayıtlı hayvan seçimi | Canlıda |  |
| [APPT-004](../backlog/feature-backlog.md#appt-004--online-akışta-yeni-hayvan-ekleme) | Online akışta yeni hayvan ekleme | Canlıda |  |
| [APPT-005](../backlog/feature-backlog.md#appt-005--tanımlanabilir-randevu-nedenleri) | Tanımlanabilir randevu nedenleri | Canlıda |  |
| [APPT-006](../backlog/feature-backlog.md#appt-006--randevu-nedeni-varsayılan-süre) | Randevu nedeni varsayılan süre | Canlıda |  |
| [APPT-007](../backlog/feature-backlog.md#appt-007--neden-ile-hekimkaynak-eşleştirmesi) | Neden ile hekim/kaynak eşleştirmesi | Canlıda |  |
| [APPT-008](../backlog/feature-backlog.md#appt-008--yalnızca-müsait-gün-ve-saatler) | Yalnızca müsait gün ve saatler | Canlıda |  |
| [APPT-009](../backlog/feature-backlog.md#appt-009--randevu-talebi-oluşturma) | Randevu talebi oluşturma | Canlıda |  |
| [APPT-010](../backlog/feature-backlog.md#appt-010--bekleyen-randevu-talepleri-kuyruğu) | Bekleyen randevu talepleri kuyruğu | Canlıda |  |
| [APPT-011](../backlog/feature-backlog.md#appt-011--kabul-reddet-yeniden-planla) | Kabul, reddet, yeniden planla | Canlıda |  |
| [APPT-012](../backlog/feature-backlog.md#appt-012--onay-ve-red-mesaj-şablonları) | Onay ve red mesaj şablonları | Canlıda |  |
| [APPT-013](../backlog/feature-backlog.md#appt-013--e-posta-bildirimleri) | E-posta bildirimleri | Canlıda |  |
| [APPT-014](../backlog/feature-backlog.md#appt-014--randevu-hatırlatma-tercihleri) | Randevu hatırlatma tercihleri | Canlıda |  |
| [APPT-015](../backlog/feature-backlog.md#appt-015--bildirim-merkezi) | Bildirim merkezi | Canlıda |  |
| [APPT-016](../backlog/feature-backlog.md#appt-016--takvimde-filtrelenebilir-pending-görünüm) | Takvimde filtrelenebilir pending görünüm | Canlıda |  |
| [APPT-017](../backlog/feature-backlog.md#appt-017--inline-müşteri-oluşturma-klinik-içi) | Inline müşteri oluşturma (klinik içi) | Canlıda |  |
| [APPT-018](../backlog/feature-backlog.md#appt-018--inline-hasta-oluşturma-klinik-içi) | Inline hasta oluşturma (klinik içi) | Canlıda |  |
| [APPT-019](../backlog/feature-backlog.md#appt-019--oluşturulan-kaydın-randevu-bağlamına-geri-bağlanması) | Oluşturulan kaydın randevu bağlamına geri bağlanması | Canlıda |  |
| [INT-008](../backlog/feature-backlog.md#int-008--hbs-e-reçete-ve-ats-aşı-kaydı-yardımcısı) | HBS e-Reçete ve ATS aşı kaydı yardımcısı | Canlıda | Tarayıcıda ve pilot hekimle denenmedi |
| [MOBILE-001](../backlog/feature-backlog.md#mobile-001--hasta-sahibi-mobil-deneyimi-pwa) | Hasta sahibi mobil deneyimi (PWA) | Canlıda |  |
| [MOBILE-003](../backlog/feature-backlog.md#mobile-003--push-bildirim-altyapısı) | Push bildirim altyapısı | Canlıda | Kod canlıda ama kapalı: FCM anahtarı yok; MOBILE-002'ye bağlı |
| [MOBILE-004](../backlog/feature-backlog.md#mobile-004--veterinerçalışan-mobil-deneyimi) | Veteriner/çalışan mobil deneyimi | Canlıda | Gerçek cihazda denenmedi |
| [SEC-001](../backlog/feature-backlog.md#sec-001--hesap-kilitleme-ve-giriş-denemesi-koruması) | Hesap kilitleme ve giriş denemesi koruması | Canlıda |  |
| [WEB-001](../backlog/feature-backlog.md#web-001--tanıtım-sitesi-metin-ve-dil-düzeltmeleri-adr-022-boş-iddialar) | Tanıtım sitesi metin ve dil düzeltmeleri (ADR-022, boş iddialar) | Canlıda |  |
| [WEB-002](../backlog/feature-backlog.md#web-002--tanıtım-sitesi-mobil-menü-ve-erişilebilirlik) | Tanıtım sitesi mobil menü ve erişilebilirlik | Canlıda |  |
| [WEB-003](../backlog/feature-backlog.md#web-003--tanıtım-sitesi-teknik-seo-robots-sitemap-canonical-og-json-ld-prerender) | Tanıtım sitesi teknik SEO (robots, sitemap, canonical, OG, JSON-LD, prerender) | Canlıda |  |
| [WEB-004](../backlog/feature-backlog.md#web-004--ana-sayfanın-problem-odaklı-yeniden-yazımı) | Ana sayfanın problem odaklı yeniden yazımı | Canlıda |  |
| [WEB-005](../backlog/feature-backlog.md#web-005--tanıtım-için-gerçek-ekran-görüntüleri-anonim-test-verisi) | Tanıtım için gerçek ekran görüntüleri (anonim test verisi) | Canlıda |  |
| [WEB-007](../backlog/feature-backlog.md#web-007--paketler-sayfası-fiyat-kararı-ve-backend-plan-kataloğu-ile-tek-kaynak) | Paketler sayfası: fiyat kararı ve backend plan kataloğu ile tek kaynak | Canlıda |  |
| [PARTNER-001](../backlog/feature-backlog.md#partner-001--satış-ortağı-ve-indirim-kodu-v1) | Satış ortağı ve indirim kodu v1 | Canlıda | Satış ortakları ekranı tarayıcıda denenmedi |
| [BILL-001](../backlog/feature-backlog.md#bill-001--yıllık-ödeme-dönemi-faturalandırma) | Yıllık ödeme dönemi (faturalandırma) | Canlıda |  |
| [BILL-002](../backlog/feature-backlog.md#bill-002--panel-finalize-ucu-ödemeyi-doğrulamadan-aboneliği-etkinleştiriyor) | Panel "finalize" ucu ödemeyi doğrulamadan aboneliği etkinleştiriyor | Canlıda | Gerçek iyzico ile denenmedi; canlı anahtar yok |
| [BILL-003](../backlog/feature-backlog.md#bill-003--süresi-dolmuş-denemede-üst-plana-geçiş-1-kuruş-çekiyor) | Süresi dolmuş denemede üst plana geçiş 1 kuruş çekiyor | Canlıda | Gerçek iyzico ile denenmedi; canlı anahtar yok |
| [BILL-004](../backlog/feature-backlog.md#bill-004--ödeme-alınıyor-ama-abonelik-açılmıyor-iptal-sonrası-geçersiz-token) | Ödeme alınıyor ama abonelik açılmıyor; iptal sonrası "Geçersiz token" | Canlıda | iyzico sandbox'ta denendi; canlı anahtar yok |
| [BILL-005](../backlog/feature-backlog.md#bill-005--çift-ödeme-aynı-denemede-ikinci-ödeme-otomatik-iade) | Çift ödeme: aynı denemede ikinci ödeme otomatik iade | Canlıda | iyzico sandbox'ta denendi; canlı anahtar yok |
| [TIER-001](../backlog/feature-backlog.md#tier-001--paket-özelliklerinin-uygulamada-zorlanması) | Paket özelliklerinin uygulamada zorlanması | Canlıda | Panel ekranları tarayıcıda görülmedi |
| [TIER-024](../backlog/feature-backlog.md#tier-024--tam-veri-geçişi-klinik-geçmiş-bakiye-hesap-hareketleri-randevu-ürün) | Tam veri geçişi (klinik geçmiş, bakiye, hesap hareketleri, randevu, ürün) | Canlıda | E-vet pilot düzeltmeleri iki turda canlıda (2026-11-14 02:40, 2026-11-15 06:33); kullanıcı yeniden deneyecek |

</details>

## P2 (65 madde)

Planlandı: 8 · Araştırılacak: 10 · Canlıda (kısmen): 10 · Canlıda: 32 · Ertelendi: 5

| Kimlik | Başlık | Durum | Not |
|---|---|---|---|
| [UX-009](../backlog/feature-backlog.md#ux-009--menü-görünümünün-son-hali-satırlar-netleşince) | Menü görünümünün son hali (satırlar netleşince) | Planlandı |  |
| [APPT-023](../backlog/feature-backlog.md#appt-023--sms-bildirimleri) | SMS bildirimleri | Planlandı |  |
| [INT-003](../backlog/feature-backlog.md#int-003--sms-entegrasyonu) | SMS entegrasyonu | Planlandı | Deneme dalında ertelendi olarak işaretleniyor (SMS deneme kaydından çıkarıldı) |
| [INT-004](../backlog/feature-backlog.md#int-004--whatsapp-entegrasyonu) | WhatsApp entegrasyonu | Canlıda | 2026-12-01: tek tık (12:20) ve otomatik Meta Cloud API (19:03, ADR-057). Gerçek Meta hesabıyla denenmedi |
| [INT-006](../backlog/feature-backlog.md#int-006--pos-ve-online-ödeme) | POS ve online ödeme | Planlandı |  |
| [WEB-008](../backlog/feature-backlog.md#web-008--tanıtım-sitesinin-ayrı-derlemesi-ve-çerezsiz-ziyaret-sayacı) | Tanıtım sitesinin ayrı derlemesi ve çerezsiz ziyaret sayacı | Planlandı | Sıraya alındı (kullanıcı 2026-11-22, sıra 4) |
| [TIER-011](../backlog/feature-backlog.md#tier-011--hekim-mobil-uygulaması) | Hekim mobil uygulaması | Planlandı |  |
| [TRIAL-010](../backlog/feature-backlog.md#trial-010--kiracı-kapatma-ve-veri-imha-akışı) | Kiracı kapatma ve veri imha akışı | Canlıda | 2026-12-01 19:03 (ADR-058). `purge-tenant` Linux'ta denenmedi |
| [TIER-012](../backlog/feature-backlog.md#tier-012--iys-ve-tarbil-araştırması) | İYS ve Tarbil araştırması | Planlandı | Araştırma bitti, ADR-046 kabul; ticari ileti gönderimi canlıda kapalı |
| [PORTAL-005](../backlog/feature-backlog.md#portal-005--dijital-onam-ve-imza) | Dijital onam ve imza | Araştırılacak | Sıraya alındı (kullanıcı 2026-11-22, sıra 6; başlamadan onay biçimi kararı: "okudum, onaylıyorum" mı e-imza mı) |
| [MSG-001](../backlog/feature-backlog.md#msg-001--klinik-inbox) | Klinik inbox | Araştırılacak | Sıraya alındı (kullanıcı 2026-11-22, sıra 5; önce araştırma ve tasarım) |
| [MSG-002](../backlog/feature-backlog.md#msg-002--iki-yönlü-mesajlaşma) | İki yönlü mesajlaşma | Araştırılacak | Sıraya alındı (kullanıcı 2026-11-22, sıra 5; önce araştırma ve tasarım) |
| [MSG-003](../backlog/feature-backlog.md#msg-003--konuşmaya-attachment) | Konuşmaya attachment | Araştırılacak | Sıraya alındı (kullanıcı 2026-11-22, sıra 5; önce araştırma ve tasarım) |
| [MSG-004](../backlog/feature-backlog.md#msg-004--konuşmadan-görev-oluşturma) | Konuşmadan görev oluşturma | Araştırılacak | Sıraya alındı (kullanıcı 2026-11-22, sıra 5; önce araştırma ve tasarım) |
| [MSG-005](../backlog/feature-backlog.md#msg-005--konuşmayı-hasta-ile-ilişkilendirme) | Konuşmayı hasta ile ilişkilendirme | Araştırılacak | Sıraya alındı (kullanıcı 2026-11-22, sıra 5; önce araştırma ve tasarım) |
| [MSG-006](../backlog/feature-backlog.md#msg-006--konuşma-arşivleme-ve-kapatma) | Konuşma arşivleme ve kapatma | Araştırılacak | Sıraya alındı (kullanıcı 2026-11-22, sıra 5; önce araştırma ve tasarım) |
| [IMG-005](../backlog/feature-backlog.md#img-005--dicom-desteği-araştırması) | DICOM desteği araştırması | Araştırılacak |  |
| [IMG-006](../backlog/feature-backlog.md#img-006--dijital-röntgen-cihazı-entegrasyonu-araştırması) | Dijital röntgen cihazı entegrasyonu araştırması | Araştırılacak |  |
| [INT-001](../backlog/feature-backlog.md#int-001--laboratuvar-cihazı-entegrasyonu-araştırması) | Laboratuvar cihazı entegrasyonu araştırması | Araştırılacak | 2026-12-04 19:55: cihaz entegrasyonu canlıda (ADR-059); gerçek cihaz bağlantısı klinik bilgisi bekliyor. Backlog durumu güncellenmedi |
| [RECORD-003](../backlog/feature-backlog.md#record-003--record-attachment) | Record attachment | Canlıda (kısmen) | Dosya eki yalnız görüntüleme ve lab kayıtlarında |
| [PORTAL-002](../backlog/feature-backlog.md#portal-002--portal-hayvan-profili) | Portal hayvan profili | Canlıda (kısmen) | Fotoğraf, belge, not, ziyaret yok |
| [PORTAL-003](../backlog/feature-backlog.md#portal-003--portal-reminders-visits-ve-documents) | Portal reminders, visits ve documents | Canlıda (kısmen) | Ziyaret ve belge listesi yok |
| [PORTAL-004](../backlog/feature-backlog.md#portal-004--açık-fatura-görüntüleme) | Açık fatura görüntüleme | Canlıda (kısmen) | Bakiye/ödeme var; fatura modeli yok (ADR-012) |
| [APPT-036](../backlog/feature-backlog.md#appt-036--provider-seçimlerinde-uygunluk-ve-rol-filtresi) | Provider seçimlerinde uygunluk ve rol filtresi | Canlıda (kısmen) | Hekim filtresi yalnız geliş diyaloğunda |
| [APPT-026](../backlog/feature-backlog.md#appt-026--kayıtlı-filtreler-ve-talep-görünüm-tercihleri) | Kayıtlı filtreler ve talep görünüm tercihleri | Canlıda (kısmen) | Kayıtlı filtreler randevu takviminde ve talep listesinde canlıda (2026-11-20 20:28; panel `d5edb75a`). "Talep görünüm tercihleri"nin geri kalanı doğrulanmadı |
| [REF-001](../backlog/feature-backlog.md#ref-001--ilaç-rehberi-ve-lab-değer-işareti) | İlaç rehberi ve lab değer işareti | Canlıda (kısmen) | Dilim 2–3 canlıda (2026-11-22 22:45): lab değer satırları, düşük/normal/yüksek işareti, önceki değer ve eğilim; Stok > İlaç rehberi, ürün bağı, reçetede hedef tür notu. Katalog boş; toplu veri Bakanlık izniyle (Dilim 1) |
| [APPT-025](../backlog/feature-backlog.md#appt-025--kaynak-bazlı-takvim) | Kaynak bazlı takvim | Canlıda (kısmen) | 1. dilim canlıda (2026-11-22 22:45; [ADR-053](../decisions/ADR-053-kaynak-bazli-takvim.md) kabul): Tanımlar > Oda ve cihazlar, randevuya oda ve cihaz, gün görünümünde kaynak sütunları, kapasite aşımında 409. Sonraki dilimler ADR'de |
| [TIER-014](../backlog/feature-backlog.md#tier-014--ai-altyapısı-ve-ilk-özellik-denemesi) | AI altyapısı ve ilk özellik denemesi | Canlıda (kısmen) | Altyapı (sağlayıcıdan bağımsız katman, token ve maliyet kaydı) ve hasta geçmişi özeti (AI-002) canlıda (2026-11-20 06:30). Pilotta erken deneme Claude API anahtarını ve bakiyeyi bekliyor; gerçek AI isteği denenmedi |
| [TIER-013](../backlog/feature-backlog.md#tier-013--ai-eklentisi-kredi-kota-ve-fon) | AI eklentisi: kredi, kota ve fon | Canlıda (kısmen) | Kota ve hediye kredi (klinik başına aylık: Temel 0, Profesyonel 500, Kurumsal 2.000; denemede 0), kullanım ve maliyet takibi, maliyet sınırları, platform yöneticisinin elle fon tanımlaması canlıda (2026-11-20 06:30, AI-007/008). Kliniğin kendisinin ek kredi satın alması (iyzico) yok |
| [UX-007](../backlog/feature-backlog.md#ux-007--rol-bazlı-ayrı-menüler) | Rol bazlı ayrı menüler | Ertelendi |  |
| [FIN-006](../backlog/feature-backlog.md#fin-006--çoklu-para-birimi) | Çoklu para birimi | Ertelendi |  |
| [FIN-007](../backlog/feature-backlog.md#fin-007--eski-ödemelerin-bağlanması-ve-açılış-bakiyesi) | Eski ödemelerin bağlanması ve açılış bakiyesi | Ertelendi | İçe aktarmada açılış bakiyesi var (TIER-024); elle kayıt ertelendi |
| [FIN-009](../backlog/feature-backlog.md#fin-009--düzeltme-yetkisinin-kontrollü-gevşetilmesi) | Düzeltme yetkisinin kontrollü gevşetilmesi | Ertelendi |  |
| [RECORD-007](../backlog/feature-backlog.md#record-007--muayene-yeniden-açma-ve-revizyon-geçmişi) | Muayene yeniden açma ve revizyon geçmişi | Ertelendi |  |

<details><summary>Canlıda olanlar (30)</summary>

| Kimlik | Başlık | Durum | Not |
|---|---|---|---|
| [APPT-024](../backlog/feature-backlog.md#appt-024--randevu-talebi-geçmişi-ve-denetim-izi) | Randevu talebi geçmişi ve denetim izi | Canlıda | Canlıda (2026-11-22 22:45): talep ayrıntısında durum geçmişi ve oluşan randevu satırı. Randevudan talebe geri bağlantı ve portal "taleplerim" geçmişi kapsam dışı |
| [CHECKOUT-001](../backlog/feature-backlog.md#checkout-001--ziyaret-kapanışı-ve-tahsilat-orkestrasyonu) | Ziyaret kapanışı ve tahsilat orkestrasyonu | Canlıda | Canlıda (2026-11-20 API 20:27, panel 20:28): Bugün'de ve kesinleşmiş muayeneden "Hesabı kapat" paneli, kapanışta e-belge önerisi; okuma ucu `GET /visits/{id}/checkout-summary` ([sürüm notu](../release-notes/2026-11-20-hesabi-kapat-asi-saati.md)). 2026-11-22: gelişe bağlı olmayan borç etiketi düzeltildi. Gerçek tahsilatla canlıda denenmedi |
| [HOSP-004](../backlog/feature-backlog.md#hosp-004--vital-ölçümü-ve-yatış-izlemi) | Vital ölçümü ve yatış izlemi | Canlıda | Backend `e667628d` (2026-11-21 13:31), ekran panel `dd8ad7e2` (14:55) |
| [AI-006](../backlog/feature-backlog.md#ai-006--doğal-dille-hasta-kayıtlarında-arama) | Doğal dille hasta kayıtlarında arama | Canlıda (2026-11-20 06:30) | Kod yayında (BE `5a7e5b8e`, panel `944ac06f`; [sürüm notu](../release-notes/2026-11-20-yapay-zeka-ve-kvkk.md)). Hiçbir klinikte açık değil, fon yok; Claude API anahtarı girilene kadar kapalı çalışır. Gerçek AI isteği denenmedi |
| [TRIAL-009](../backlog/feature-backlog.md#trial-009--sürümlü-kullanım-şartları-ve-hukuki-metin-kabulü) | Sürümlü kullanım şartları ve hukuki metin kabulü | Canlıda | Metinler yayında; hukukçu görüşü beklenmiyor (2026-11-09) |
| [EXAM-013](../backlog/feature-backlog.md#exam-013--bundle-kalem-seçimi-ve-miktar-düzenleme) | Bundle kalem seçimi ve miktar düzenleme | Canlıda | 2026-11-11 main, canlı sürümde |
| [RECORD-004](../backlog/feature-backlog.md#record-004--record-duplicate) | Record duplicate | Canlıda | Reçete/tedavi kopyası; canlı sürümde |
| [APPT-020](../backlog/feature-backlog.md#appt-020--kopyalanabilir-html-randevu-butonu) | Kopyalanabilir HTML randevu butonu | Canlıda |  |
| [APPT-021](../backlog/feature-backlog.md#appt-021--iframe-embed-kodu) | iframe embed kodu | Canlıda |  |
| [APPT-022](../backlog/feature-backlog.md#appt-022--klinik-logo-ve-renk-özelleştirmesi) | Klinik logo ve renk özelleştirmesi | Canlıda | Tarayıcıda görülmedi |
| [SEC-002](../backlog/feature-backlog.md#sec-002--izinlerin-jwtde-taşınması-ve-yetki-geri-alma-gecikmesi) | İzinlerin JWT'de taşınması ve yetki geri alma gecikmesi | Canlıda |  |
| [WEB-006](../backlog/feature-backlog.md#web-006--yeni-tanıtım-sayfaları-özellikler-defterler-ve-kvkk-geçiş-iletişimdemo-hakkımızdadestek) | Yeni tanıtım sayfaları: Özellikler, Defterler ve KVKK, Geçiş, İletişim/Demo, Hakkımızda/Destek | Canlıda | İçerik kalitesi doğrulanmadı |
| [TIER-002](../backlog/feature-backlog.md#tier-002--klinik-web-sitesi-oluşturucu) | Klinik web sitesi oluşturucu | Canlıda | Site Node süreci canlıda (`/k/*`); hazır fotoğraf setinin lisansı açık |
| [TIER-003](../backlog/feature-backlog.md#tier-003--otomatik-hatırlatıcılar) | Otomatik hatırlatıcılar | Canlıda | "Uzun süredir gelmedi" kuralı İYS/ticari ileti onayına kadar göndermez |
| [TIER-004](../backlog/feature-backlog.md#tier-004--gelişmiş-raporlar) | Gelişmiş raporlar | Canlıda | Varsayımlar kullanıcı onayı bekliyor |
| [TIER-005](../backlog/feature-backlog.md#tier-005--otomatik-aşı-sihirbazı) | Otomatik aşı sihirbazı | Canlıda |  |
| [TIER-006](../backlog/feature-backlog.md#tier-006--mobil-barkod) | Mobil barkod | Canlıda | Kamerayla okutma 2026-11-23 09:45'ten beri tüm paketlerde. Gerçek telefon kamerasıyla denenmedi |
| [TIER-007](../backlog/feature-backlog.md#tier-007--patron-ekranı) | Patron ekranı | Canlıda | Tarayıcıda görülmedi; varsayımlar onay bekliyor |
| [TIER-008](../backlog/feature-backlog.md#tier-008--çoklu-kasa-ve-nakit-yönetimi) | Çoklu kasa ve nakit yönetimi | Canlıda | Çoklu kasa; küçük açıklar backlog notunda |
| [TIER-009](../backlog/feature-backlog.md#tier-009--api-erişimi) | API erişimi | Canlıda | İlk dilim (salt okunur API anahtarı) |
| [TIER-010](../backlog/feature-backlog.md#tier-010--size-özel-geliştirmeler) | Size özel geliştirmeler | Canlıda | Sınır/yetki/durum akışı varsayım, onay bekliyor |
| [TIER-015](../backlog/feature-backlog.md#tier-015--veteriner-bul) | Veteriner bul | Canlıda | Veteriner bul site haritası robots.txt'ye eklenmedi |
| [TIER-016](../backlog/feature-backlog.md#tier-016--randevu-talebinde-kaynak-bilgisi) | Randevu talebinde kaynak bilgisi | Canlıda |  |
| [TIER-017](../backlog/feature-backlog.md#tier-017--herkese-açık-en-yakın-müsait-saat) | Herkese açık en yakın müsait saat | Canlıda |  |
| [TIER-018](../backlog/feature-backlog.md#tier-018--bekleme-listesi) | Bekleme listesi | Canlıda | Test düzeltmesi (İstanbul günü) main'de; yalnız test, canlıyı etkilemez |
| [TIER-019](../backlog/feature-backlog.md#tier-019--hatırlatmada-onayla--iptal-et) | Hatırlatmada onayla / iptal et | Canlıda |  |
| [TIER-020](../backlog/feature-backlog.md#tier-020--hatırlatmada-takvime-ekle) | Hatırlatmada takvime ekle | Canlıda |  |
| [TIER-021](../backlog/feature-backlog.md#tier-021--rakip-programdan-veri-aktarımı-ve-kurulum-görüşmesi) | Rakip programdan veri aktarımı ve kurulum görüşmesi | Canlıda | Panel tarayıcıda görülmedi |
| [TIER-022](../backlog/feature-backlog.md#tier-022--ilk-hafta-rehberleri) | İlk hafta rehberleri | Canlıda | Karşılama afişi tasarımı da canlıda (FE `9f49fb1c`, 03:11) |
| [TIER-023](../backlog/feature-backlog.md#tier-023--paketler-sayfası-okunurluğu) | Paketler sayfası okunurluğu | Canlıda |  |
| [PORTAL-013](../backlog/feature-backlog.md#portal-013--yatıştaki-hastayı-portaldan-canlı-izleme-kamera-bağlantısı) | Yatıştaki hastayı portaldan canlı izleme (kamera bağlantısı) | Planlandı | Vetinity görüntü almaz; yalnız kliniğin bağlantısı |

</details>

## P3 (11 madde)

Planlandı: 2 · Araştırılacak: 7 · Canlıda (kısmen): 1 · Ertelendi: 1

| Kimlik | Başlık | Durum | Not |
|---|---|---|---|
| [APPT-030](../backlog/feature-backlog.md#appt-030--whatsapp-bildirimleri) | WhatsApp bildirimleri | Canlıda (kısmen) | Hatırlatma WhatsApp'tan: tek tık ve otomatik (2026-12-01, INT-004); onay kanalı ve gerçek Meta gönderimi yok |
| [APPT-033](../backlog/feature-backlog.md#appt-033--qr-kod-ile-randevu-sayfası) | QR kod ile randevu sayfası | Planlandı |  |
| [UX-010](../backlog/feature-backlog.md#ux-010--ingilizce-dil-desteği) | İngilizce dil desteği | Planlandı | P3'e alındı (kullanıcı, 2026-11-17): sonra yapılacak |
| [EXAM-014](../backlog/feature-backlog.md#exam-014--item-rules-bundle-ve-record-oluşturma) | Item rules (bundle ve record oluşturma) | Araştırılacak |  |
| [APPT-027](../backlog/feature-backlog.md#appt-027--javascript-booking-widget) | JavaScript booking widget | Araştırılacak |  |
| [APPT-028](../backlog/feature-backlog.md#appt-028--online-depozito) | Online depozito | Araştırılacak |  |
| [APPT-029](../backlog/feature-backlog.md#appt-029--depozito-iade-ve-iptal-politikaları) | Depozito iade ve iptal politikaları | Araştırılacak |  |
| [APPT-031](../backlog/feature-backlog.md#appt-031--google-calendar-senkronizasyonu) | Google Calendar senkronizasyonu | Araştırılacak |  |
| [APPT-032](../backlog/feature-backlog.md#appt-032--ics--apple-calendar--outlook-desteği) | .ics / Apple Calendar / Outlook desteği | Araştırılacak |  |
| [APPT-035](../backlog/feature-backlog.md#appt-035--ai-destekli-uygun-saat-önerisi) | AI destekli uygun saat önerisi | Araştırılacak |  |
| [APPT-034](../backlog/feature-backlog.md#appt-034--mini-klinik-sayfası) | Mini klinik sayfası | Ertelendi | TIER-002 kapsamına alındı |

## P4: şu an olmayanlar (28 madde, kullanıcı önceliklendirecek)

Kaynak: koordinatör bildirimi 2026-11-23 (kullanıcı isteği: kaybolmasın, sonra bakılacak) ve `C:Vetinitykoordinator-notlarikolayvet-fiyat-karsilastirma.md` §3 (depo dışında). Rakip karşılaştırmasında rakipte olup bizde olmayanlar. Kullanıcının önceliklendirmesini bekliyor; koordinatör önerisi: ilk 3 madde pilottan önce.

| No | Grup | Madde | İlgili | Not |
|---|---|---|---|---|
| 1 | Pilot için gerekebilecekler | ~~Reçete, aşı kartı, muayene/epikriz çıktısı~~ | — | Canlıda 2026-12-06 02:47 (A5 cep kartı); gerçek yazıcıda denenmedi |
| 2 |  | Hasta/müşteri kartına belge-dosya ekleme | RECORD-003 (kısmi) | S–M |
| 3 |  | ~~Deneme süresini uzatma / ücretsiz pilot tanımlama~~ | — | ILK10 (3 ay ücretsiz) ile kapandı (koordinatör, 2026-12-05) |
| 4 |  | ~~e-Fatura / e-Arşiv~~ | — | Canlıda (koordinatör, 2026-12-05) |
| 5 |  | Online ödeme | — | iyzico canlı anahtarı ertelendi |
| 6 | Satıştan önce | SMS | INT-003 | M; ücretli hesap |
| 7 |  | ~~Otomatik WhatsApp~~ | INT-004 | Canlıda 2026-12-01 (ADR-057); gerçek Meta hesabı bekleniyor |
| 8 |  | İYS | TIER-012 |  |
| 9 |  | Toplu fiyat güncelleme | yeni | S |
| 10 |  | Telefon uygulaması + push | MOBILE-002/003 | Mağaza hesapları ertelendi |
| 11 |  | Yapay zekâ canlıda çalışmıyor | ADR-044 D4 | API anahtarı ve bakiye yok |
| 12 | Sonra | POS / yazarkasa | INT-006 | L |
| 13 |  | Tedarikçi kartı, alış faturası, tedarikçi ödemeleri | yeni | M |
| 14 |  | Müşteriyle görüşme notu | yeni | S |
| 15 |  | Yıllık aşı-bakım paketi | TIER-005 / EXAM-007 | M |
| 16 |  | Videolu eğitim | — |  |
| 17 |  | Hekim mobil uygulaması | TIER-011 | L |
| 18 |  | Marka yönetimi, çoklu depo | — |  |
| 19 |  | Doğum günü / özel gün mesajı | — | İYS gerekir |
| 20 |  | Personel / İK | — |  |
| 21 |  | Görev yönetimi | MSG-004 |  |
| 22 |  | Pet otel / konaklama | — |  |
| 23 |  | IDEXX / cihaz entegrasyonu; PACS/DICOM | INT-001; IMG-005/006 | Cihaz köprüsü canlıda 2026-12-04 (ADR-059); gerçek cihaz bağlantısı klinik bilgisi bekliyor. PACS/DICOM yok |
| 24 |  | AI ile alış faturası okuma, teşhis yardımı | AI-105 |  |
| 25 |  | Kliniğin kendi alan adı | ADR-045 |  |
| 26 |  | ~~Kiracı kapatma ve veri imha akışı~~ | TRIAL-010 | Canlıda 2026-12-01 (ADR-058) |
| 27 |  | Hastane paketi | ADR-034 |  |
| 28 |  | Büyükbaş tohumlama | — | Hedef dışı |

Koordinatörün P4 sıralama önerisi: `C:\Vetinity\koordinator-notlari\p4-siralama-onerisi.md` (depo dışında; kullanıcı onayı bekliyor).

**Kullanıcı kararı bekleyen ticari konular**
1. Telefonla destek ve destek saatleri.
2. ~~Ücretsiz veri taşıma hangi paketlerde~~ Karar 2026-11-25: tüm paketlerde (ADR-035 eki, canlıda 11-29).
3. ~~Yıllık indirim~~ Karar 2026-11-29: yıllıkta 2 ay hediye kalır (ADR-035 eki).
4. ~~Aşı sihirbazı ve hatırlatıcıların tüm paketlere inmesi~~ Karar: iner; uzun süredir gelmeyen hatırlatması Pro ve üstünde kalır (ADR-035 eki, canlıda 2026-12-08).
5. Kurumsal kullanıcı sınırı.
