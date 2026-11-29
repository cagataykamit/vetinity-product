# ADR-056 — Ücret, lab ve stok süreci: toplu çevirme, hizmet kataloğu, muayene ücreti, lab kataloğu, eksi stok ve sayım

## Durum

**Kabul edildi (2026-11-29).** Kullanıcı kararı (koordinatör aracılığıyla, süreç denetimi A grubu): "Eksik kalmasın hepsini yap. Geçici
çözüm yapma. En doğru çözümü yap." Ayrıntılar rakip pratiğinden ve mevcut koddan türetildi. Uygulama `feature/denetim-a` dallarında
(backend ve panel); birleştirilmedi, yayında değil. Migration'lar (`AddServiceChargeSources`, `AddLabTestCatalog`,
`AddStockShortageAndCount`) yalnız yerel geliştirme veritabanında. Sözleşmeler backend `docs/`: `CHARGE_SUGGESTION_API_CONTRACT.md`,
`CHARGES_API_CONTRACT.md`, `TREATMENTS_API_CONTRACT.md`, `LAB_TEST_CATALOG_API_CONTRACT.md`, `ADMINISTRATIONS_API_CONTRACT.md` §14,
`BATCH_STOCK_API_CONTRACT.md` §11, `STOCK_COUNT_API_CONTRACT.md`.

İlgili: [ADR-018](ADR-018-charge-suggestion-and-service-catalog.md) ("ücret bekliyor" kalemi ve hizmet ürünü),
[ADR-015](ADR-015-batch-based-stock-and-registers.md) (parti ve SKT), [ADR-020](ADR-020-clinic-staff-centered-patient-card.md)
(kesinleştirme kontrolü). Numara: ADR-055 B grubunun KVKK kararına ayrıldığı için bu karar 056'dır.

## Bağlam

Süreç denetiminde (29.11.2026) para, lab ve stok tarafında şu bulgular çıktı:

- **28:** Ücret bekleyenler tek tek çevriliyor; toplu çevirme yok.
- **16, 30:** Tedavi ve işlemde hizmet listesi yok. Ücret formu tek kalemli ve fiyat listesinden öneri vermiyor.
- **29:** Yalnız stoktan düşen ürünler "ücret bekliyor" oluyor. Muayene, tedavi ve lab hizmeti ücret üretmiyor, muayene ücreti elle yazılıyor.
  Kesinleştirme kontrolü "ücret bekleyen yok" diyerek unutulan ücreti gizliyor.
- **22:** Lab istemi serbest metin. Parametre, birim ve referans aralığı her seferinde elle yazılıyor; türe özgü aralık yok.
- **26:** Stoktan fazla uygulama engelleniyor; stok sayısı yanlışsa hekim uyguladığını kaydedemiyor. Partisiz üründe mesaj yanıltıcı.
- **45:** Sayım ekranı yok; fark elle giriş ya da çıkışla düzeltiliyor.

Rakip pratiği: Kolayvet ve E-Vet'te muayene ücreti işlem türüne göre otomatik yazılıyor. Hizmet ve tedavi fiyat listesinden seçiliyor. Lab
panelleri hazır geliyor, aralıklar cihaza göre düzenleniyor. Uygulama eksi stoğa izin veriyor, düzeltme sayımla yapılıyor.

## Kararlar

### K1 — Toplu ücrete çevirme tek işlemdir

`POST /charge-suggestions/convert-batch { ids, requestId }` en çok 200 kalemi tek işlemde çevirir. Fiyatsız kalem varsa hiçbiri çevrilmez
(`ChargeSuggestions.PriceRequired`). Her kalemin istek kimliği ana `requestId`'den türetilir (`DerivedRequestId`), böylece yineleme güvenlidir.
Panelde "Seçilenleri ücrete çevir" ve "Tümünü ücrete çevir" tek onay ister.

### K2 — Çok kalemli ücret tek işlemdir

`POST /charges/batch` 1–50 satırı tek işlemde yazar. Hata satır numarasıyla söylenir. Panel ücret formu çok satırlıdır, her satır fiyat
listesinden öneri alır.

### K3 — Tedavi hizmet kataloğundan seçilir

Tedavi oluştururken `serviceProductId` ve `serviceQuantity` verilebilir. Hizmet yalnız oluşturmada bağlanır. Fiyatlı hizmet tedaviyle aynı
işlemde `Treatment` kaynaklı "ücret bekliyor" kalemi doğurur. Tedavi iptali bekleyen kalemi düşürür; çevrilmiş kalem değişmez. Başlık boşsa
hizmetin adı yazılır; açıklama artık zorunlu değil. Hizmet seçicileri ürün listesinin `kind=Service` süzgecini kullanır.

### K4 — Muayene ücreti kliniğin kuralından gelir

- Kural tek yerde, `ClinicChargeSettings`'tedir: önce randevu nedeninin ücret hizmeti, yoksa kliniğin varsayılanı, o da yoksa ücret yok.
- Kural yalnız **bugünkü** muayeneye kendiliğinden uygulanır; geçmiş tarihli muayene arşiv kaydıdır.
- Açık seçim (`examinationFee`) kuralı ezer; `{ productId: null }` ücret yok demektir.
- Ücret `ExaminationFee` kaynaklı "ücret bekliyor" kalemidir. Ücrete çevrilene ya da ücretsiz sayılana kadar `PUT /examinations/{id}/fee` ile
  değişir; sonra değişmez (`409 Examinations.FeeAlreadyDecided`).
