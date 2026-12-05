# 2026-11-30 — Süreç denetimi kararları, Kolayvet denetimi ve kurucu klinik (yayın adayı)

**Durum:** Yayın adayı; canlıda değil. Dal `release/denetim-2026-11-30` (API, panel ve portal, ürün deposu). Taban: API `d326ecdc`, panel `83f4ac79` (canlıdakiyle aynı).
Birleşme sırası: `feature/denetim-a` → `feature/denetim-b` → `fix/kolayvet-denetim` → `feature/kurucu-klinik`.

## Ne değişti

### Para, lab ve stok (süreç denetimi A grubu, ADR-056)

- **Ücret bekleyenler:** "Seçilenleri / Tümünü ücrete çevir" tek onay, tek işlem; fiyatsız kalem varsa hiçbiri çevrilmez.
- **Çok kalemli ücret:** yeni ücret formu birden çok satırı tek işlemde yazar, satır satır fiyat listesinden önerir.
- **Tedavi hizmeti:** tedavide hizmet kataloğundan seçim; fiyatlı hizmet "ücret bekliyor" kalemi doğurur, tedavi iptali kalemi düşürür.
- **Muayene ücreti:** Ayarlar > Tanımlar > Muayene ücretleri (randevu nedenine göre ya da varsayılan); bugünkü muayeneye kendiliğinden ücret bekleyen kalem; kesinleştirmede "Muayeneye ücret yazılmadı" maddesi.
- **Lab test kataloğu:** Hemogram ve Biyokimya kedi ve köpek aralıklarıyla hazır; kopyala ve düzenle, türe özel aralık, ücret hizmeti; istemde katalogdan test, şablondan sonuç satırları.
- **Eksik stokla uygulama:** stoktan fazla uygulama onayla kaydedilir, stok eksiye iner, ürün "Sayım gerekli" olur. Lot takipli üründe engel sürer. Aşı kaydı, şablon uygulaması ve yatış çizelgesi onay sormaz (yetersiz stokta eski engel).
- **Stok sayımı:** Stok > Stok sayımı; fark tek işlemde düzeltme hareketi olur, "Sayım gerekli" işaretleri kalkar.

### Kayıt, randevu, yatış, KVKK, roller (süreç denetimi B grubu, ADR-055)

- **Hızlı kayıt:** isteğe bağlı e-posta (yoksa hatırlatma ve portal daveti gitmeyeceği yazar); katlanır "Daha fazla bilgi": cinsiyet, doğum tarihi ya da yaklaşık yaş, ırk.
- **Kısırlaştırma üç durumlu:** Evet / Hayır / Bilinmiyor; kayıt defteri ve veri kopyası da üç durumu gösterir. **Veri dönüşümü:** mevcut "Hayır" kayıtları "Bilinmiyor" olur (eski form "Hayır" ile "işaretlenmedi"yi ayırmıyordu; içe aktarma boş hücreyi "Hayır" yazıyordu). "Evet" kayıtları değişmez.
- **Müşteri silme:** açık borç ya da ileri tarihli randevu varsa uyarır; KVKK silme talebi için anonimleştirme aracına yönlendirir.
- **KVKK anonimleştirme:** portal talebinden müşteri kartına bağlantı; iki adımlı onayla müşteri ve hayvanlarının kişisel verisi anonimleştirilir, klinik ve mali kayıtlar korunur, denetim izi yazılır, talep tamamlanınca portal yanıtı gider. Yeni izin `Clients.Anonymize` (Admin, ClinicAdmin).
- **Gerekçeli "Yine de kaydet":** çakışan ya da çift randevu, mesai dışı ve kapalı gün; gerekçe zorunlu, takvimde işaretli, denetime yazılır. Yeni izin `Appointments.Override` (Admin, ClinicAdmin, Veteriner).
- **Yatış günlük uygulama çizelgesi:** talimat (planlı doz) → Uygulandı ya da Atlandı (gerekçeyle), saat ve uygulayan; stoklu üründe uygulama kaydı ve stok düşümü aynı kuralla.
- **Bakım ve taburcu talimatı:** yazdır ve hasta sahibine e-posta; portalda hayvanın sayfasında görünür.
- **Para raporları:** Gün sonu, ödeme hareketleri, borç raporu ve kasa yalnız ödeme alma ya da kasa yetkisi olana; hekim görmez.
- **Yapay zekâ kapalıyken:** "Ayarlar > Yapay zekâ'dan açabilirsiniz" bağlantısı yalnız ayar yetkilisine; tüm yapay zekâ girişleri ortak bileşenden.

