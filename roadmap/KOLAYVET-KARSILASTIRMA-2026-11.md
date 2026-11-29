# Kolayvet karşılaştırması: eksiklerimiz ve satış üstünlüklerimiz (taslak)

Tarih: 2026-11-28. Durum: taslak, kullanıcı görmedi.

**Kaynaklar:**
- Kolayvet uygulaması (v4, Standart paket hesabı, salt okunur inceleme) ve `kolayvet.com/fiyatlar` (erişim 2026-11-28). Ayrıntı: [competitors/kolayvet.md](../competitors/kolayvet.md).
- Vetinity: ana dal kodu, backend `6d6542ec`, frontend `b071ce53`. Her madde kodda doğrulandı; kanıt dosyası sütunda.
- Paket kısıtları kodda `SubscriptionPlanCatalog`'dan (Temel = Basic).

**Okuma kuralları:**
- "Kolayvet'te görülmedi" yalnız Standart paket hesabında görülmediğini söyler. Üst paketlerde olabilir; satışta "Kolayvet'te yok" denmez, "Kolayvet'te şu pakette" denir.
- Kişisel veri yok.

---

## 1. Eksiklerimiz

Kolayvet'te olup bizde olmayan ya da onların daha iyi yaptığı işler. Öncelikler öneridir; ücretli hesap ve dış bağımlılık kararları kullanıcıdadır.

| # | Kolayvet'te | Bizde (kodda) | Öneri | Öncelik |
|---|---|---|---|---|
| E1 | SMS gönderimi: hatırlatma, toplu SMS, özel SMS başlığı. Her pakette SMS kredisi var | SMS sağlayıcısı yok. Hatırlatma yalnız e-posta, push yalnız portal kullanıcısına (`OwnerNotificationChannelPolicy`) | Hatırlatmalara SMS kanalı. Önce tek sağlayıcı ve kullandıkça kredi. Toplu gönderim İYS'den sonra | P1 (ücretli hesap kararı bekler, 2026-11-15 ertelendi) |
| E2 | Hastaya ve müşteriye belge ekleme ("Dökümanlar ve belgeler" sekmesi) | Dosya yalnız lab ve görüntüleme kaydına eklenir (`StoredFileOwnerType`) | Hasta kartına genel belge sekmesi (onam formu, eski rapor, fotoğraf). Mevcut dosya altyapısı kullanılır | P1 |
| E3 | Otomatik WhatsApp gönderimi (kredili) | Yalnız personelin açtığı hazır metinli wa.me bağlantısı (`GetClientWhatsAppLink`) | Önce mevcut bağlantıyı hatırlatma listesinden tek tıkla açılır yapmak; resmî WhatsApp API'si SMS'ten sonra | P2 |
| E4 | Tarbil, Petvet/Türkvet hasta eşitleme, ATS/ITS takibi | Yalnız elle HBS takibi: e-Reçete no ve ATS seri no girilir, "girildi" işaretlenir (`HbsTracking`) | TIER-012 araştırmasını sonuçlandırmak; kamu sistemine erişim şartı netleşmeden kod yok | P2 |
| E5 | İYS entegrasyonu | Yalnız kliniğin "İYS'ye kayıtlıyız" beyanı (`ClinicMarketingSettings`) | Toplu SMS/WhatsApp ile birlikte; tek başına değeri düşük | P2 |
| E6 | Müşteri bazında kanal kanal iletişim izni (SMS, bildirim, WhatsApp, e-posta) | Tek "hatırlatma istemiyor" ve tek ticari ileti tercihi (`Client.RemindersOptedOut`) | SMS gelince kanal bazlı izin; İYS için de şart | P2 (E1 ile) |
| E7 | Hasta eklenince aşı listesinden otomatik takvim | Türe göre öneri çıkar, hekim onaylayınca plan oluşur; Pro ve üstünde (`VaccinationScheduleController`) | Bilinçli fark: hekim onayı korunur. Hasta kaydında "önerilen takvimi uygula" kutusu, varsayılanı klinik seçer | P2 |
| E8 | Tedarikçi kaydı ve tedarikçiye ödeme (Profesyonel) | Mal kabulde tedarikçi serbest metin; gider yalnız kasa çıkışı (`StockBatchDetails.SupplierName`) | Tedarikçi kartı ve borcu. Stok ve kasa kullanan klinik için | P2 |
| E9 | Özelleştirilebilir çıktı şablonları | Şablon düzenleyici yok; "Size özel geliştirmeler" talebiyle | Önce reçete ve aşı karnesi çıktısında logo, başlık ve alt bilgi ayarı | P2 |
| E10 | Merkezi işlem kaydı (log) ekranı | Audit yazılıyor ama yalnız kayıt bazında "Kayıt geçmişi" görünüyor (`AuditLogWriter`) | Yöneticiye filtreli işlem kaydı ekranı. KVKK denetiminde de işe yarar | P2 |
| E11 | Hekim mobil uygulaması ("Yalnızca Bizde"); sahip uygulaması mağazada | Panel PWA; Capacitor paketi yalnız sahip portalı için, mağaza yayını ertelendi | TIER-011 sırasında; mağaza hesapları kararına bağlı | P2 |
| E12 | Yazarkasa POS entegrasyonu | Yok (`PaymentMethod`: nakit, kart, havale) | INT-006. Cihaz ortağı seçimi gerekir | P3 |
| E13 | Pansiyon / pet otel konaklaması | Yalnız yatış; bölüm ve oda/kafes konumu var | Yatışa "pansiyon" türü eklemek ucuz olabilir; önce talep görmek | P3 |
| E14 | Tohumlama ve büyükbaş işleri | Yok | Hedef kitle kararı gerektirir (ADR-034 pet kliniği odaklı) | P3 |
| E15 | Müşteri grubu, edinme kanalı, meslek | Yok (`Client.cs`) | Edinme kanalı pazarlama raporu için değerli; tek alan olarak | P3 |
| E16 | Hasta kan grubu ve mama alanı | Yok; saldırganlık uyarı bayrağı olarak var (`PetAlertFlags.Aggressive`) | Kan grubu alanı (transfüzyon). Mama not olarak kalabilir | P3 |
| E17 | Çoklu depo | Stok klinik başına tek (`ProductStock`) | Şube içi depo ihtiyacı görülürse | P3 |
| E18 | Kullanıcı olmayan personel kaydı | Personel yalnız kullanıcı olarak | Prim/İK ihtiyacı gelirse | P3 |
| E19 | Sahip uygulamasında kampanya, banner, duyuru | Yalnız ticari ileti onayı; gönderim kapalı | İYS ve mağaza uygulamasından sonra | P3 |
| E20 | Tanıtım sitesinde ücretsiz araçlar (doz, CRI hesaplayıcı, yaş hesaplama, QR pati kimliği) | Doz hesaplayıcı yalnız panelde | SEO için 2–3 herkese açık araç | P3 |