- Ayarlar → Tanımlar → Muayene ücretleri kuralı `Clinics.Update` ile yazar.
- Kesinleştirme kontrolüne "Muayeneye ücret yazılmadı" maddesi eklendi. Yazılmış ücret sayısı ile bekleyen kalem sayısı birlikte sıfırsa
  uyarı verir; kesinleştirmeyi engellemez.

### K5 — Lab test kataloğu

- Sistem şablonları kiracısızdır: Hemogram (13 parametre) ve Biyokimya (14 parametre), kedi ve köpek aralıklarıyla. Seed koda göre eksik
  olanı ekler. Şablonlar değişmez (`409 LabTestDefinitions.SystemLocked`); klinik kopyalayıp düzenler.
- Kliniğin tanımı: ad, kategori, 1–60 parametre (kod, ad, birim, genel aralık, türe özel aralıklar) ve isteğe bağlı ücret hizmeti.
- Şablon kuralı tek yerde, `LabTestDefinition.TemplateFor`'dadır: türe özel aralık varsa o, yoksa genel aralık.
- Lab istemi katalogdan seçilir (`labTestDefinitionId`); test adı boşsa tanımın adı yazılır. Fiyatlı tanım istemle aynı işlemde `LabResult`
  kaynaklı kalem doğurur; istem iptali bekleyen kalemi düşürür.
- Panel sonuç satırlarını şablondan, hastanın türüne göre doldurur ("Sonuç satırlarını şablondan doldur"); değerleri kullanıcı girer.

### K6 — Stoktan fazla uygulama onayla kaydedilir; eksi stok "sayım gerekli" demektir

- Koşul: parti seçilmemiş ve ürün seri/lot ile SKT istemiyor. Bu durumda kullanılabilir bakiye yetmezse onaysız istek
  `409 Administrations.StockShortageConfirmationRequired` döner ve hiçbir şey yazılmaz.
- Onaylı istekte (`acceptStockShortage: true`) miktarın tamamı partisiz bakiyeden düşer ve ürün toplamı eksiye inebilir.
- Eldeki miktarı aşan kısım `StockMovement.ShortageQuantity`'de tutulur. Ürün `ProductStock.CountRequiredSinceUtc` ile "sayım gerekli" olur.
- Aşı ve kontrollü üründe engel sürer; lot izlenebilirliği uydurulmaz ve mesaj mal kabulü söyler.
- Elle stok çıkışı ve satış bu yolu kullanmaz.
- Toplam yeterli ama tek parti yetmiyorsa bu eksik stok değildir. Bu durum ayrı kodla (`StockBatches.SplitRequired`) bölme ister.
- Toplam eksiyken bir partide bakiye varsa partiden düşüm yapılabilir; karar parti kalanına göre verilir.
- "Sayım gerekli" stok durumunda kırmızı etiket ve filtreyle görünür. Stok hareketlerinde eksik miktar nedende yazar.

### K7 — Stok sayım oturumu

- `StockCount` taslak, tamamlandı ya da iptal durumundadır. Klinikte tek taslak olur (filtreli benzersiz indeks).
- Başlarken her parti ve partisiz bakiye beklenen miktar olarak saklanır. Sayılan miktar kısmi kaydedilir. Bulunan, sistemde olmayan lot
  ayrı satır olarak eklenir.
- **Tamamlama kuralı:** fark (sayılan − beklenen) **o anki** bakiyeye eklenir; sayım sırasında yapılan uygulama ve girişler kaybolmaz.
  - Uygulama sırası: önce partiler, sonra bulunan partiler, en son partisiz bakiye.
  - Parti ve partisiz bakiye düzeltmesi `Adjustment` hareketiyle, bulunan parti `In` hareketiyle yazılır.
  - Hareketlerde `referenceType: StockCountLine` kullanılır; tamamlamanın tümü tek işlemdir.
  - Fark uygulanınca bakiye eksiye inecekse işlem reddedilir (`StockCounts.LineStale`, "yeniden sayın").
- Sayılmayan satır değişmez. Tüm satırları sayılan ürünün "sayım gerekli" işareti kalkar.
- Sayım silinmez; kim başlattı, kim saydı, kim tamamladı ya da iptal etti kayıtta kalır.
- Yetki: okuma `StockMovements.Read`, sayma ve tamamlama `StockMovements.Create`. Menüde Stok → Stok sayımı sekmesi, Mal kabul gibi işlem
  iznine bağlıdır.

## Sonuçlar

- Unutulan ücret riski azalır: muayene, tedavi hizmeti ve lab ücreti kendiliğinden "ücret bekliyor" olur, kontrol listesi ücretsiz muayeneyi
  söyler.
- Stok sayısı yanlış olsa da klinik çalışmaya devam eder; fark sayımla, denetim iziyle düzelir.
- Eksi stok artık geçerli bir durumdur. Raporlarda "kullanılabilir" sıfırın altına inmez; eksi toplam yalnız stok durumunda ve sayım
  ekranında görünür.
- Açık konular:
  - Tedavi hizmetinin sonradan değiştirilmesi bilinçli olarak yok (iptal edip yeniden yazılır).
  - Satışta eksi stok yok.
  - Kör sayım (beklenenin gizlenmesi) bu sürümde yok.