### Kolayvet denetimi ve içe aktarma

- Kolayvet aşı kayıpları giderildi (aynı gün iki doz, hiç yapılmamış ilk plan gecikmiş planlı aşı olur; hiçbir satır sessizce düşmez, atlananlar nedeniyle listelenir).
- Gecikmiş aşıların "son 1 ay" sınırı yalnız uyarılarda; hasta kartı, takvim, portal ve yapay zekâ aramasında tüm gecikmişler görünür; gecikmiş aşı listesinde "1 aydan eskileri de göster" (ADR-028 eki).
- Aktarma sonunda "Eski programdan gelen gecikmiş aşılar" listesi indirilebilir; onay adımında devir toplamı.
- Sabit hat, mükerrer kart bakiyesi, "Diğer" tür, il - ilçe, özgün ad ve ırk notları; Kemirgen, adında "/" olan hasta.
- **Deneme sürümünde içe aktarma sınırı kalktı;** içe aktarmanın açtığı müşteri ve hasta deneme kotasına sayılmaz (ADR-001 eki, TRIAL-004/006).
- Tanıtımda geçiş sayfası: yalnız liste dışa aktaran programdan gelenler için ne aktarıldığı ayrı yazılır (program adı yazılmadan).

### Kurucu klinik (ADR-035 ve ADR-037 2026-11-30 ekleri)

- İndirim koduna "ücretsiz ay" ve "fiyat kilidi" koşulları; örnek kod KURUCU10 (ilk 10 klinik, 3 ay ücretsiz, 2 yıl fiyat kilidi).
- Ayarlar > Abonelik: kurucu klinik notu, ücretsiz dönemin bitişi; ücretsiz dönemde "Şimdi öde", ödenen dönem ücretsiz süre bitince başlar.
- KURUCU10 kodu seed ile gelmez; yayından sonra platform yönetiminden açılır.

## Migration'lar (sırayla, hepsi `AppDbContext`)

| Migration | Ne yapar | Kaynak |
|---|---|---|
| `20261129195719_PetNeuteredUnknownAndApproximateBirthDate` | `Pets.IsNeutered` boş geçilebilir; **mevcut `0` değerleri `NULL` (Bilinmiyor)**; `BirthDateIsApproximate` | B |
| `20261129200241_AddServiceChargeSources` | Tedaviye hizmet ve miktar; klinik ücret ayarları, nedene göre muayene ücreti | A |
| `20261129201119_AddClientPetAnonymization` | Müşteri ve hayvanda anonimleştirme zamanı ve kişi | B |
| `20261129201540_AddLabTestCatalog` | Lab test tanımı, parametre ve referans aralığı tabloları; lab sonucunda tanım bağlantısı | A |
| `20261129222904_AddAppointmentScheduleOverride` | Randevuda istisna kuralları, gerekçe, kişi ve zaman | B |
| `20261129223304_AddStockShortageAndCount` | Stok hareketinde eksik miktar, "sayım gerekli" tarihi; sayım ve sayım satırı tabloları | A |
| `20261129224802_AddHospitalizationMedicationChart` | Yatış ilaç talimatı ve doz tabloları | B |
| `20261129225539_AddCareInstructionEmailTrace` | Bakım talimatında son e-posta zamanı ve kişi | B |
| `20261130034414_AddFounderClinicOffer` | İndirim kodu ve kullanımında ücretsiz ay ve fiyat kilidi; abonelikte ücretsiz dönem bitişi, kilitli fiyatlar | Kurucu |

İlk migration dışındakiler yalnız ekleme yapar. Seed iki yeni izni sistem rollerine bağlar (`Appointments.Override`, `Clients.Anonymize`; özel roller elle almalıdır) ve hazır lab şablonlarını (Hemogram, Biyokimya) ekler; bu yüzden yayında DbMigrator `all` (ya da `migrate` + `seed`) çalışmalıdır.