Bilerek eklenmeyen: "Verileri sıfırla" (tüm kiracı verisini silme). Bizde örnek klinik temizliği ve içe aktarma geri alma var; tüm veriyi tek tuşla silmek risklidir, önermiyorum.

---

## 2. Satış üstünlüklerimiz

Satışta ve sunumda kullanılabilecek, doğrulanmış maddeler. Her maddenin kanıtı altında.

**Temel pakette gelenler (Kolayvet'te üst pakette olanlar)**

1. **Stok, parti ve son kullanma tarihi her pakette.** Mal kabul, partiye göre stok, son kullanma uyarısı. Kolayvet'te stok ve SKT takibi Profesyonel pakette.
   Kanıt: `StockBatch` (lot, SKT), `GoodsReceiptsController`; `PlanFeature`'da stok kısıtı yok. Kolayvet: fiyat sayfası.
2. **e-Fatura, e-Arşiv ve e-SMM her pakette.** Kolayvet'te e-Dönüşüm Profesyonel pakette.
   Kanıt: `EDocuments/Nilvera`, `FE features/e-documents`; paket kısıtı yok. Canlı uçtan uca çalışma bu belgede doğrulanmadı; sunumdan önce bir kez denenmeli.
3. **Laboratuvar sonuçları her pakette.** Sonuç, parametre geçmişi, dosya eki. Kolayvet Standart'ta laboratuvar kilitli.
   Kanıt: `LabResultsController`, `FE features/lab-results`. Kolayvet: Standart hesapta "Laboratuvar" yükseltme sayfasına gidiyor.
4. **Yasal kayıt defterleri her pakette, kilitsiz.** Muayene, reçete, aşı, ilaç, narkotik ve psikotrop defteri, HBS takip listeleri. Kolayvet Standart'ta "Muayene Kayıt Defteri" raporu kilitli.
   Kanıt: `ReportsController registers/*`. Kolayvet: Raporlar sayfasında kilitli.

**Klinik iş akışı**

5. **Bugün ekranı.** Klinikte bekleyen, sıradaki, tamamlanan ve gelmeyen hastalar tek listede. Acil işareti var, hekim varsayılan olarak kendi hastalarını görür. Kolayvet'te sıramatik yalnız teklifli Premium pakette.
   Kanıt: `VisitsController visits/today`, `FE features/visits/today-page`.
6. **Muayene kesinleştirme ve ek not.** Muayene kontrol listesiyle kesinleşir; sonrası değiştirilemez, yalnız ek not düşülür. Yasal kayıt güvenilir kalır. Kolayvet Standart'ta muayene yalnız durumla izleniyor (devam ediyor, tamamlandı).
   Kanıt: `ExaminationsController finalize, addenda`.
7. **Hasta zaman çizelgesi.** Muayene, uygulama, görüntüleme ve eski program kayıtları tek akışta.
   Kanıt: `GET pets/{id}/timeline`, `pet-timeline-page`.
8. **Muayene ekranının içinde doz hesaplayıcı, muayene şablonları ve ilaç rehberi.** Kolayvet'te doz hesaplayıcı tanıtım sitesinde ayrı bir araç.
   Kanıt: `dose-calculator.component.ts`, `ExaminationTemplatesController`, `DrugGuideController`.
9. **Hasta uyarı rozetleri.** Alerji, saldırganlık, kronik hastalık ve anestezi riski hasta başlığında, muayene, yatış, lab ve görüntüleme ekranlarında görünür. Bilgi not alanında kaybolmaz.
   Kanıt: `PetAlertFlags`, `pet-alert-badges.component.ts`.

**Para**

10. **Tahsilat ücrete bağlanır, fazla ödeme krediye döner.** Kredi sonraki ücretlere mahsup edilir ya da iade edilir; müşteri bakiyesi her an doğru.
    Kanıt: `PaymentAllocation`, `ClientCredit*`, `ClientCreditsController`.
11. **Kolayvet'in "Yalnızca Bizde" dediği beş özellik bizde de var:** çoklu kasa, mobil barkod, otomatik hatırlatıcılar, gelişmiş raporlar, aşı sihirbazı. Mobil barkod Temel'de, diğerleri Profesyonel ve üstünde.
    Kanıt: `SubscriptionPlanCatalog` (`CashManagement`, `MobileBarcode`, `AutomatedReminders`, `AdvancedReports`, `VaccinationWizard`), `CashRegister`, `SalesController walk-in-client`.

**Geçiş ve veri sahipliği**

12. **Verinizin tamamını istediğiniz an dışarı alırsınız.** Ayarlar > Verimi dışa aktar tüm kiracı verisini ZIP/CSV olarak verir. Kolayvet'te tam yedek yok; liste ekranları sayfa sayfa ve dar dışa aktarılıyor (hasta listesinde doğum tarihi bile yok).
    Kanıt: `DataExportsController`, FE Ayarlar. Kolayvet: liste dışa aktarma sütunları, [competitors/kolayvet.md](../competitors/kolayvet.md).
13. **Güvenli geçiş sihirbazı.** Yüklemeden önce kontrol raporu ve hata dosyası; değer eşleme; tek tuşla geri alma; eski programda birkaç gün daha çalışırsanız ikinci dosyayla yalnız yeniler gelir. E-vet yedeği doğrudan okunur. Kolayvet'te ekran başına basit Excel yükleme var.
    Kanıt: `ImportsController` (validate, preview, mapping, rollback), `ImportUpdateSpecs`, `EVetBackupConverter`.
14. **KVKK araçları hazır.** Müşteriye veri kopyası, sahip portalından KVKK talebi ve hesap silme, hatalı girişte hesap kilidi.
    Kanıt: `ClientsController data-export`, portal `data-requests`, `SignInLockout`.

**Raporlar**

15. **Her raporda Excel, CSV ve PDF.** Gün sonu, kasa, ödeme, borç, muayene, aşı, randevu, işletme performansı ve kayıt defterleri. Kolayvet Standart'ta raporların çoğu kilitli.
    Kanıt: `ReportsController`, `EndOfDayReportsController`, `PerformanceReportsController`; `export-xlsx`, `export-pdf`.

### Satışta kullanılmayacaklar (henüz doğrulanmadı ya da açık değil)

- **AI:** Kodda ve ekranda var (muayene notunu alanlara ayırma, geçmiş özeti, doğal dille arama, sahibe açıklama, taburcu talimatı). Ama klinik bazında varsayılan kapalı, platform yöneticisi açıyor ve Temel'de kredi 0. Satışta "var" denmeden önce açılış kararı gerekir.
- **e-Belge canlı çalışması:** Madde 2'deki çekince.
- **Online randevu, sahip portalı, klinik web sitesi, yatış, global arama:** Bizde var ama Kolayvet'te de karşılığı var; üstünlük değil, eşitlik.

---

## 3. Sonraki adım önerisi

- E1 (SMS) ve E2 (hasta belgeleri) backlog'a P1 olarak alınabilir; E1 ücretli hesap kararını bekler.
- Satış maddeleri tanıtım sitesine taşınacaksa ADR-034 karar 6 geçerli: çalışmayan özellik yazılmaz.