**Önemli:** Kısırlaştırma dönüşümü eski kodu kırar (eski API `IsNeutered` için `NULL` okuyamaz). Migration ve API birlikte çıkmalı; API geri alınırsa veritabanı da geri alınmalıdır.

## Doğrulama (yerel)

- Snapshot birleşik modelle aynı: deneme migration'ı boş çıktı.
- Boş veritabanına 164 migration ve seed baştan uygulandı, hata yok.
- Yerel veritabanı kopyası önce canlı şemaya (`AddClinicAiAcknowledgement`) indirildi (A ve kurucu migration'larının `Down`'ı denendi), sonra DbMigrator `all` ile 9 yeni migration uygulandı: kısırlaştırma 5.405 "Hayır" → Bilinmiyor, 1.328 "Evet" aynı.
- Backend: Domain 1482/1482, Application 4857/4857, Integration 2313 geçti / 4 atlandı / 0 başarısız (21 dk 45 sn). Birleşim sonrası yatış düzeltmesiyle Hospitalization ve Administrations entegrasyon sınıfları yeniden: 77/77, yeni test dahil 3/3.
- Panel: `ng test` 4131/4131, portal 280/280, site 43/43; `ng build vetinity-web` hatasız ve uyarısız. ESLint: main'deki 1 hata aynen (`panel-redirects.spec.ts`), uyarı 18 (main 17; fazlası `switch` içinde boş satır kuralıyla `no-fallthrough` çakışması).
- Ekran görüntüleri: not klasörü `yayin-adayi-ekranlar\` (A: ücret, lab, stok; B: hızlı kayıt, silme ön kontrolü, KVKK anonimleştirme, gerekçeli randevu, bakım talimatı, hekim raporları, ilaç çizelgesi; Kolayvet: gecikmiş aşılar, geçiş sayfası masaüstü ve 375 px; kurucu: abonelik).

## Geri alma

1. Yayın öncesi veritabanı yedeği alınır (kısırlaştırma dönüşümü ve anonimleştirme veri değiştirir).
2. API ve panel önceki derlemeye döner (`api-eski`, `web-eski`).
3. Veritabanı şemaya geri: DbMigrator ile aynı derlemeden `dotnet ef database update 20261128104803_AddClinicAiAcknowledgement` (kopyada denendi) ya da yayın öncesi yedekten dönüş.
   - Kısırlaştırma `Down`'ı `NULL`'ları "Hayır" yapar: yayından sonra girilen "Bilinmiyor" ve "Hayır" ayrımı kaybolur, eski durumla aynıdır.
   - `Down` yeni tabloları siler: yayından sonra girilen lab kataloğu, stok sayımı, ilaç çizelgesi, muayene ücreti kuralları ve kurucu klinik koşulları kaybolur. Bu kayıtlar girildiyse yedekten dönüş tercih edilir.
   - Anonimleştirme geri alınamaz (tasarım gereği); `Down` yalnız işaret sütunlarını siler.

## Açık konular

- Yatış çizelgesinde stoklu dozda eksik stok onayı yok (aşı kaydı ve şablon uygulamasıyla aynı: yetersiz stokta engel). Çizelgede de onay istenirse ayrı küçük iş.
- Geçiş sayfasındaki K-12 notu, "tanıtımda program adı yazılmaz" kararı nedeniyle program adı vermeden yeniden yazıldı; metin onayı bekler.
- Randevu formunda "Yine de kaydet" kutusu Kaydet'e basınca ekranın altında açılıyor, kendiliğinden görünür alana kaydırılmıyor (sunucu hatası kaydırılıyor); kullanıcı Kaydet'in tepkisiz olduğunu sanabilir. Küçük düzeltme önerilir.
- Ekranda denenemeyenler: portalda hayvan sayfasındaki bakım talimatı (yerel e-posta alıcısı kapalı, portal kodla girilemedi), yapay zekâ kapalıyken Ayarlar bağlantısı (yerelde yapay zekâ yapılandırılmamış), içe aktarma ekranları (kurgusal Kolayvet dosyası yok). Bunlar birim testleriyle kapsanıyor.
- `fix/denetim-p3` dalı bu adaya alınmadı.
