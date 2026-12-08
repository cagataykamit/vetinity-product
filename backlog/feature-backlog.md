# Feature Backlog

> Bu belge tüm ürün fikirlerinin ve özellik maddelerinin detaylı kaynağıdır. Önceliklendirilmiş zaman çizelgesi için [roadmap](../roadmap/roadmap.md) kullanılır.

## Durum değerleri

Planlandı · Araştırılacak · Tasarlanacak · Geliştiriliyor · Kısmen geliştirildi (main'de, kapsamın bir kısmı eksik; eksik parantezde) · Geliştirildi (main'de; doğrulanmayan kısım parantezde) · Tamamlandı · Ertelendi

Kod-belge kuralı (WORKFLOW.md): kod main'e alınınca ilgili maddenin Durum satırı aynı commit dalgasında güncellenir. Son toplu senkron: 2026-11-14 git kontrolü; "origin'e gönderilmedi" yazan maddelerin kodu canlı sürümde (backend `3c50d963`, panel `181b14ed`). Güncel tek bakış: [durum panosu](../roadmap/DURUM-PANOSU.md). Önceki: 2026-10-24 kod incelemesi (bkz. roadmap/KOD-INCELEME-2026-10-24.md).

## Kategori kimlikleri

| Önek | Alan |
|---|---|
| TRIAL- | Trial ve onboarding |
| UX- | Kullanıcı deneyimi ve navigasyon |
| REPORT- | Raporlama |
| EXAM- | Muayene deneyimi |
| HOSP- | Hospitalization (yatış) |
| CHECKIN- | Check-in orkestrasyonu |
| SEARCH- | Günlük hasta/sahip arama (resepsiyon) |
| FIN- | Temel ücret, tahsilat ve bakiye (Aşama 3) |
| CHECKOUT- | Ziyaret kapanışı ve tahsilat |
| RECORD- | Klinik kayıt yaşam döngüsü |
| PORTAL- | Hasta sahibi portalı |
| MSG- | Klinik iletişim / inbox |
| TIMELINE- | Hasta timeline |
| IMG- | Görüntüleme |
| AI- | Yapay zeka |
| APPT- | Online booking ve randevu talepleri |
| INT- | Entegrasyonlar |
| MOBILE- | Mobil |
| ENT- | Enterprise |
| SEC- | Güvenlik ve sertleştirme |
| WEB- | Tanıtım sitesi (www) |
| TIER- | Paket farkları ve üst paket işleri |
| REF- | Klinik başvuru bilgisi (ilaç rehberi, lab değer işareti) |

---

## TRIAL — Trial ve onboarding

### TRIAL-001 — 14 günlük self-service trial

| Alan | Değer |
|---|---|
| **Kimlik** | TRIAL-001 |
| **Başlık** | 14 günlük self-service trial |
| **Kategori** | Trial |
| **Problem** | Klasik satış görüşmesi zorunluluğu ürün keşfini yavaşlatıyor |
| **Önerilen çözüm** | Kullanıcı kendi hesabını oluşturup 14 günlük trial başlatabilir |
| **Kullanıcı değeri** | Anında erişim; satış sürtünmesi olmadan değerlendirme |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi). **Kötüye kullanım önlemleri (2026-11-15; kullanıcı kararı: deneme açık kalır, önce Turnstile ve tek e-posta / tek vergi numarasıyla tek deneme; SMS telefon doğrulaması yapılmadı, INT-003 ertelendi):** kayıt e-postaya gelen 6 haneli kodla doğrulanır (10 dk, 5 deneme, 60 sn yeniden gönderme, adres/IP/genel günlük sınır); kod isteği Cloudflare Turnstile ister; bir e-posta (`+etiket` aynı sayılır) ve bir vergi numarasıyla (VKN/TCKN, sağlama algoritması) tek deneme; vergi numarası şimdilik zorunlu (tek ayar `TrialSignup:RequireTaxIdentityNumber`) ve fatura profiline yazılır; alanın altında "Her işletme bir kez ücretsiz deneyebilir…" notu. Turnstile ayrıca portal giriş kodu, parola sıfırlama ve online randevu kodunda (tek ayar `Turnstile:EnforcePortal`). Cloudflare anahtarları girilene kadar Turnstile atlanır (widget görünmez, hız sınırları ve e-posta kodu/tek deneme kuralları çalışır); anahtar girilince kendiliğinden devreye girer. Dallar `feature/deneme-kotuye-kullanim` (backend + panel/portal), main'e alınmadı, canlıda değil. Sözleşme: backend `docs/TRIAL_SIGNUP_ABUSE_API_CONTRACT.md` |
| **Bağımlılıklar** | TRIAL-004, TRIAL-007 |
| **Notlar** | Canlı demo büyük/kurumsal müşteriler için opsiyonel kalır → [ADR-001](../decisions/ADR-001-self-service-trial-strategy.md). Sürümlü kullanım şartları/hukuki metin kabulü (genel ürün yeteneği) → [IDEA-028](../research/ideas.md#idea-028--versioned-legal-terms-acceptance), [TRIAL-009](#trial-009--sürümlü-kullanım-şartları-ve-hukuki-metin-kabulü)

### TRIAL-002 — Örnek klinik onboarding seçimi

| Alan | Değer |
|---|---|
| **Kimlik** | TRIAL-002 |
| **Başlık** | Örnek klinik onboarding seçimi |
| **Kategori** | Trial |
| **Problem** | Boş klinikle başlayan kullanıcı ürün değerini geç görür |
| **Önerilen çözüm** | Onboarding'de "Boş klinik" veya "Örnek Veteriner Kliniği" seçeneği; örnek klinik önerilen |
| **Kullanıcı değeri** | İlk 5–10 dakikada anlamlı keşif |
| **Öncelik** | P1 (roadmap 2026-10-09, ADR-001/002: P0 → P1; etiket 2026-10-24 düzeltildi) |
| **Tahmini zorluk** | Düşük |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 gece): kayıtta "Nasıl başlayalım?" seçimi (örnek klinik önerilen/varsayılan, boş klinik), başarı ekranında yüklenen içerik kartı, abonelik sayfasında sonradan yükleme kartı; backend owner-signup startWithExampleClinic + POST /tenants/{id}/example-clinic. Tarayıcıda uçtan uca denendi (2026-10-25, kayıt → örnek klinikle panel): ilk denemede Pazar günü Bugün boş ve hastalarda cins/renk eksik çıktı, üretici düzeltildi (backend `6651f1b0`: yükleme günü her zaman randevulu, cins adı + renk) ve yeniden doğrulandı |
| **Bağımlılıklar** | TRIAL-003 |
| **Notlar** | → [ADR-002](../decisions/ADR-002-example-clinic-strategy.md) |

### TRIAL-003 — Örnek klinik sentetik seed verileri

| Alan | Değer |
|---|---|
| **Kimlik** | TRIAL-003 |
| **Başlık** | Örnek klinik sentetik seed verileri |
| **Kategori** | Trial |
| **Problem** | Demo verisi gerçekçi olmadan ürün değeri anlaşılmaz |
| **Önerilen çözüm** | Müşteri, hayvan, randevu, muayene, aşı, tedavi, lab, ödeme, ürün, stok, rapor, takvim içeren sentetik veri seti |
| **Kullanıcı değeri** | Gerçek bir işletme gibi hissettiren deneyim |
| **Öncelik** | P1 (roadmap 2026-10-09, ADR-001/002: P0 → P1; etiket 2026-10-24 düzeltildi) |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 gece): sentetik örnek klinik seti (12 müşteri, 20 hayvan, ~40 randevu, ~25 muayene, aşı/tedavi/lab, ücret-ödeme, 10 ürün + stok), sabit tohum, ÖRNEK işaretli. **Temizleme (2026-10-26, `feature/example-clinic-cleanup`, main'e alınmadı):** kararlar (kullanıcı onayı, rakip pratiği): örnek müşteri/hastalar ve onlara bağlı her şey kalıcı silinir (kullanıcının örnek kayıtlara eklediği muayene/ödeme dahil), kullanılmış örnek ürün pasife alınır, kendi kayıtları etkilenmez; yetki `Subscriptions.Manage`, deneme ve ücretli abonelikte açık; panelde abonelik sayfasındaki örnek klinik kartı (onay diyaloğunda sayılar). Backend `GET`/`DELETE /tenants/{id}/example-clinic` (sözleşme §10), yeni `appointment.deleted.v1` projeksiyonu, migration yok. Doğrulama: backend build 0/0, Domain 708, Application 3625, entegrasyon 1612 (2 atlandı); frontend lint 0 hata, panel 1895 + portal 119 test, iki build temiz (bütçe uyarısı main ile aynı). Tarayıcıda denendi (2026-10-26, dalın API + paneliyle): kayıt → örnek klinik → abonelik kartında sayılar → onay diyaloğu → kalıcı silme; sonrası müşteri/hasta/randevu/ödeme/ürün listeleri (okuma modelleri dahil) boş, kullanıcının eklediği müşteri kaldı; Vazgeç hiçbir şey silmedi. Kullanılmış ürünün pasife alınması yalnız entegrasyon testinde |
| **Bağımlılıklar** | — |
| **Notlar** | Gerçek müşteri verisi kullanılmaz |

### TRIAL-004 — Trial kısıtlama politikası

| Alan | Değer |
|---|---|
| **Kimlik** | TRIAL-004 |
| **Başlık** | Trial kısıtlama politikası |
| **Kategori** | Trial |
| **Problem** | Trial'da gerçek dış sistem işlemleri maliyet ve risk oluşturur |
| **Önerilen çözüm** | SMS, e-Fatura, POS, API anahtarı, toplu dışa aktarma ve yüksek maliyetli entegrasyon çağrılarını sınırla |
| **Kullanıcı değeri** | Günlük kullanımın büyük bölümü deneyimlenir; risk kontrol altında |
| **Öncelik** | P1 (roadmap 2026-10-09, ADR-001/002: P0 → P1; etiket 2026-10-24 düzeltildi) |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 gece, karar: Standart): denemede e-posta hatırlatma günde 20, dışa aktarma 1.000 satır, içe aktarma tablo başına 500 satır (2026-11-30 kaldırıldı, ADR-001 eki); 422 Trial.* kodları + kullanıcı mesajı + "Aboneliğe geç"; ücretli kiracıda kısıt yok |
| **Bağımlılıklar** | TRIAL-001 |
| **Notlar** | Kısıtlamalar kullanıcıya açık şekilde gösterilmeli |

### TRIAL-005 — Opsiyonel canlı demo akışı

| Alan | Değer |
|---|---|
| **Kimlik** | TRIAL-005 |
| **Başlık** | Opsiyonel canlı demo akışı |
| **Kategori** | Trial |
| **Problem** | Büyük klinikler ve kurumsal müşteriler kişiselleştirilmiş demo isteyebilir |
| **Önerilen çözüm** | Self-service trial ana kanal; büyük/kurumsal müşteriler için isteğe bağlı canlı demo |
| **Kullanıcı değeri** | Kurumsal satış sürecinde esneklik |
| **Öncelik** | P1 (roadmap 2026-10-09, ADR-001/002: P0 → P1; etiket 2026-10-24 düzeltildi) |
| **Tahmini zorluk** | Düşük |
| **Durum** | Geliştirildi (main + origin, 2026-10-26; durum 2026-10-29 git ile senkronlandı): İletişim sayfasında herkese açık canlı demo talep formu (20 dk görüntülü görüşme, çok hekimli/şubeli vurgu, ana çağrı deneme) → anonim `POST /public/demo-requests` (doğrulama, tuzak alan, IP başına 10 dakikada 3), `DemoRequests` tablosu, `DemoRequests:NotifyEmail` doluysa outbox e-postası. Bildirim adresi AK-6 ile kullanıcıdan bekleniyor; boşken talepler yalnız DB'de birikir. Panelde liste yok (karar: ilk sürümde yalnız e-posta). Tarayıcıda dev ortamında form → kayıt denendi; e-posta gerçek SMTP ile denenmedi |
| **Bağımlılıklar** | — |
| **Notlar** | Ana edinme kanalı değil. Kararlar (kullanıcı, 2026-10-26): kapsam form + uç + e-posta; 20 dk görüntülü görüşme vaadi; herkese açık, çok şube vurgulu. Sözleşme backend `docs/TRIAL_DEMO_REQUEST_API_CONTRACT.md` (§7 kapsam dışı: panel listesi, takvim entegrasyonu, onay e-postası, saklama süresi) |

### TRIAL-006 — Trial kullanım kotası

| Alan | Değer |
|---|---|
| **Kimlik** | TRIAL-006 |
| **Başlık** | Trial kullanım kotası |
| **Kategori** | Trial |
| **Problem** | Sınırsız trial kötüye kullanıma açık |
| **Önerilen çözüm** | Makul kullanım limitleri (kayıt sayısı, depolama vb.) tanımla |
| **Kullanıcı değeri** | Adil kullanım; platform sürdürülebilirliği |
| **Öncelik** | P1 (roadmap 2026-10-09, ADR-001/002: P0 → P1; etiket 2026-10-24 düzeltildi) |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (P1 Dalga 4a, 2026-11-01; main + origin; main'e 2026-11-02, origin'e 2026-11-04): deneme kiracısında toplam müşteri 1.000, hasta 2.000, dosya depolama 500 MB; aşımda 422 `Trial.ClientQuotaExceeded` / `PetQuotaExceeded` / `StorageQuotaExceeded` + "Aboneliğe geç". Kullanıcı sayısı plan koltuğuyla (Basic 3) zaten sınırlı, şube sınırsız. Değerler ajan önerisi (TRIAL-004 ile tutarlı; rakip belgelerinde kota verisi yok). BE `dc7e3ddd`, FE `e9c80cb4`; sözleşme backend `docs/TRIAL_LIMITS_API_CONTRACT.md` K7 §3.4 |
| **Bağımlılıklar** | TRIAL-001 |
| **Notlar** | Limitler günlük klinik deneyimini engellememeli. 2026-11-30 (kullanıcı kararı, ADR-001 eki): içe aktarmanın açtığı müşteri ve hasta kotaya bakmaz; kota yalnız elle açılan yeni kayıtta uygulanır (backend `TrialQuotaGuard`, `fromImport`). |

### TRIAL-007 — Trial'dan ücretli plana dönüşüm

| Alan | Değer |
|---|---|
| **Kimlik** | TRIAL-007 |
| **Başlık** | Trial'dan ücretli plana dönüşüm |
| **Kategori** | Trial |
| **Problem** | Trial bitiminde kullanıcı kaybedilebilir |
| **Önerilen çözüm** | Sorunsuz plan yükseltme akışı; veri kaybı olmadan geçiş |
| **Kullanıcı değeri** | Kesintisiz devam |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi; gerçek sağlayıcıyla uçtan uca doğrulanmadı) |
| **Bağımlılıklar** | TRIAL-001, abonelik modülü |
| **Notlar** | Dönüşüm metrikleri tanımlanacak |

### TRIAL-008 — Trial aktivasyon ölçümleri

| Alan | Değer |
|---|---|
| **Kimlik** | TRIAL-008 |
| **Başlık** | Trial aktivasyon ölçümleri |
| **Kategori** | Trial |
| **Problem** | Trial başarısı ölçülemeden optimize edilemez |
| **Önerilen çözüm** | Trial başlatma, örnek klinik seçimi, ilk 10 dk aksiyon, aktivasyon, dönüşüm metrikleri |
| **Kullanıcı değeri** | Ürün ekibi veri odaklı karar alır |
| **Öncelik** | P1 (roadmap 2026-10-09, ADR-001/002: P0 → P1; etiket 2026-10-24 düzeltildi) |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-25): `GET /admin/trial-metrics` (platform yöneticisi) kohort özeti — deneme başlatan, örnek klinik seçme oranı, aktivasyon, ilk 10 dk aktivasyon, ilk değer anına medyan süre, ücretli dönüşüm, ilk aksiyon dağılımı, örnek/boş klinik karşılaştırması; 9 komutta `IActivationSignalRequest` + `ActivationSignalBehavior` → `TenantActivations` (ilk aksiyon bir kez), örnek klinik yüklemesi işaretlenir; panelde "Deneme ölçümleri" sayfası (Satış ortaklarının yanında, 7/30/90 gün). Ziyaretçi→deneme oranı ve günlük zaman serisi yok (sözleşme §7). Tarayıcıda denenmedi (platform yöneticisi girişi kullanıcıda); migration yalnız test DB'de |
| **Bağımlılıklar** | TRIAL-001, TRIAL-002 |
| **Notlar** | → [Release plan](../roadmap/release-plan.md) metrikleri |

### TRIAL-009 — Sürümlü kullanım şartları ve hukuki metin kabulü

| Alan | Değer |
|---|---|
| **Kimlik** | TRIAL-009 |
| **Başlık** | Sürümlü kullanım şartları ve hukuki metin kabulü |
| **Kategori** | Trial |
| **Problem** | Kullanım şartları veya hukuki metinler güncellendiğinde kabul kaydı, sürüm izi ve yeniden kabul gereksinimi yoksa hukuki/operasyonel risk oluşur |
| **Önerilen çözüm** | Genel ürün yeteneği: sürümlü ToS/hukuki metin kabulü; kullanıcı veya tenant bağlamı; kabul zamanı; metin sürümü; audit kaydı; yeniden kabul gerektiren güncellemeler için zorunlu akış |
| **Kullanıcı değeri** | Uyumluluk; şeffaf onboarding ve hesap erişimi |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Uygulandı, canlıda (2026-10-16, ADR-029). Metinler yayında; hukukçu görüşü beklenmiyor (kullanıcı kararı 2026-11-09) |
| **Bağımlılıklar** | TRIAL-001 |
| **Notlar** | Trial/onboarding girişinde de uygulanır; yalnızca trial'a özgü değildir. DaySmart sandbox gözlemi (giriş akışı) — tenant/kullanıcı kapsamı ve audit **doğrulanmadı** → [IDEA-028](../research/ideas.md#idea-028--versioned-legal-terms-acceptance) |

### TRIAL-010 — Kiracı kapatma ve veri imha akışı

| Alan | Değer |
|---|---|
| **Kimlik** | TRIAL-010 |
| **Başlık** | Kiracı kapatma ve veri imha akışı |
| **Kategori** | Trial |
| **Problem** | Hukuki metinler (kullanım şartları 1.1, veri işleme sözleşmesi 1.2) yazılı kapatma talebinden itibaren 30 gün dışa aktarma, sonra 90 gün içinde silme/anonimleştirme diyor; kodda kapatma talebi, dışa aktarma penceresi ve kiracı verisini silen/anonimleştiren iş yok. Bugün süresi dolan hesap salt okunur kalır, veri süresiz saklanır |
| **Önerilen çözüm** | Kapatma talebinin kaydı; talepten itibaren 30 gün dışa aktarma penceresi; süre sonunda kiracı verisinin silinmesi/anonimleştirilmesi (yasal saklama yükümlülüğü olanlar ayrı tutulur) ve yazılı teyit; otomatik saklama süresi işi |
| **Kullanıcı değeri** | Metindeki taahhüdün kodla karşılanması; KVKK imha yükümlülüğü |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Canlıda (2026-12-01 19:03; `feature/kiraci-silme-onlemleri`, [ADR-058](../decisions/ADR-058-kiraci-kapatma-ve-kalici-silme-onlemleri.md)): platform yöneticisi hesabı kapatır / yeniden açar; kalıcı silme kapanıştan 30 gün sonra, çift onayla ve zorunlu yedekle sunucuda yürür; kapalı hesabın veri paketi `export-tenant` ile. Kalan: kliniğin kendi kapatma talebi kaydı, 90 gün sayacı ve otomatik saklama süresi işi, yazılı teyit metni |
| **Bağımlılıklar** | TRIAL-009 |
| **Notlar** | Kaynak: 2026-11-23 hukuki metin denetimi. Dışa aktarma bugün salt okunur hesapta da çalışır; `Tenant.Deactivate` girişi kapattığı için kapatılan kiracı dışa aktaramaz. Portal gizlilik metnindeki "giriş ve erişim kayıtları 2 yıl sonra silinir" için de temizleme işi yok |

---

## REPORT — Raporlama

### REPORT-001 — Rapor Merkezi

| Alan | Değer |
|---|---|
| **Kimlik** | REPORT-001 |
| **Başlık** | Rapor Merkezi |
| **Kategori** | Rapor |
| **Problem** | Her rapor sidebar'da ayrı menü öğesi oluşturuyor |
| **Önerilen çözüm** | Sidebar'da tek "Raporlar"; `/panel/reports` Rapor Merkezi; iç navigasyon |
| **Kullanıcı değeri** | Merkezi rapor keşfi; sidebar sade kalır |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | — |
| **Notlar** | → [ADR-003](../decisions/ADR-003-report-center.md). **Clients Module:** Client Dashboard analytics P3. **Contacts Module:** Contact Dashboard analytics P3 — → [daysmart.md](../competitors/daysmart.md#contact-dashboard--contact-list). **Reports Module:** Reports Dashboard KPIs (Active Patients/Clients/Appointments); 9 category predefined catalog — → [daysmart.md](../competitors/daysmart.md#reports-dashboard) |

### REPORT-002 — Rapor kategorileri

| Alan | Değer |
|---|---|
| **Kimlik** | REPORT-002 |
| **Başlık** | Rapor kategorileri |
| **Kategori** | Rapor |
| **Problem** | Raporlar arasında gezinme zor |
| **Önerilen çözüm** | Rapor Merkezi içinde kategori, kart veya sekme yapısı |
| **Kullanıcı değeri** | Hızlı rapor bulma |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Düşük |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | REPORT-001 |
| **Notlar** | Ödeme, randevu, muayene, aşı raporları kategoriler altında. **Reports Module:** DaySmart 9 category catalog (Schedule, Patients, Clients, Communications, Contacts, Inventory, Billing, Staff, Wellness Plan) — predefined reports not generic builder — → [daysmart.md](../competitors/daysmart.md#reports-dashboard). **E-Vet SMART (2026-09-29):** Üst menü **Rapor** altında kategorize predefined report catalog — Genel, Randevu, Resmi, Depo, Finansal (+ Rapor Özellikleri layout/print config); custom report builder gözlemlenmedi — → [e-vet.md](../competitors/e-vet.md#rapor) |

### REPORT-003 — Rapor favorileri

| Alan | Değer |
|---|---|
| **Kimlik** | REPORT-003 |
| **Başlık** | Rapor favorileri |
| **Kategori** | Rapor |
| **Problem** | Sık kullanılan raporlara hızlı erişim yok |
| **Önerilen çözüm** | Kullanıcı raporları favorilere ekleyebilir |
| **Kullanıcı değeri** | 2–3 etkileşimde sık raporlara ulaşım |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Düşük |
| **Durum** | Geliştirildi (main + origin, 2026-10-30): Rapor Merkezi'nde yıldızla favori, kullanıcı başına en çok 50; migration `AddReportFavorites` |
| **Bağımlılıklar** | REPORT-001 |
| **Notlar** | Gelecekte değerlendirilecek |

### REPORT-004 — Kaydedilmiş rapor filtreleri

| Alan | Değer |
|---|---|
| **Kimlik** | REPORT-004 |
| **Başlık** | Kaydedilmiş rapor filtreleri |
| **Kategori** | Rapor |
| **Problem** | Aynı filtreler her seferinde yeniden uygulanıyor |
| **Önerilen çözüm** | Filtre kombinasyonlarını kaydet ve yeniden kullan |
| **Kullanıcı değeri** | Tekrarlayan raporlama iş yükü azalır |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-30): rapor başına adla kayıtlı filtre (en çok 20); tarih aralığı kaydedilmez; migration `AddReportSavedFilters` |
| **Bağımlılıklar** | REPORT-001 |
| **Notlar** | Gelecekte değerlendirilecek |

### REPORT-005 — Ortak rapor filtre çubuğu

| Alan | Değer |
|---|---|
| **Kimlik** | REPORT-005 |
| **Başlık** | Ortak rapor filtre çubuğu |
| **Kategori** | Rapor |
| **Problem** | Her raporda farklı filtre UX'i |
| **Önerilen çözüm** | Rapor Merkezi genelinde tutarlı filtre bileşeni |
| **Kullanıcı değeri** | Öğrenme eğrisi düşer |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | REPORT-001 |
| **Notlar** | Gelecekte değerlendirilecek. **Reports Module:** As Of, range period, location, provider/staff, date range — report-specific subset — → [daysmart.md](../competitors/daysmart.md#reports-shared-behavior). **E-Vet SMART (2026-09-29):** Rapor ekranlarında sol report-specific filtre paneli + sağ print-oriented report preview shell; filtre seti rapora göre değişiyor — → [e-vet.md](../competitors/e-vet.md#shared-report-presentation-shell) |

### REPORT-006 — Claim bazlı rapor görünürlüğü

| Alan | Değer |
|---|---|
| **Kimlik** | REPORT-006 |
| **Başlık** | Claim bazlı rapor görünürlüğü |
| **Kategori** | Rapor |
| **Problem** | Kullanıcı yetkisi olmayan raporlar görünüyor |
| **Önerilen çözüm** | Operation claim'e göre rapor görünürlüğü |
| **Kullanıcı değeri** | Güvenli ve sade arayüz |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Düşük |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi; uç başına yetki ayrıntısı doğrulanmadı) |
| **Bağımlılıklar** | REPORT-001 |
| **Notlar** | Gelecekte değerlendirilecek. **E-Vet SMART (2026-09-29):** **Laboratuvar Test Sayısı Raporu** menüde görünür; reviewed account navigasyon sonrası **403** — page/report-level access enforcement observed; exact role/permission model ve permission administration UI **not verified**. Depo altındaki dört rapor için kullanıcı erişim engelini doğruladı; ayrı 403 ekranı gözlemlenmedi — → [e-vet.md](../competitors/e-vet.md#rapor--open--access-limited-items) |

### REPORT-007 — Excel/PDF dışa aktarma politikası

| Alan | Değer |
|---|---|
| **Kimlik** | REPORT-007 |
| **Başlık** | Excel/PDF dışa aktarma politikası |
| **Kategori** | Rapor |
| **Problem** | Rapor dışa aktarma ihtiyacı var; trial'da kısıtlanabilir |
| **Önerilen çözüm** | Excel ve PDF dışa aktarma; trial'da toplu dışa aktarma kısıtı |
| **Kullanıcı değeri** | Ofis dışı rapor paylaşımı |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-30): CSV/XLSX'i olan her rapora PDF (A4 yatay, PDFsharp 6.2.4 MIT, sürüm sabit); denemede 1.000 satır sınırı PDF'e de, ücretlide PDF 5.000 satır |
| **Bağımlılıklar** | REPORT-001, TRIAL-004 |
| **Notlar** | Gelecekte değerlendirilecek. **Reports Module:** Export observed across reports; exact format per report **doğrulanmadı** — → [daysmart.md](../competitors/daysmart.md#reports-shared-behavior). **E-Vet SMART:** Hesap ekstresi / müşteri-hasta hareketleri PDF+yazdır — → [e-vet.md](../competitors/e-vet.md#ekstreler--finansal-hareketler). **E-Vet SMART (2026-09-29):** Rapor ekranlarında shared shell — print-oriented preview + **Pdf** dropdown + download-like action + **Yazdır...**; Excel/CSV support not observed — → [e-vet.md](../competitors/e-vet.md#shared-report-presentation-shell) |

### REPORT-008 — İşletme performansı panosu

| Alan | Değer |
|---|---|
| **Kimlik** | REPORT-008 |
| **Başlık** | İşletme performansı panosu |
| **Kategori** | Rapor |
| **Problem** | Yönetici "bu dönem nasıl gidiyoruz" sorusunu tek yerde yanıtlayamıyor: Özet yalnız bugüne bakar, raporlar tek konuya; ciro, tahsilat ve iş hacmi yan yana görülemiyor, önceki dönemle karşılaştırılamıyor |
| **Önerilen çözüm** | Rapor Merkezi'nde "Yönetim > İşletme performansı": tarih aralığı + klinik filtresi, önceki dönem karşılaştırması; ciro (net ücret), net tahsilat, ödeme türü, açık alacak, muayene, aşı, randevu dağılımı göstergeleri; her sayı aynı filtreyle ilgili rapora iner. Dilim 1 tek salt okuma özet ucu (mevcut okuyucular), dilim 2 yeni sorgular (günlük ciro, hizmet/ürün, ortalama sepet, geliş, yeni müşteri), dilim 3 hekim bazlı |
| **Kullanıcı değeri** | Dönem performansı tek ekranda; sayılar raporlarla birebir eşleşir |
| **Öncelik** | P1 (öneri; zamanı kullanıcı kararı) |
| **Tahmini zorluk** | Dilim 1 Orta, dilim 2 Orta, dilim 3 Yüksek (tahmin; ölçülmedi) |
| **Durum** | Dilim 1 uygulandı (2026-10-28; backend `PERFORMANCE_SUMMARY_API_CONTRACT.md` + panel Rapor Merkezi > Yönetim). Dilim 2'nin bir kısmı (geliş, tekil hasta sahibi, hizmet/ürün) ve dilim 3 (hekim bazlı muayene ve ciro) TIER-004 ile Profesyonel ve Kurumsal'da uygulandı (2026-11-08); atama kuralı kapsam taslağındaki öneri (ziyaretin sorumlu hekimi, ziyaretsiz muayenede kesinleştiren, satış atanmamış). Şubeler özeti (tüm şubeler yan yana) TIER-007 ile Kurumsal'da uygulandı (2026-11-08); aynı dönem yüklemesini kullanır. Tamamlandı sayıldı (kullanıcı, 2026-11-16); yeni gösterge istenirse ayrı iş açılır |
| **Bağımlılıklar** | REPORT-001, REPORT-005, REPORT-006 |
| **Notlar** | Kapsam, metrik listesi (mevcut uçlarla karşılananlar işaretli), filtre, yetki, UX ve açık sorular → [İşletme performansı panosu kapsam taslağı](../ux/ISLETME-PERFORMANS-PANOSU-2026-10.md). Dilim 1–2 için ADR gerekmez (ADR-003 kapsamı, salt okuma, veri modeli/izin değişmez); dilim 3'te hekim ataması veri modelini değiştirirse ADR. Dilim 1'de yeni izin yok (bölüm bazlı mevcut okuma izinleri). Rakip: **E-Vet VKY** yönetim analitiği (aylık ciro/tahsilat değişimi, personel ve ürün tipi satışı, müşteri değişimi, aşı yapılan/bekleyen) — düzen kopyalanmaz → [e-vet.md](../competitors/e-vet.md#vky-modül); **DaySmart** Reports/Billing Dashboard göstergeleri → [daysmart.md](../competitors/daysmart.md#reports-dashboard). AI-101 aynı özet ucunu kullanır |

---

## UX — Kullanıcı deneyimi

### UX-001 — Sidebar sadeleştirme

| Alan | Değer |
|---|---|
| **Kimlik** | UX-001 |
| **Başlık** | Sidebar sadeleştirme |
| **Kategori** | UX |
| **Problem** | Sidebar zamanla şişiyor; tanım ekranları ana menüde |
| **Önerilen çözüm** | Günlük operasyon dışı tanımları Ayarlar altına taşı; menü grupları netleştir |
| **Kullanıcı değeri** | Daha az bilişsel yük |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | UX-002 |
| **Notlar** | → [ADR-004](../decisions/ADR-004-navigation-and-menu-philosophy.md). **Platform Module:** Global Quick Create top bar — → [daysmart.md](../competitors/daysmart.md#platform-quick-create) |

### UX-002 — Ayarlar > Tanımlar merkezi

| Alan | Değer |
|---|---|
| **Kimlik** | UX-002 |
| **Başlık** | Ayarlar > Tanımlar merkezi |
| **Kategori** | UX |
| **Problem** | Türler, ırklar, ürün kategorileri sidebar'ı kalabalıklaştırıyor |
| **Önerilen çözüm** | Ayarlar > Tanımlar altında topla |
| **Kullanıcı değeri** | Ana menü sade kalır |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | UX-003, UX-004, UX-005 |
| **Notlar** | Kabul edilmiş hedef; henüz uygulanmadı. **DaySmart (observed):** Settings ≠ tek key/value tablosu; searchable List of Configurations (Option/Value/Description). **Vetinity (implication):** Tanımlar merkezi domain ownership ile büyümeli; policy registry searchable + discoverable olmalı — alfabetik dev tablo UX hedefi değil. → [daysmart.md](../competitors/daysmart.md#config-list), [daysmart.md](../competitors/daysmart.md#sandbox--settings--configuration) |

### UX-003 — Türlerin Tanımlar altına alınması

| Alan | Değer |
|---|---|
| **Kimlik** | UX-003 |
| **Başlık** | Türlerin Tanımlar altına alınması |
| **Kategori** | UX |
| **Problem** | Türler günlük ana operasyon değil |
| **Önerilen çözüm** | Ayarlar > Tanımlar > Türler |
| **Kullanıcı değeri** | Sidebar sadeleşir |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Düşük |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | UX-002 |
| **Notlar** | Derin linkler korunmalı |

### UX-004 — Irkların Tanımlar altına alınması

| Alan | Değer |
|---|---|
| **Kimlik** | UX-004 |
| **Başlık** | Irkların Tanımlar altına alınması |
| **Kategori** | UX |
| **Problem** | Irklar günlük ana operasyon değil |
| **Önerilen çözüm** | Ayarlar > Tanımlar > Irklar |
| **Kullanıcı değeri** | Sidebar sadeleşir |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Düşük |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | UX-002 |
| **Notlar** | Derin linkler korunmalı. DaySmart sandbox: breed aramada tür/grup etiketi birlikte; Vetinity species + breed ayrı model korunmalı |

### UX-005 — Ürün kategorilerinin Tanımlar altına alınması

| Alan | Değer |
|---|---|
| **Kimlik** | UX-005 |
| **Başlık** | Ürün kategorilerinin Tanımlar altına alınması |
| **Kategori** | UX |
| **Problem** | Ürün kategorileri sidebar'ı kalabalıklaştırıyor |
| **Önerilen çözüm** | Ayarlar > Tanımlar > Ürün Kategorileri |
| **Kullanıcı değeri** | Sidebar sadeleşir |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Düşük |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | UX-002 |
| **Notlar** | Derin linkler korunmalı |

### UX-006 — Global search ve recent navigation

| Alan | Değer |
|---|---|
| **Kimlik** | UX-006 |
| **Başlık** | Global search ve recent navigation |
| **Kategori** | UX |
| **Problem** | Modüller arası geçiş ve entity bulma yavaş; hasta/müşteri araması günlük operasyonu yavaşlatır |
| **Önerilen çözüm** | Persistent global search yüzeyi; entity-aware sonuç gruplama/filtreleme; Recently Viewed; arama sonucundan doğrudan navigation |
| **Kullanıcı değeri** | Navigation maliyeti düşer; sık kullanılan kayıtlara hızlı dönüş |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Geliştirildi (main + origin, 2026-10-30): Ctrl/Cmd+K paletinde son görüntülenen 10 müşteri/hasta/muayene (kullanıcı+kiracı başına, tarayıcıda) |
| **Bağımlılıklar** | UX-001 |
| **Notlar** | **DaySmart (observed):** kategori ör. Schedule/Patients/Clients/Contacts/Inventory/Billing; Patient All/Name/Chip/Tag; Recently Viewed cross-entity; `LastName, FirstName` tam sorgu fail / partial success — → [daysmart.md](../competitors/daysmart.md#sandbox--global-search). **Vetinity (implication):** toleranslı kişi araması — ad-soyad sırası, soyad-ad, `Soyad, Ad`, partial, fazla/eksik boşluk, TR karakter, case-insensitive. → [PATTERN-025](../research/patterns.md#pattern-025--global-search-and-recent-navigation) |

### UX-007 — Rol bazlı ayrı menüler

| Alan | Değer |
|---|---|
| **Kimlik** | UX-007 |
| **Başlık** | Rol bazlı ayrı menüler (Resepsiyon / Hekim / Yönetici) |
| **Kategori** | UX |
| **Problem** | Aşama 8 menüsü izne göre süzülür ama her rol aynı grup yapısını görür; pilotta rol bazlı sadeleştirme ihtiyacı çıkabilir |
| **Önerilen çözüm** | Rol başına özel menü düzeni (grup sırası, varsayılan sayfa, kısayollar); izin altyapısı değişmeden üstüne ince bir katman |
| **Kullanıcı değeri** | Her kullanıcı yalnız kendi günlük işini görür; öğrenme maliyeti düşer |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta (tahmin; ölçülmedi) |
| **Durum** | Ertelendi (kullanıcı kararı 2026-10-13: önce izne göre süzülen 6 gruplu menü) |
| **Bağımlılıklar** | Aşama 8 Dilim 1 (menü ve gezinti kaydı) |
| **Notlar** | Pilot klinikte gerçek kullanıcı geri bildirimi gelmeden yapılmaz; keşif `docs/ASAMA8_DISCOVERY.md` D-M1 seçenek c |

### UX-008 — Kişiye özel bildirimler ve onay akışı (kalıcı bildirim modeli)

| Alan | Değer |
|---|---|
| **Kimlik** | UX-008 |
| **Başlık** | Kişiye özel bildirimler ve onay akışı |
| **Kategori** | UX |
| **Problem** | Açık işler ilk sürümde kaynak kayıtlardan hesaplanan liste olacak; kişiye özel olaylar (örn. kesinleşmiş muayeneye sonradan eklenen uygulama, atanan görev) bu modelle iletilemez |
| **Önerilen çözüm** | Kalıcı bildirim modeli (kime, olay, okundu/çözüldü); ilk kullanım: sonradan eklenen kayıtlar için muayene hekimine bildirim ve opsiyonel onay ([ADR-013](../decisions/ADR-013-finalized-examination-late-entries-and-administration-void.md)); topbar zil |
| **Kullanıcı değeri** | Hekim kendi hastasındaki sonradan değişiklikten haberdar olur; denetim izi iş akışına dönüşür |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Yüksek (tahmin: backend model + migration + frontend; ölçülmedi) |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): ADR-042 online randevu talebi ve bildirim merkezi; migration `AddOnlineAppointmentRequestsAndNotifications`, izin `AppointmentRequests.Manage` |
| **Bağımlılıklar** | Aşama 8 açık işler (hesaplanan liste); ADR-013 uygulaması |
| **Notlar** | Hesaplanan listeyle çelişmemesi için yalnız olay tabanlı/kişiye atanan işler bu modele girer; keşif `docs/ASAMA8_DISCOVERY.md` D-N1, D-N2 |

### UX-009 — Menü görünümünün son hali (satırlar netleşince)

| Alan | Değer |
|---|---|
| **Kimlik** | UX-009 |
| **Başlık** | Menü görünümü tekrar düzeltilecek (şu anki hali nihai değil) |
| **Kategori** | UX |
| **Problem** | Menü seçenek A (tek kenar çubuğu, sabit simge sütunu, etiketler sağa açılır) geçici olarak kabul edildi. Menü satırları (sayfalar ve gruplar) henüz netleşmedi; simge ağırlığı, şerit genişliği ve kapalı durumda grup adlarının anlaşılması açık |
| **Önerilen çözüm** | Menü satırları netleşince görünümü yeniden gözden geçir: simge boyutu/ağırlığı, şerit genişliği (şu an 80 px), kapalı durumda grup ayrımı (renk veya kısa etiket), satır aralıkları |
| **Kullanıcı değeri** | Kalıcı, tutarlı ve rahat okunan menü |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Düşük (tahmin; ölçülmedi) |
| **Durum** | Planlandı (kullanıcı kararı 2026-10-13: "şu an nihai hali değil, menü satırları netleşince tekrar düzeltilecek") |
| **Bağımlılıklar** | Menü satırlarının (sayfa ve grup listesi) kesinleşmesi |
| **Notlar** | Frontend dalı `feature/menu-secenek-a`; kapalı şerit grup adı kaybı ve simge ağırlığı gözlemleri 2026-10-13 ekran görüntülerinden |

### UX-010 — İngilizce dil desteği

| Alan | Değer |
|---|---|
| **Kimlik** | UX-010 |
| **Başlık** | Ürünün İngilizce sürümü |
| **Kategori** | UX |
| **Problem** | Ürün yalnız Türkçe. Arayüz metinleri kodun içine yazılı; i18n altyapısı bilinçli olarak kurulmadı (roadmap/KOD-INCELEME-2026-10-27.md) |
| **Önerilen çözüm** | Kapsam tasarlanacak: panel, hasta sahibi portalı, tanıtım sitesi, klinik siteleri, Veteriner bul, e-posta şablonları, PDF çıktıları, hata mesajları. Dil seçimi kullanıcı, klinik ya da hasta sahibi düzeyinde olabilir. Tarih, para ve sayı biçimi dile göre değişir. Türkiye'ye özgü kayıt defterleri, KVKK ve e-belge metinleri kapsam kararı ister. Angular i18n mi, çalışma anında yüklenen çeviri dosyaları mı, karar ADR ile verilir |
| **Kullanıcı değeri** | İngilizce konuşan hekim, personel ve hasta sahipleri; yurt dışı pazara açılma |
| **Öncelik** | P3 (kullanıcı, 2026-11-17: "sonra yapalım") |
| **Tahmini zorluk** | Yüksek (tahmin; ölçülmedi). Bütün arayüz metinlerinin koddan çıkarılması gerekir |
| **Durum** | Planlandı (kullanıcı isteği 2026-11-12: "Bir ara da ingilizce kısmını da yapıcaz projenin onu da yapılacaklara ekle") |
| **Bağımlılıklar** | Kapsam ve dil seçimi kararı (ADR) |
| **Notlar** | Zamanlaması kullanıcıda; pilot ve canlıya çıkış işlerinden sonra |

---

## EXAM — Muayene deneyimi

### EXAM-001 — Modern muayene çalışma alanı

| Alan | Değer |
|---|---|
| **Kimlik** | EXAM-001 |
| **Başlık** | Modern muayene çalışma alanı |
| **Kategori** | Muayene |
| **Problem** | Muayene Vetinity'nin en kritik alanı; mevcut deneyim yeterince birleşik değil |
| **Önerilen çözüm** | Tam sayfa veya geniş çalışma alanı; hasta bağlamı korunur |
| **Kullanıcı değeri** | Tek ekranda klinik akış |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | EXAM-002–005 |
| **Notlar** | **Dilim 1 kabul edildi (2026-10-10, kullanıcı kararı); kod `feature/muayene-dilim1` dalında, main'e merge/deploy bekliyor — "Tamamlandı" değil.** Gerçek Draft/Finalized ve revizyon Aşama 4'te. Kalan doğrulamalar: [AJAN-KUYRUGU](../roadmap/AJAN-KUYRUGU.md). → [ADR-005](../decisions/ADR-005-modern-examination-experience.md). DaySmart (2026-08-02 bölüm 2): üst bağlam bandı, SOAP bölümleri, sistematik muayene, lock — sandbox doğrulanmadı |

### EXAM-002 — Şikâyet ve anamnez bölümü

| Alan | Değer |
|---|---|
| **Kimlik** | EXAM-002 |
| **Başlık** | Şikâyet ve anamnez bölümü |
| **Kategori** | Muayene |
| **Problem** | SOAP Subjective karşılığı Türkçe terminolojiyle sunulmalı |
| **Önerilen çözüm** | Şikâyet ve anamnez alanı |
| **Kullanıcı değeri** | Doğal veteriner dili |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | EXAM-001 |
| **Notlar** | Dilim 1 EXAM-001 ile kabul edildi (2026-10-10); merge/deploy bekliyor |

### EXAM-003 — Klinik bulgular ve vital değerler

| Alan | Değer |
|---|---|
| **Kimlik** | EXAM-003 |
| **Başlık** | Klinik bulgular ve vital değerler |
| **Kategori** | Muayene |
| **Problem** | Objective bulgular yapılandırılmış alanlarda tutulmalı |
| **Önerilen çözüm** | Klinik bulgular bölümü; vital değer girişi |
| **Kullanıcı değeri** | Standart kayıt; raporlama kolaylığı |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | EXAM-001 |
| **Notlar** | Dilim 1 kabul edildi (2026-10-10); merge/deploy bekliyor. Vitaller opsiyonel, kısmi güncellemede null=dokunma, `clearVitals` ile toptan temizleme. DaySmart sandbox — Treatment Board vital özet; **Patients Module** Overview snapshot (Weight, Temp, HR, RR) + Vitals History (Reference: SOAP) → [daysmart.md](../competitors/daysmart.md#patient-profile--header--overview) |

### EXAM-004 — Değerlendirme / tanı alanı

| Alan | Değer |
|---|---|
| **Kimlik** | EXAM-004 |
| **Başlık** | Değerlendirme / tanı alanı |
| **Kategori** | Muayene |
| **Problem** | Assessment karşılığı Türkçe sunulmalı |
| **Önerilen çözüm** | Değerlendirme / tanı alanı |
| **Kullanıcı değeri** | Klinik karar kaydı |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | EXAM-001 |
| **Notlar** | Dilim 1 kabul edildi (2026-10-10); merge/deploy bekliyor. **Canlı sandbox — Patients Module:** Open Diagnoses (Overview); Custom Diagnoses clinic catalog ≠ patient diagnosis — hybrid catalog + free text adayı → [daysmart.md](../competitors/daysmart.md#clinic-wide-labs--images--rx-requests--custom-diagnoses--analytics) |

### EXAM-005 — Tedavi planı

| Alan | Değer |
|---|---|
| **Kimlik** | EXAM-005 |
| **Başlık** | Tedavi planı |
| **Kategori** | Muayene |
| **Problem** | Plan bölümü muayene akışına entegre olmalı |
| **Önerilen çözüm** | Plan / tedavi planı alanı |
| **Kullanıcı değeri** | Muayeneden tedaviye kesintisiz geçiş |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | EXAM-001 |
| **Notlar** | Dilim 1 kabul edildi (2026-10-10); merge/deploy bekliyor. Plan alanı eklendi; tedavi/reçete/stok bağlantısı Aşama 5'te |

### EXAM-006 — Muayene şablonları

| Alan | Değer |
|---|---|
| **Kimlik** | EXAM-006 |
| **Başlık** | Muayene şablonları |
| **Kategori** | Muayene |
| **Problem** | Tekrarlayan muayene tipleri her seferinde sıfırdan yazılıyor |
| **Önerilen çözüm** | Önceden tanımlı muayene şablonları |
| **Kullanıcı değeri** | Hız; tutarlılık |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | EXAM-001 |
| **Notlar** | Stratejik hedef. **Settings/Templates Module:** Medical Note Templates — structured builder (Section→Group→Field); SOAP + Holistic + Client Communication; field types (numeric+unit, controlled score, multi-select); system-bound components (Diagnoses) — → [daysmart.md](../competitors/daysmart.md#templates-medical-notes). Template definition ≠ completed note — → [daysmart.md](../competitors/daysmart.md#templates-vs-runtime) |

### EXAM-007 — Tedavi bundle/paketleri

| Alan | Değer |
|---|---|
| **Kimlik** | EXAM-007 |
| **Başlık** | Tedavi bundle/paketleri |
| **Kategori** | Muayene |
| **Problem** | Sık uygulanan tedavi kombinasyonları tek tek ekleniyor |
| **Önerilen çözüm** | Hazır tedavi paketleri |
| **Kullanıcı değeri** | Hızlı uygulama |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): şablona isteğe bağlı paket fiyatı, tek paket kalemi + pakete dahil uygulama (kullanıcı kararı, ADR-018 eki); migration `AddExaminationPackagePrice` |
| **Bağımlılıklar** | EXAM-001 |
| **Notlar** | DaySmart (2026-08-02 bölüm 2): check-in ve medical note'tan seçim. **Templates Module:** Bundle Items/Activities/Actions üç katman; quantity/price ranges; clinical activity ≠ billable item; Bundle Action ≠ Form Logic — → [daysmart.md](../competitors/daysmart.md#templates-bundles). **Inventory/Boarding/Treatment Board** cross-ref korunur — → [daysmart.md](../competitors/daysmart.md#inventory-bundles), [daysmart.md](../competitors/daysmart.md#new-bundle-sihirbaz) |

### EXAM-008 — Doz hesaplayıcı

| Alan | Değer |
|---|---|
| **Kimlik** | EXAM-008 |
| **Başlık** | Doz hesaplayıcı |
| **Kategori** | Muayene |
| **Problem** | Manuel doz hesabı hata riski taşır |
| **Önerilen çözüm** | Muayene/tedavi akışına gömülü doz hesaplayıcı |
| **Kullanıcı değeri** | Güvenlik; hız |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): muayenede doz hesaplayıcı (kg × doz/kg, konsantrasyondan hacim); kendisi kaydetmez. 2026-11-04 (kullanıcı: "Evet, ekle"): "Plana ekle" hesabı "Doz hesabı: …" satırı olarak muayene planının sonuna yazar, kayıt hekim kaydedince olur; "Hesabı kopyala" yedek |
| **Bağımlılıklar** | EXAM-001 |
| **Notlar** | AI bağımsız doz kararı vermez; klinik karar hekimde kalır. DaySmart (2026-08-02 bölüm 2): kg, mg/kg, konsantrasyon, toplam doz/hacim — sandbox doğrulanmadı. P3 / araştırılacak aday olarak da değerlendirilebilir → [IDEA-024](../research/ideas.md#idea-024--embedded-dosage-support) |

### EXAM-009 — Kalıcı alerji ve dikkat uyarıları

| Alan | Değer |
|---|---|
| **Kimlik** | EXAM-009 |
| **Başlık** | Kalıcı alerji ve dikkat uyarıları |
| **Kategori** | Muayene |
| **Problem** | Kritik hasta bilgileri muayene sırasında kaybolabiliyor |
| **Önerilen çözüm** | Hayvan profilinde kalıcı uyarı paneli; muayenede görünür |
| **Kullanıcı değeri** | Klinik güvenlik |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | EXAM-001 |
| **Notlar** | DaySmart uyarı panelinden ilham. **Patients Module:** Attention panel; Notes Priority. **Clients Module:** Client Notes (Profile Only, Pop-up) — clinical SOAP **değil** — → [daysmart.md](../competitors/daysmart.md#client-notes) |

### EXAM-010 — Muayene sırasında hızlı lab/reçete/görüntüleme bağlantısı

| Alan | Değer |
|---|---|
| **Kimlik** | EXAM-010 |
| **Başlık** | Muayene sırasında hızlı lab/reçete/görüntüleme bağlantısı |
| **Kategori** | Muayene |
| **Problem** | İlişkili kayıtlar kopuk ekranlarda |
| **Önerilen çözüm** | Muayene çalışma alanından lab, reçete, görüntüleme hızlı erişim |
| **Kullanıcı değeri** | Bağlam korunur |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-30): muayeneden lab istemi ve reçete bağlamı dolu açılır; testle doğrulandı |
| **Bağımlılıklar** | EXAM-001, IMG-001 |
| **Notlar** | |

### EXAM-011 — Klinik snippet sistemi

| Alan | Değer |
|---|---|
| **Kimlik** | EXAM-011 |
| **Başlık** | Klinik snippet sistemi |
| **Kategori** | Muayene |
| **Problem** | Tekrarlayan anamnez soru setleri her muayenede elle yazılıyor |
| **Önerilen çözüm** | `#` tetiklemeli snippet listesi; seçilen snippet yapılandırılmış metni ilgili alana yerleştirir |
| **Kullanıcı değeri** | Hızlı yapılandırılmış veri girişi |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (P1 Dalga 4a, 2026-11-01; main + origin; main'e 2026-11-02, origin'e 2026-11-04): muayenede `anamnesis/findings/assessment/plan/notes` alanlarında `#kısayol` ile metin parçası imlece eklenir (istemci tarafı, AI değil, muayene şeması değişmez). BE `9c850b69`, FE `c2b2510c`, `944036ff`; sözleşme backend `docs/CLINICAL_SNIPPET_API_CONTRACT.md` (muayene şablonuyla ayrım tablosu §1). Tarayıcıda denenmedi |
| **Bağımlılıklar** | EXAM-002 |
| **Notlar** | **AI değildir**. **Templates Module:** Snippets template catalog + hashtag/shortcut — Settings > Templates > Snippets — → [daysmart.md](../competitors/daysmart.md#templates-letters-snippets-attachments) |

### EXAM-012 — Klinik bazlı snippet yönetimi

| Alan | Değer |
|---|---|
| **Kimlik** | EXAM-012 |
| **Başlık** | Klinik bazlı snippet yönetimi |
| **Kategori** | Muayene |
| **Problem** | Snippet'lar merkezi yönetilmezse tutarsızlık oluşur |
| **Önerilen çözüm** | Klinik ayarlarında snippet oluşturma, düzenleme, paylaşım |
| **Kullanıcı değeri** | Tutarlı anamnez ve bulgu girişi |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (P1 Dalga 4a, 2026-11-01; main + origin; main'e 2026-11-02, origin'e 2026-11-04): Ayarlar → Tanımlar → Metin parçaları (kiracı düzeyi, kısayol tekil, en çok 200, pasifleştirme; izinler `ClinicalSnippets.*`). Migration `AddClinicalSnippets`. BE `9c850b69`, FE `4afa9a61` |
| **Bağımlılıklar** | EXAM-011 |
| **Notlar** | Yönetim ekranı sandbox'ta doğrulanmadı |

### EXAM-013 — Bundle kalem seçimi ve miktar düzenleme

| Alan | Değer |
|---|---|
| **Kimlik** | EXAM-013 |
| **Başlık** | Bundle kalem seçimi ve miktar düzenleme |
| **Kategori** | Muayene |
| **Problem** | Paket içindeki tüm kalemler her vakada uygulanmayabilir |
| **Önerilen çözüm** | Bundle kalemlerini dahil/hariç bırakma ve miktar düzenleme |
| **Kullanıcı değeri** | Esnek paket uygulama |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Sıraya alındı (kullanıcı kararı 2026-11-20: yürüyen işler bitince kodlanacak). Araştırıldı (2026-11-09, [not](../research/p2-arastirma-2026-11-09.md)): uygulama önizlemesinde satır dahil/hariç ve miktar; uygulama komutuna isteğe bağlı satır listesi, migration yok; fiyatlı pakette fiyat sabit (ücrete çevirirken düzenlenir). **Tamamlandı (2026-11-11):** backend ve frontend `main`e birleşti (BE `6e940ad7`, FE `71633052`); **canlıda** (2026-11-14 git kontrolü: canlı sürümde) |
| **Bağımlılıklar** | EXAM-007 |
| **Notlar** | DaySmart gözlemi — sandbox doğrulanmadı. **Templates Module:** Bundle Items — dahil/hariç, quantity/price range (ör. 1–2 Tablets, $50–100) — → [daysmart.md](../competitors/daysmart.md#templates-bundles) |

### EXAM-014 — Item rules (bundle ve record oluşturma)

| Alan | Değer |
|---|---|
| **Kimlik** | EXAM-014 |
| **Başlık** | Item rules (bundle ve record oluşturma) |
| **Kategori** | Muayene |
| **Problem** | Ürün/kalem seçildiğinde next due, reminder, route, invoice ve stok alanları manuel dolduruluyor; bundle kalemlerinde otomatik kurallar yönetilemiyor |
| **Önerilen çözüm** | "Apply Item Rule" benzeri yapılandırılabilir kural; ürün seçiminde alan otomatik doldurma |
| **Kullanıcı değeri** | Tutarlı uygulama; hız; stok-finans-klinik senkronizasyon adayı |
| **Öncelik** | P3 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Araştırılacak |
| **Bağımlılıklar** | EXAM-013, RECORD-006 |
| **Notlar** | DaySmart sandbox observation (2026-08-02 bölüm 3): record oluşturmada Apply Item Rule; next due, reminder, quantity, route, invoice, stok. Kural motoru doğrulanmadı → [PATTERN-021](../research/patterns.md#pattern-021--item-rule-field-population). **Inventory Module** Item Actions; Rules (species/weight/age). **Templates Module:** Bundle Actions (Create form/reminder/task, Change patient status, Print certificate vb.); When Using item binding; **Bundle Action ≠ Form Logic** — → [daysmart.md](../competitors/daysmart.md#templates-bundles), [daysmart.md](../competitors/daysmart.md#inventory-item-actions) |

### EXAM-015 — Medical note lock

| Alan | Değer |
|---|---|
| **Kimlik** | EXAM-015 |
| **Başlık** | Medical note lock |
| **Kategori** | Muayene |
| **Problem** | Eşzamanlı düzenleme klinik not tutarsızlığına yol açabilir |
| **Önerilen çözüm** | Muayene notunu kilitleme; yetkili kullanıcı unlock |
| **Kullanıcı değeri** | Kayıt bütünlüğü |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Canlıda, tamamlandı sayıldı (kullanıcı, 2026-11-16): kesinleştirme kilidi ve ek not var; kilit açma bilerek yok (ADR-013), ihtiyaç doğarsa ayrı iş |
| **Bağımlılıklar** | EXAM-001 |
| **Notlar** | DaySmart lock aksiyonu gözlemlendi — sandbox doğrulanmadı. **Patients Module:** Medical Notes History lock icon — finalized anlamı **doğrulanmadı** → [daysmart.md](../competitors/daysmart.md#medical-notes). **DaySmart (observed):** Lock Medical Notes clinic policy — → [daysmart.md](../competitors/daysmart.md#config-lock-medical-notes). **Vetinity (implication):** Draft → Finalized/Locked → audit-safe correction/addendum; DaySmart irreversible auto-lock otomatik requirement değil — → [PATTERN-019](../research/patterns.md#pattern-019--auditable-record-actions) |

---

## HOSP — Hospitalization (Yatış)

> **Kaynak:** [v1-release-scope](../roadmap/v1-release-scope.md) (Release Blocker #14), [ux/navigation](../ux/navigation.md) (Yatışlar), [design-decisions](../ux/design-decisions.md) (Yatış ≠ pansiyon). Pansiyon/boarding kapsam dışı.

### HOSP-001 — Yatış yaşam döngüsü ve aktif yatışlar

| Alan | Değer |
|---|---|
| **Kimlik** | HOSP-001 |
| **Başlık** | Yatış yaşam döngüsü ve aktif yatışlar |
| **Kategori** | Hospitalization |
| **Problem** | Tıbbi yatış (hospitalization) kaydı oluşturulamıyor; klinikte aktif yatan hastalar operasyonel olarak görülemiyor |
| **Önerilen çözüm** | Hasta için yatış kaydı: kabul/başlangıç → aktif yatış → taburcu/çıkış; hasta, giriş/çıkış zamanı, durum. Sidebar **Yatışlar** modülünde aktif yatış listesi; satırdan hasta/yatış bağlamına geçiş |
| **Kullanıcı değeri** | v1 yatış modülü; resepsiyon/hekim operasyon görünürlüğü |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | — |
| **Notlar** | v1 Release Blocker → [v1-release-scope](../roadmap/v1-release-scope.md). Navigasyon → [ux/navigation.md](../ux/navigation.md). Raporlama: ayrı HOSP rapor epic değil; yatış verisi [REPORT-001](#report-001--rapor-merkezi) / [REPORT-002](#report-002--rapor-kategorileri) üzerinden erişilebilir olmalı (aktif/geçmiş yatış listesi — detay TBD). **TBD (v1 dışı / future):** medication administration, nursing sheet, treatment schedule gibi inpatient alt workflow'lar. **Competitor evidence (requirement değil):** E-Vet global Hospitalizasyonlar + hasta Hospitalizasyon Geçmişi — → [e-vet.md](../competitors/e-vet.md#global-hospitalizasyon-modül) · [geçmiş](../competitors/e-vet.md#hospitalizasyon-geçmişi) (2026-10-04 pass; scope değişmedi) |

### HOSP-002 — Yatış konum ataması

| Alan | Değer |
|---|---|
| **Kimlik** | HOSP-002 |
| **Başlık** | Yatış konum ataması |
| **Kategori** | Hospitalization |
| **Problem** | Aktif yatışın klinik içi yeri (bölüm/oda) takip edilemiyor |
| **Önerilen çözüm** | Yatış kaydına klinik tanımlı konum bağlantısı; minimum abstraction: bölüm/alan + oda veya klinik tarafından tanımlanan yatış konumu. Kaynak hiyerarşisi (oda/kafes/locate) **TBD** |
| **Kullanıcı değeri** | Yatış operasyonu; ekip koordinasyonu |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 gece): iki seviyeli Bölüm → Oda tanımları (Ayarlar > Tanımlar > Yatış konumları, klinik bazlı, pasife alma), yatış formunda oda seçimi, liste/detayda "Bölüm / Oda"; kapasite/çakışma yok (karar). Tarayıcıda denendi (2026-10-25): bölüm ve oda tanımı oluşturma, yatış formunda Bölüm → Oda; formda bulunan geliştirme-modu hatası (yatış tarihi alt sınırının her turda yeniden hesaplanması, NG0100) düzeltildi (frontend `72ce00e9`). Migration yerel dev DB'ye uygulandı; paylaşılan/üretim DB ayrı onay |
| **Bağımlılıklar** | HOSP-001 |
| **Notlar** | E-Vet UI örneği (Bölüm/Oda/Veteriner) Vetinity alan/requirement kopyası değildir — → [e-vet.md](../competitors/e-vet.md#global-hospitalizasyon-modül). Odalar/kaynak tanımları Ayarlar/Tanımlar ile ilişkilendirilebilir — kesin IA **TBD**; kapasite/conflict E-Vet’te **NOT VERIFIED** |

### HOSP-003 — Hasta yatış geçmişi ve klinik bağlam

| Alan | Değer |
|---|---|
| **Kimlik** | HOSP-003 |
| **Başlık** | Hasta yatış geçmişi ve klinik bağlam |
| **Kategori** | Hospitalization |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Problem** | Hasta kaydından aktif/geçmiş yatışlar ve yatış süresince klinik kayıtlara erişim dağınık |
| **Önerilen çözüm** | Patient-scoped read surface: aktif yatış + geçmiş yatış listesi ([TIMELINE-001](#timeline-001--hasta-timeline) read-model ile hizalanabilir; duplicate storage önerilmez). Yatış bağlamından ilgili muayene/tedavi/klinik kayıtlara geçiş — [EXAM-001](#exam-001--modern-muayene-çalışma-alanı), [RECORD-001](#record-001--recordfinans-bağlantısı-görünürlüğü) capability'lerini duplicate etmeden bağlam sağlar |
| **Kullanıcı değeri** | Hasta merkezli yatış geçmişi; yatış–klinik süreklilik |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Orta |
| **Bağımlılıklar** | HOSP-001, TIMELINE-001 |
| **Notlar** | Filtre/tarih aralığı → [TIMELINE-003](#timeline-003--timeline-filtreleri). **Competitor evidence:** E-Vet hasta kartı Hospitalizasyon Geçmişi + global süreklilik — → [e-vet.md](../competitors/e-vet.md#hospitalizasyon-geçmişi) · [global modül](../competitors/e-vet.md#global-hospitalizasyon-modül). **TBD:** “Tedavisi var mı?” benzeri göstergenin veri kaynağı; inpatient treatment schedule |

### HOSP-004 — Vital ölçümü ve yatış izlemi

| Alan | Değer |
|---|---|
| **Kimlik** | HOSP-004 |
| **Başlık** | Vital ölçümü ve yatış izlemi |
| **Kategori** | Hospitalization |
| **Problem** | Vitaller yalnız muayenenin dört alanında; yatan hastada gün içinde tekrarlanan ölçümler (ateş, nabız, solunum, kilo) kaydedilemiyor ve eğilimi görülemiyor |
| **Önerilen çözüm** | Ayrı tipli kayıt türü "vital ölçümü" (zaman damgalı sayısal değerler; yatışa veya muayeneye bağlanabilir); hasta kartında ve yatış detayında eğilim grafiği. Kilo geçmişi muayene vitalleri ile bu kaydı birleştirir. ADR-043 tabanına uyar (klinik kapsamı, değişiklik geçmişi, zaman çizelgesi, gerekçeli iptal) |
| **Kullanıcı değeri** | Yatış izlemi; klinik eğilimin görünürlüğü |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta (tahmin; ölçülmedi) |
| **Durum** | Canlıda (2026-11-21). Backend 13:31 (`e667628d`; sözleşme `docs/VITAL_SIGNS_API_CONTRACT.md`), ekran 14:55 (panel `dd8ad7e2`; [sürüm notu](../release-notes/2026-11-21-panel-vital-asi-saati.md)). Ekran tasarım B · Eğilim (kullanıcı seçimi 2026-11-20; taslaklar FE `taslak/vital-olcumu`). Yatış detayı, muayene ve hasta kartında hızlı giriş, dört eğilim grafiği, düzenleme, gerekçeli iptal |
| **Bağımlılıklar** | HOSP-001, [RECORD-006](#record-006--birleşik-record-modeli-ve-tip-bazlı-dinamik-form) |
| **Notlar** | DaySmart History "Vitals" filtresi → [daysmart.md](../competitors/daysmart.md#records). Prosedür ayrı tür olarak açılmadı (ADR-043 AK-9); hizmet bağı gerekirse tedavi kaydına eklenir |

---

## CHECKIN — Check-in orkestrasyonu

### CHECKIN-001 — Check-in workflow

| Alan | Değer |
|---|---|
| **Kimlik** | CHECKIN-001 |
| **Başlık** | Check-in workflow |
| **Kategori** | Check-in |
| **Problem** | Randevu geldiğinde hazırlık adımları dağınık ekranlarda toplanıyor |
| **Önerilen çözüm** | Randevu kartından check-in; tamamlanınca Checked In durumu; medical note ve billing bağlantısı |
| **Kullanıcı değeri** | Tek giriş noktası; operasyonel hız |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Geliştirildi (P1 Dalga 4a, 2026-11-01; main + origin; main'e 2026-11-02, origin'e 2026-11-04): Bugün'den "Geldi"/randevusuz geliş diyaloğunda isteğe bağlı geliş nedeni (randevu nedeni varsayılan) + şablon/paket; satırda neden ve hazırlık etiketi; "Hazırlığı düzenle". Ağır sihirbaz yok (ADR-009 eki 2026-11-01). BE `db7f8680`, FE `4d0aa541`, `f55c35a0` |
| **Bağımlılıklar** | EXAM-001, APPT-001 |
| **Notlar** | Undo check-in / check-out yan etkileri değerlendirilmeli → [IDEA-020](../research/ideas.md#idea-020--check-in-orchestration), [PATTERN-016](../research/patterns.md#pattern-016--check-in-as-workflow-orchestrator). DaySmart sandbox observation (bölüm 3): ziyaret durumu Booked → Checked In → In Room → Visit Complete → Check Out; tam akış için [CHECKIN-005](#checkin-005--ziyaret-yaşam-döngüsü-ve-durum-geçişleri). **Canlı sandbox — Boarding:** reservation → Check In sihirbazı (billing, form, bundle, item rule, cage card, weight, medical note) — tamamlama **doğrulanmadı** → [daysmart.md](../competitors/daysmart.md#check-in-wizard) |

### CHECKIN-002 — Check-in sırasında medical note şablonu

| Alan | Değer |
|---|---|
| **Kimlik** | CHECKIN-002 |
| **Başlık** | Check-in sırasında medical note şablonu |
| **Kategori** | Check-in |
| **Problem** | Check-in ile muayene başlangıcı kopuk kalıyor |
| **Önerilen çözüm** | Check-in formunda medical note şablonu seçimi ve randevuya bağlama |
| **Kullanıcı değeri** | Muayeneye hazır başlangıç |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (P1 Dalga 4a, 2026-11-01): gelişte hazırlanan şablon muayenede "Gelişte hazırlanan: … — Uygula" şeridiyle önerilir, uygulama hekimde; geliş nedeni yeni muayenenin geliş nedenine önerilir. BE `db7f8680`, FE `b81841b4` |
| **Bağımlılıklar** | CHECKIN-001, EXAM-006 |
| **Notlar** | DaySmart gözlemi — sandbox doğrulanmadı. **Canlı sandbox — Boarding Check In:** Boarding Form template (Intake, Cage Card/Instructions, Behavior Observation vb.); Medical Note — **doğrulanmadı** → [daysmart.md](../competitors/daysmart.md#boarding-form-template). **Settings Module:** Appointment Type preset → default medical note / check-in forms — → [daysmart.md](../competitors/daysmart.md#settings-appointment-types) |

### CHECKIN-003 — Check-in sırasında bundle seçimi
| **Kategori** | Check-in |
| **Problem** | Paket uygulama check-in aşamasında atlanabiliyor |
| **Önerilen çözüm** | Check-in formunda bundle seçimi ve invoice ilişkilendirme |
| **Kullanıcı değeri** | Erken paket planlama |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (P1 Dalga 4a, 2026-11-01): paket (EXAM-007) gelişte şablonla aynı seçiciden seçilir (Vetinity'de tek varlık); gelişte uygulanmaz, stok/ücret kalemi muayenede onayla doğar. BE `db7f8680`, FE `f55c35a0` |
| **Bağımlılıklar** | CHECKIN-001, EXAM-007 |
| **Notlar** | **Canlı sandbox — Boarding Check In:** Boarding Bundle + diğer medical bundle'lar — yansıma **doğrulanmadı** → [daysmart.md](../competitors/daysmart.md#bundle-check-in-bağlamı). **Templates Module:** Bundle Items/Activities/Actions; appointment type preset bundle binding — → [daysmart.md](../competitors/daysmart.md#templates-bundles) |

### CHECKIN-004 — Check-in sırasında invoice/estimate seçimi veya oluşturma

| Alan | Değer |
|---|---|
| **Kimlik** | CHECKIN-004 |
| **Başlık** | Check-in sırasında invoice/estimate seçimi veya oluşturma |
| **Kategori** | Check-in |
| **Problem** | Billing bağlantısı check-in sonrasına kalıyor |
| **Önerilen çözüm** | Yeni veya mevcut invoice/estimate seçimi veya oluşturma |
| **Kullanıcı değeri** | Klinik-finans sürekliliği |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi, kapsam daraltıldı (P1 Dalga 4a, 2026-11-01): fatura/teklif belgesi yok (ADR-012); fiyatlı pakette "tahmini ücret" önizlemesi (kayıt değil) ve "Kaydettikten sonra ücret ekle" ile Visit'e bağlı ücret. Ayrı teklif (estimate) varlığı eklenmedi; pilotta ihtiyaç görülürse ayrı karar (ADR-009 eki). FE `f55c35a0` |
| **Bağımlılıklar** | CHECKIN-001 |
| **Notlar** | → [PATTERN-005](../research/patterns.md#pattern-005--clinical-to-financial-traceability). **Boarding Check In** New Invoice — [daysmart.md](../competitors/daysmart.md#check-in-wizard). **Clients Module:** Client-scoped Estimates — → [daysmart.md](../competitors/daysmart.md#client-billing). **Billing Module:** Estimate list/detail — → [daysmart.md](../competitors/daysmart.md#billing-estimates). **DaySmart (observed):** Check In Billing default = Create invoice — → [daysmart.md](../competitors/daysmart.md#config-observed-rows) |

### CHECKIN-005 — Ziyaret yaşam döngüsü ve durum geçişleri

| Alan | Değer |
|---|---|
| **Kimlik** | CHECKIN-005 |
| **Başlık** | Ziyaret yaşam döngüsü ve durum geçişleri |
| **Kategori** | Check-in |
| **Problem** | Ziyaret/encounter yaşam döngüsü (randevudan tamamlanmaya kadar) operasyonel durumlarıyla takip edilemiyor; yalnızca check-in adımı yeterli değil |
| **Önerilen çözüm** | Randevudan check-out'a kadar ziyaret/encounter yaşam döngüsü; durum geçişleri: Booked → Checked In → In Room → Visit Complete → Check Out; geçişte opsiyonel not |
| **Kullanıcı değeri** | Operasyonel görünürlük; ekip koordinasyonu |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (P1 Dalga 4a, 2026-11-01): rakip zinciri mevcut modele eşlendi (Booked = planlı satır, Checked In = Bekliyor, In Room = Muayenede, Visit Complete = Tamamlandı); yeni durum yok, oda verisi yok; Check Out = CHECKOUT-001 ayrı. ADR-009 eki 2026-11-01, backend `docs/VISITS_API_CONTRACT.md` §12 S5 |
| **Bağımlılıklar** | CHECKIN-001 |
| **Notlar** | Kapsam durumları: Booked, Checked In, In Room, Visit Complete, Check Out. Bu kayıt yalnızca check-in işlemini değil, randevudan tamamlanmaya kadar tüm ziyaret/encounter yaşam döngüsünü temsil eder. DaySmart sandbox observation (~28:13–35:25): Visit Complete iken ayrı Check Out başlatılabiliyor → [CHECKOUT-001](#checkout-001--ziyaret-kapanışı-ve-tahsilat-orkestrasyonu). Mevcut backlog ID'si CHECKIN-005 olarak korunur. İleride ziyaret/encounter alanı bağımsız bir ürün alanına dönüşürse kategori ve ID yapısı ayrıca değerlendirilebilir. DaySmart sandbox observation (2026-08-02 bölüm 3); SOAP ekranından durum değişimi gözlemlendi — doğrulanmadı. **Canlı sandbox — Census:** operasyon kuyruğu görünümü; satır bazlı status değişimi (gözlemlenen örnek: Not confirmed, Confirmed, Cancelled, Checked in); opsiyonel Notes — gözlemlenen seçeneklerin tam durum kümesi **doğrulanmadı** → [daysmart.md](../competitors/daysmart.md#sandbox--census-profiller-ve-operasyon-kuyruğu). **Canlı sandbox — Treatment Board:** aktif tedavi operasyon panosu — [daysmart.md](../competitors/daysmart.md#sandbox--treatment-board). **Canlı sandbox — Boarding Dashboard:** Checking In/Out/Checked In kolonları + durum legend — **doğrulanmadı** → [daysmart.md](../competitors/daysmart.md#boarding-dashboard). **Patients Module:** Patient Profile Appointments + Boarding Reservation birleşik liste; domain ayrı — [daysmart.md](../competitors/daysmart.md#appointments-patient-profile). **Clients Module:** Client Appointments/Reservations unified query — [daysmart.md](../competitors/daysmart.md#appointments--reservations). **E-Vet SMART (2026-09-24):** UI'da **Randevular** ile **Ziyaret Geçmişi** ayrı yüzeyler; randevu listesinde örnek durum `Gelmedi` — tam enum/backend modeli **doğrulanmadı** → [e-vet.md](../competitors/e-vet.md#ziyaret-geçmişi), [e-vet.md](../competitors/e-vet.md#randevular) |

### CHECKIN-006 — Hafif geliş ve bekleme akışı (Visit, randevulu/randevusuz)

| Alan | Değer |
|---|---|
| **Kimlik** | CHECKIN-006 |
| **Başlık** | Hafif geliş ve bekleme akışı (Visit, randevulu/randevusuz) |
| **Kategori** | Check-in |
| **Problem** | Ayrı geliş zamanı, randevusuz geliş ve bekleme akışı yok. Randevusuz muayene kaydı tek başına bu ihtiyacı karşılamıyor; planlı randevu ile gerçek geliş ayrı izlenmiyor |
| **Önerilen çözüm** | Ayrı Visit kaydı: hasta, klinik, geliş zamanı, sorumlu hekim, opsiyonel randevu ilişkisi. Randevusuz geliş sahte randevu olarak takvime yazılmaz. Bakım durumu sade: Bekliyor / Devam ediyor / Tamamlandı; ödeme durumu ve açık iş göstergesi bakım durumundan ayrı tutulur. Tekrar tıklama ikinci ziyaret üretmez. Yanlış geliş işareti ve durum düzeltmesi yetki ve gerekçeyle izlenir. Muayene oluşturmanın randevuyu otomatik tamamlama davranışı Visit politikasına uyarlanır |
| **Kullanıcı değeri** | Resepsiyon ve hekim aynı güncel sırayı görür; muayeneye geçişte hasta tekrar seçilmez |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | EXAM-001 (dilim 1 kabul edildi), ADR-009 |
| **Notlar** | Ana plan Aşama 2. CHECKIN-001/005 ile ilişkili; ağır check-in formu (şablon/bundle/fatura/form/kafes kartı seçimi) ilk gelişte **yok** → CHECKIN-002–004 kapsam dışı. Online randevu teknik ön koşul değildir ([APPT](#appt--online-booking-ve-randevu-talepleri)). Departman/oda yönetimi, kapsamlı triage, portal, belge/imza sonraki kapsam. Rapor etkisi ADR-009'da incelenir |

### CHECKIN-007 — Bugün yüzeyi (günlük operasyon görünümü)

| Alan | Değer |
|---|---|
| **Kimlik** | CHECKIN-007 |
| **Başlık** | Bugün yüzeyi (günlük operasyon görünümü) |
| **Kategori** | Check-in |
| **Problem** | Resepsiyon ve hekim günlük sırayı (randevular, bekleyenler, bakımı devam edenler, açık işler) tek yerde göremiyor |
| **Önerilen çözüm** | Bugün: randevular, bekleyenler, bakım devam edenler, ilgili açık işler; aktif yatış ayrıca görünür. Bakım, ödeme ve açık iş göstergeleri ayrı. Günlük aksiyon yüzeyidir, geçmişe dönük raporla karıştırılmaz. Mevcut dashboard korunur |
| **Kullanıcı değeri** | Günlük iş akışı tek ekranda; "sıra kimde" sorusu cevaplanır |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | CHECKIN-006, ADR-009 |
| **Notlar** | Ana plan Aşama 2. Rakip ilham: DaySmart Census, E-Vet Muayene Odası (operasyon iş listesi) — kopyalanmaz. Ödeme göstergesi temel finans (Aşama 3) gelene kadar yalnızca mevcut ödeme verisini yanlış sonuç üretmeden gösterir; veri yoksa göstergeyi uydurmaz |

### SEARCH-001 — Günlük hasta/sahip arama

| Alan | Değer |
|---|---|
| **Kimlik** | SEARCH-001 |
| **Başlık** | Günlük hasta/sahip arama |
| **Kategori** | Arama |
| **Problem** | Resepsiyon sahibi ve hastasını hızlı bulamıyor; Türkçe harf, ad/soyad sırası, boşluk/noktalama ve telefon biçimi farkları aramayı kaçırıyor; exact backlog kaydı yoktu |
| **Önerilen çözüm** | Sahip adı, hasta adı, telefon ve mevcut mikroçip ile toleranslı dar arama; sonuçta sahip altında hastalar anlaşılır gösterilir. Yeni sahip/hasta oluşturma akışı korunur; sahip oluşmuş, hasta kaydı başarısız olmuşsa aynı sahip üzerinden devam edilir. Arama normalizasyonu tenant/clinic erişim filtresini değiştirmez |
| **Kullanıcı değeri** | Hastayı bulma süresi kısalır; yinelenen kayıt azalır |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | — (CHECKIN-006 ile birlikte teslim edilir) |
| **Notlar** | Ana plan Aşama 2. Kabul senaryoları somutlaştırılacak: Türkçe karakter (ı/İ, ş, ğ), ad/soyad sırası, boşluk/noktalama, telefon biçimleri, mikroçip. Bütün entity'lerde gelişmiş/AI arama kapsam dışı (Aşama 8/10) |

### CHECKIN-009 — Yanlış geliş işaretini geri alma

| Alan | Değer |
|---|---|
| **Kimlik** | CHECKIN-009 |
| **Başlık** | Yanlış geliş işaretini geri alma |
| **Kategori** | Check-in |
| **Problem** | Yanlışlıkla "Yanlış geliş" işaretlenen kayıt arayüzden geri getirilemiyor; yanlış işaretlenenleri görmenin yolu yok |
| **Önerilen çözüm** | `Visits.Correct` yetkisiyle gerekçeli geri alma (audit'li); Bugün'de "Yanlış işaretlenenler" görünümü; geri alma aynı hayvan/randevu için başka aktif Visit varsa 409 verir |
| **Kullanıcı değeri** | Resepsiyon düzeltmeyi korkmadan kullanır; kayıt temiz kalır |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Düşük |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | CHECKIN-006/007 |

### CHECKIN-010 — Randevulu hasta gelmedi (no-show) işareti

| Alan | Değer |
|---|---|
| **Kimlik** | CHECKIN-010 |
| **Başlık** | Randevulu hasta gelmedi (no-show) işareti |
| **Kategori** | Check-in |
| **Problem** | `NoShow` randevu durumundan kaldırılmış; gelmeyen hastayı işaretlemenin ve raporlamanın yolu yok |
| **Önerilen çözüm** | Karar: randevuya `NoShow` sonuç durumu eklenir, tüm tüketiciler (rapor, dashboard, takvim, hatırlatma, Query DB) birlikte güncellenir ([ADR-010](../decisions/ADR-010-appointment-no-show-status.md)); elle işaretleme, otomasyon yok |
| **Kullanıcı değeri** | Gelmeyen hasta takibi ve raporlanabilir bilgi |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | CHECKIN-006/007, ADR-009 |

### CHECKIN-011 — Uzun bekleme uyarısı

| Alan | Değer |
|---|---|
| **Kimlik** | CHECKIN-011 |
| **Başlık** | Uzun bekleme uyarısı |
| **Kategori** | Check-in |
| **Problem** | Uzun bekleyen hasta sırada fark edilmiyor |
| **Önerilen çözüm** | Bugün'de bekleme süresi eşiği aşınca satır süresi renk değiştirir (örn. 30 dk uyarı, 60 dk kritik; eşik sabit, ayar sonraya) |
| **Kullanıcı değeri** | Resepsiyon bekleyeni geç bırakmaz |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Düşük |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi; tasarım gereği yalnız frontend) |
| **Bağımlılıklar** | CHECKIN-007 |

### CHECKIN-012 — Acil işareti

| Alan | Değer |
|---|---|
| **Kimlik** | CHECKIN-012 |
| **Başlık** | Acil işareti (basit öncelik bayrağı) |
| **Kategori** | Check-in |
| **Problem** | Acil hasta sırada ayrışmıyor; kapsamlı triage ADR-009'da sonraya bırakıldı |
| **Önerilen çözüm** | Visit'e `Acil` bayrağı; gelişte veya sonradan işaretlenir; Bugün'de sıranın başında ve belirgin rozetle görünür; yalnızca bayrak, triage skoru yok |
| **Kullanıcı değeri** | Acil hasta kaçmaz |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Düşük-Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | CHECKIN-006/007 |

### CHECKIN-013 — Bugün satırında hasta uyarı rozetleri

| Alan | Değer |
|---|---|
| **Kimlik** | CHECKIN-013 |
| **Başlık** | Bugün satırında hasta uyarı rozetleri (alerji, agresif, kronik) |
| **Kategori** | Check-in / Hasta bağlamı |
| **Problem** | Hekim muayeneye girmeden hastanın kritik uyarılarını görmüyor |
| **Önerilen çözüm** | Mevcut hasta uyarı/alerji verisi varsa Bugün satırında rozet; veri yoksa uydurulmaz. Önce veri kaynağı doğrulanır |
| **Kullanıcı değeri** | Klinik güvenlik |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (2026-11-09; main'de FE `74feaf82`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde)): Bugün tablo ve kartında hasta kartıyla aynı paylaşılan uyarı rozeti bileşeni; dar sütunda ve telefonda sarar, uyarı notu satırda görünür (tabloda tek satır, kartta 2 satır, tam metin ipucunda); renk tek başına anlam taşımaz (ikon, metin, aria-label). Tarayıcıda masaüstü, telefon ve koyu temada görüldü |
| **Bağımlılıklar** | CHECKIN-007 |

### CHECKIN-014 — Hekim için "Benim hastalarım" filtresi

| Alan | Değer |
|---|---|
| **Kimlik** | CHECKIN-014 |
| **Başlık** | Hekim için "Benim hastalarım" filtresi |
| **Kategori** | Check-in |
| **Problem** | Hekim Bugün'de yalnızca kendine atanmış satırları kolay göremiyor |
| **Önerilen çözüm** | Bugün sorgusuna sorumlu hekim filtresi; hekim rolü için varsayılan "Benim hastalarım", tümünü göster seçeneği |
| **Kullanıcı değeri** | Hekim kendi sırasına odaklanır |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Düşük |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | CHECKIN-007, hekim seçimi |

### CHECKIN-008 — Randevusuz gelişte hızlı müşteri ve hasta kaydı

| Alan | Değer |
|---|---|
| **Kimlik** | CHECKIN-008 |
| **Başlık** | Randevusuz gelişte hızlı müşteri ve hasta kaydı |
| **Kategori** | Check-in |
| **Problem** | Randevusuz gelen yeni hasta kayıtlı değilse resepsiyon geliş diyaloğunda ilerleyemiyor; müşteri ve hasta için ayrı ekranlara gitmek gerekiyor |
| **Önerilen çözüm** | Geliş diyaloğunda arama sonuç vermezse satır içi mini form: sahip adı soyadı, telefon (zorunlu), hayvan adı, tür, opsiyonel mikroçip. Müşteri + hasta backend'de tek işlemle (transaction) oluşturulur; ardından idempotent geliş kaydı açılır. Aynı telefonla müşteri varsa uyarı ve mevcut müşteriyi seçme. Kayıtlı sahibe yeni hayvan: mevcut hasta oluşturma ucu |
| **Kullanıcı değeri** | Yeni hasta kabulü tek akışta; resepsiyon ekran değiştirmez; yinelenen kayıt azalır |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | CHECKIN-006, SEARCH-001 |
| **Notlar** | Yarım kayıt (müşteri var, hasta yok) oluşmamalı. Yeni uç Clients.Create ve Pets.Create yetkilerini ister; yetkisi olmayana bağlantı görünmez. Query DB projeksiyon/outbox davranışı mevcut müşteri ve hasta oluşturma ile aynı olmalı. **Karar (2026-10-10):** yinelenen kural mevcut hâliyle kalır (aynı ad + aynı telefon → 409; yalnızca telefon aynıysa serbest, aile bireyleri paylaşabilir); telefon aramada mevcut müşteriyi gösterir. Telefon görünümü mevcut `+90 5XX …` biçimi |

---

## FIN — Temel ücret, tahsilat ve bakiye

> Ana plan Aşama 3 ([bölüm 8](../roadmap/Vetinity_Uctan_Uca_Yol_Haritasi_ve_Urun_Kararlari.md)); karar taslağı [ADR-012](../decisions/ADR-012-basic-charges-payments-balance.md). Gelişmiş kredi/mahsup, kasa mutabakatı, belge paketi, kapsamlı muhasebe ve resmi e-belge kapsam dışıdır ([CHECKOUT-001](#checkout-001--ziyaret-kapanışı-ve-tahsilat-orkestrasyonu), [INT-005](#int-005--e-fatura--e-smm), [INT-006](#int-006--pos-ve-online-ödeme)).

### FIN-001 — Ücret (borç) kaydı ve manuel ücret satırı

| Alan | Değer |
|---|---|
| **Kimlik** | FIN-001 |
| **Başlık** | Ücret kaydı ve manuel ücret satırı |
| **Kategori** | Finans |
| **Problem** | Payment tahsil edilen tutarı kaydediyor; muayene/ziyaret sonrası ücret (borç) oluşturan kaynak yok, bu yüzden "ne kadar borçlu" bilinemiyor |
| **Önerilen çözüm** | Hasta/ziyaret veya klinik işlemle bağlı ücret: açıklama, miktar, tutar, para birimi; ilk dilimde manuel satır. Hizmet kataloğu ön koşul değil |
| **Kullanıcı değeri** | Muayeneden ücrete bağlamı kaybetmeden geçiş |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Orta-Yüksek |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | CHECKIN-006, ADR-012 |

### FIN-002 — Tahsilat–ücret ilişkilendirme ve bakiye

| Alan | Değer |
|---|---|
| **Kimlik** | FIN-002 |
| **Başlık** | Tahsilat–ücret ilişkilendirme ve bakiye |
| **Kategori** | Finans |
| **Problem** | Toplam tahsilat müşterinin kalan borcunu vermiyor; hangi ödemenin hangi ücreti kapattığı belli değil |
| **Önerilen çözüm** | Açık ilişki (hangi tahsilat hangi ücreti karşılar, aynı para iki borcu kapatamaz); sahip bazında klinik kapsamlı bakiye: ücret, ödeme, açık kalan; kısmi ödeme ve sonraki tahsilatta kapanış; çift istek/iki kullanıcı aynı ödemeyi iki kez saymaz |
| **Kullanıcı değeri** | "Kalan borç" sorusu tek yerde cevaplanır |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | FIN-001, ADR-012 |

### FIN-003 — Ücret ve tahsilat düzeltme

| Alan | Değer |
|---|---|
| **Kimlik** | FIN-003 |
| **Başlık** | Ücret/tahsilat düzeltme, iptal ve iade kuralları |
| **Kategori** | Finans |
| **Problem** | Yanlış girilen ücret veya ödeme düzeltilemez; geçmiş işlemin izi korunmalı |
| **Önerilen çözüm** | Tutar değiştirme, iptal ve iade; yetki + zorunlu gerekçe + audit; geçmiş işlem silinmez (iptal/ters kayıt) |
| **Kullanıcı değeri** | Denetlenebilir kasa; güvenli düzeltme |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Orta-Yüksek |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | FIN-001, FIN-002 |

### FIN-004 — Bugün ve muayeneden ücret/ödeme akışı (arayüz)

| Alan | Değer |
|---|---|
| **Kimlik** | FIN-004 |
| **Başlık** | Bugün ve muayeneden ücret ekleme ve ödeme alma |
| **Kategori** | Finans |
| **Problem** | Bugün satırındaki "Ödeme kaydı yok" rozeti bilgi veriyor ama ödemeye geçilemiyor |
| **Önerilen çözüm** | Muayene sonu ve Bugün satırında "Ücret ekle / Ödeme al" kısayolu; satırda ücret, ödenen, kalan görünümü; bakım durumu (Tamamlandı) borcu kapatmaz |
| **Kullanıcı değeri** | Hasta çıkarken tek akışta tahsilat |
| **Öncelik** | P0 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24): Bugün satırı menüsünde ve muayene detayında "Ücret ekle" (müşteri/hasta/geliş/muayene ön ayarlı), ödeme al mevcut; tarayıcıda elle denenmedi |
| **Bağımlılıklar** | FIN-001, FIN-002, CHECKIN-007 |

### FIN-005 — Müşteri kredisi ve mahsup (fazla ödeme)

| Alan | Değer |
|---|---|
| **Kimlik** | FIN-005 |
| **Başlık** | Müşteri kredisi ve mahsup |
| **Kategori** | Finans |
| **Problem** | İlk sürümde borçtan fazla tahsilat reddedilir (para üstü); müşteri peşin bakiye/kredi bırakamaz, sonraki ücrete mahsup edilemez |
| **Önerilen çözüm** | Avans, depozito ve önceden ödeme dahil müşteri kredisi **ayrı bir Kredi kaydı** (müşteri, sebep, tutar, kalan bakiye) olarak tutulur; sonraki ücretlere kısmen mahsup edilir; kredi iade/iptal kuralları, kasa etkisi netleştirilir. Ödeme her zaman ücrete bağlı kalır (ADR-012 madde 6). DaySmart Credit kaydı gözlemi ([daysmart.md](../competitors/daysmart.md#billing-credits), sandbox gözlemi, doğrulanmadı) |
| **Kullanıcı değeri** | Peşin ödeme/avans ve fazla ödeme senaryoları |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Geliştirildi (P1 Dalga 4b, 2026-11-01; main + origin; main'e 2026-11-02, origin'e 2026-11-04): fazla ödeme ve avans kredi olur (`Payment.Settle`), FIFO mahsup ücretin tahsis sayacını kullanır, gerekçeli geri alma ve tam iade (gün sonu dökümünde "Kredi iadesi"), kredisi kullanılmış ödeme iptal edilemez. Sözleşme backend `docs/CLIENT_CREDIT_API_CONTRACT.md`; migration `AddClientCredits` (canlı sürüm bu şemayı kullanıyor; canlı DB'ye bakılmadı). Açık soru: açık ücreti olan müşteriye ücrete bağlanmadan avans (ekran şu an yalnız açık ücret yokken sunuyor) |
| **Bağımlılıklar** | FIN-001, FIN-002, FIN-003 |

### FIN-006 — Çoklu para birimi

| Alan | Değer |
|---|---|
| **Kimlik** | FIN-006 |
| **Başlık** | Çoklu para birimi |
| **Kategori** | Finans |
| **Problem** | İlk sürüm yalnızca TRY |
| **Önerilen çözüm** | Her ücret/ödeme kendi para biriminde; farklı para birimleri tek toplamda karıştırılmaz; kur dönüşümü otomatik varsayılmaz |
| **Kullanıcı değeri** | Döviz kullanan klinikler |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta-Yüksek |
| **Durum** | Ertelendi (ADR-012) |
| **Bağımlılıklar** | FIN-001, FIN-002 |

### FIN-007 — Eski ödemelerin bağlanması ve açılış bakiyesi

| Alan | Değer |
|---|---|
| **Kimlik** | FIN-007 |
| **Başlık** | Eski ödemelerin ücretlere bağlanması ve açılış bakiyesi |
| **Kategori** | Finans |
| **Problem** | Ücret öncesi girilmiş ödemeler "bağlanmamış" kalır; müşteri açılış borcu/alacağı girilemez |
| **Önerilen çözüm** | Bağlanmamış ödemelerin sonradan ücretlere bağlanması; yetkili ve gerekçeli açılış bakiyesi kaydı; hayali borç türetilmez |
| **Kullanıcı değeri** | Mevcut müşteri verisiyle geçiş |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Ertelendi (ADR-012; canlıya geçişten önce yeniden değerlendirilir). **2026-11-10:** içe aktarmada açılış bakiyesi (devir ücreti) TIER-024 / ADR-048 ile gelir; elle açılış bakiyesi kaydı ve eski ödeme bağlama hâlâ ertelendi |
| **Bağımlılıklar** | FIN-002 |

### FIN-008 — Hizmet kataloğu

| Alan | Değer |
|---|---|
| **Kimlik** | FIN-008 |
| **Başlık** | Hizmet kataloğu ve fiyat listesi |
| **Kategori** | Finans |
| **Problem** | İlk dilimde ücret manuel satırdır; her seferinde açıklama ve tutar elle girilir |
| **Önerilen çözüm** | Klinik hizmet/ürün kataloğu ve varsayılan fiyatlar; ücret satırı katalogdan seçilir, tutar düzenlenebilir; stok `Product.UnitPrice` ile ilişki ayrıca değerlendirilir |
| **Kullanıcı değeri** | Hızlı ve tutarlı ücretlendirme |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta-Yüksek |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | FIN-001 |

### FIN-009 — Düzeltme yetkisinin kontrollü gevşetilmesi

| Alan | Değer |
|---|---|
| **Kimlik** | FIN-009 |
| **Başlık** | Düzeltme yetkisinin kontrollü gevşetilmesi |
| **Kategori** | Finans |
| **Problem** | İlk sürümde yalnızca yönetici düzeyi düzeltir; küçük klinikte resepsiyon aynı gün kendi hatasını düzeltmek isteyebilir |
| **Önerilen çözüm** | Örn. kullanıcının kendi girdiği ve aynı gün içindeki kaydı gerekçeyle düzeltmesi; sınırlar ve audit netleştirilir |
| **Kullanıcı değeri** | Operasyon hızı, kasa güvenliğinden ödün vermeden |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Düşük-Orta |
| **Durum** | Ertelendi (ADR-012) |
| **Bağımlılıklar** | FIN-003 |

### FIN-010 — Gider kaydı (muhasebe eşik analizi M1)

| Alan | Değer |
|---|---|
| **Kimlik** | FIN-010 |
| **Başlık** | Gider kaydı |
| **Kategori** | Finans |
| **Problem** | Gider yalnız nakit kasa çıkışı olarak giriliyordu; kira, maaş, fatura gibi bankadan ya da kartla ödenen gider girilemiyordu |
| **Önerilen çözüm** | Ayrı gider kaydı: gün, tür (kasa ile aynı gelir/gider türü listesi), tutar, ödeme yöntemi (nakit, kart, havale), açıklama, belge no, isteğe bağlı belge eki. Nakit gider aynı işlemde kasadan çıkış yazar. Düzeltme gerekçeli iptal, silme yok. Muhasebe › Giderler sekmesi |
| **Kullanıcı değeri** | Klinik giderini tek yerde tutar; gelir-gider raporunun (FIN-011) kaynağı |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (2026-12-03), dal `feature/gider-kaydi` (BE ve panel), main'e birleşmedi, origin'e gönderilmedi. Migration `AddExpenses` yalnız yerel test DB'lerinde. Her pakette açık (koordinatör kararı); Ana kasa dışı kasa seçimi Profesyonel'de. Yeni izinler `Expenses.Read`/`Create`/`Void` (Admin, Owner, ClinicAdmin). Bağlı kasa çıkışı kasadan iptal edilmez, gider iptaliyle birlikte iptal edilir. Varsayılan türlere Kira, Maaş, Elektrik/su/doğalgaz, İnternet ve telefon, Malzeme ve ilaç alımı, Vergi ve SGK eklendi; tek kaynak `CashMovementCategory.DefaultNames`: kiracı açılışı (kayıt, platform yönetimi), DbMigrator `seed` adımı (türü olmayan kiracı) ve tanıtım tohumu; migration yalnız türü olan kiracılara yeni adları bir kez ekler. Tür ekleme/düzenleme gider kaydının parçası, her pakette (`CashRegisters.Manage` ya da `Expenses.Create`). Tanıtım kliniğine örnek giderler (kira, maaş, malzeme). Muhasebe › Giderler sekmesi menü dalı (`feature/muhasebe-menu-adi`) üstüne eklendi. Panel sahte API ile ekran görüntüsünde görüldü; gerçek backend ile tarayıcıda denenmedi |
| **Bağımlılıklar** | TIER-008 (kasa ve gelir/gider türü) |
| **Notlar** | Sözleşme backend `docs/EXPENSES_API_CONTRACT.md`. Kaynak `roadmap/MUHASEBE-ESIK-ANALIZI-2026-12.md` (dal `docs/muhasebe-esik-analizi`) M1. Gider türü ekleme ve düzenleme her pakette (koordinatör kararı, 2026-12-03); kasa tanımı Profesyonel'de kalır. Sonraki işler: tedarikçi (M5), tekrarlayan gider (M11) |

### FIN-011 — Gelir-gider raporu (muhasebe eşik analizi M2)

| Alan | Değer |
|---|---|
| **Kimlik** | FIN-011 |
| **Başlık** | Gelir-gider raporu |
| **Kategori** | Finans |
| **Problem** | Tahsilat ve ciro raporlanıyordu, gider raporlanmıyordu |
| **Önerilen çözüm** | Dönem raporu: tahsilat − gider = net; türe ve ödeme yöntemine göre gider; önceki dönemle karşılaştırma; Excel ve PDF. İşletme performansında bölüm, Raporlar'da para kartları arasında kart |
| **Kullanıcı değeri** | Klinik sahibi ayın ne kadar kazandırdığını tek ekranda görür |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Düşük-Orta |
| **Durum** | Geliştirildi (2026-12-03), dal `feature/gider-kaydi`, main'e birleşmedi, origin'e gönderilmedi. Tek hesap yeri `IncomeExpenseLoader` (rapor, dışa aktarma, performans bölümü). Tahsilat kasa özetinin net tutarı; tahsilatı görme yetkisi yoksa tahsilat ve net boş. Gidere bağlı olmayan kasa çıkışı (bankaya yatırma) gider sayılmaz. Raporlar › Muhasebe'de "Gelir-gider" kartı (Tahsilat hareketleri'nin yanında); sayfa `/panel/reports/income-expense` |
| **Bağımlılıklar** | FIN-010 |
| **Notlar** | Yönetim raporudur, resmî kâr-zarar değildir (M12). Sözleşme backend `docs/EXPENSES_API_CONTRACT.md` §5, `docs/PERFORMANCE_SUMMARY_API_CONTRACT.md` |

### FIN-012 — Banka ve POS hesapları (muhasebe eşik analizi M3)

| Alan | Değer |
|---|---|
| **Kimlik** | FIN-012 |
| **Başlık** | Banka ve POS hesapları |
| **Kategori** | Finans |
| **Problem** | Kart ve havale tahsilatı hiçbir hesaba yazılmıyordu (`Payment.CashRegisterId` yalnız nakitte); bankadaki ve POS'taki para izlenemiyordu |
| **Önerilen çözüm** | Kasa listesine "Banka hesabı" ve "POS hesabı" türleri. Nakit kasaya, kart POS'a, havale bankaya yazılır (tahsilat, satış, vizit ödemesi, kredi iadesi, gider). Klinikte türün tek varsayılan hesabı; formda hesap seçilebilir, seçilmezse varsayılan. Bankaya yatırma (POS'tan ya da kasadan) hesaplar arası aktarımdır. Sayım yalnız nakit kasada |
| **Kullanıcı değeri** | Klinik banka ve POS bakiyesini kasa gibi izler; kart/havale gideri ilgili hesaptan düşer |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (2026-12-03), dal `feature/banka-pos-hesaplari` (BE ve panel), main'e birleşmedi, origin'e gönderilmedi. Migration `AddBankAndPosAccounts` (`Kind` varsayılan 1 = nakit, `IsDefault`, tür başına tek varsayılan için filtreli tekil dizin, iki CHECK) hiçbir veritabanına uygulanmadı. Banka/POS ve hesap seçimi Profesyonel+ (`CashManagement`); Temel'de kart/havale hesapsız kalır. Türün ilk hesabı kendiliğinden varsayılan; pasife alınan hesap varsayılanlıktan çıkar. Eski kart/havale kayıtları geriye dönük hesaba bağlanmadı. Panel sahte API ile ekran görüntüsünde görüldü; gerçek backend ile tarayıcıda denenmedi |
| **Bağımlılıklar** | TIER-008 (kasa), FIN-010 (gider) |
| **Notlar** | Sözleşme backend `docs/CASH_REGISTERS_API_CONTRACT.md` (M3 bölümleri), `docs/EXPENSES_API_CONTRACT.md`, `docs/CASH_COUNT_API_CONTRACT.md`. Kaynak `roadmap/MUHASEBE-ESIK-ANALIZI-2026-12.md` (dal `docs/muhasebe-esik-analizi`) M3. Bilinen sınır: ödeme düzenlemede yöntem değişirse hesap bağı kalkar, varsayılan yeniden atanmaz (iptal + yeni ödeme). Tanıtım kliniğine banka/POS hesabı tohumlanmadı |

### FIN-013 — Müşteri hesap ekstresi (muhasebe eşik analizi M4)

| Alan | Değer |
|---|---|
| **Kimlik** | FIN-013 |
| **Başlık** | Müşteri hesap ekstresi |
| **Kategori** | Finans |
| **Problem** | Müşterinin hesap geçmişi tek belgede görülemiyordu; açık bakiye vardı ama dönem, açılış bakiyesi ve yürüyen bakiye yoktu; müşteriye ekstre gönderilemiyordu |
| **Önerilen çözüm** | Müşteri kartından "Hesap ekstresi" sayfası: tarih aralığı (Bu ay, Geçen ay, Bu yıl, Tüm hareketler, Özel), açılış bakiyesi (başlangıçtan önceki bakiye), ücret, tahsilat, kredi (devir alacağı) ve iade satırları, yürüyen bakiye, dönem toplamı. PDF indirme, PDF ekli e-posta (outbox'a dosya eki), WhatsApp'ta tek tık bakiye özeti (PDF eki yok). Eski programdan aktarılan hareketler bakiyeye katılmaz, ayrı bilgi notu |
| **Kullanıcı değeri** | Klinik müşteriye "neden bu kadar borcum var" sorusunu tek belgeyle yanıtlar; ekstre e-postayla ya da WhatsApp'tan gider |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (2026-12-04), dal `feature/musteri-ekstresi` (BE ve panel), main'e birleşmedi, origin'e gönderilmedi. Migration yok, yeni izin yok (`Charges.Read` + `Payments.Read` birlikte), her pakette açık. Panel sahte API ile ekran görüntüsünde görüldü; gerçek backend ile tarayıcıda denenmedi |
| **Bağımlılıklar** | FIN-005 (müşteri kredisi), ADR-048 (devir bakiyesi ve eski program hareketleri), REPORT-007 (PDF yazı tipi) |
| **Notlar** | Sözleşme backend `docs/CLIENT_STATEMENT_API_CONTRACT.md`, `docs/PORTAL_API_CONTRACT.md` §13.2 (`BalanceSummary`). Kaynak `roadmap/MUHASEBE-ESIK-ANALIZI-2026-12.md` (dal `docs/muhasebe-esik-analizi`) M4. Kurallar: iptal edilen ücret ve ödeme girmez; krediden mahsup satır üretmez; tahsilat satırı alınan paradır; yalnız TRY; dönem sonu bakiyesi (bugüne kadar) bakiye ucuyla eşittir. Dönemde 5.000'den fazla satır varsa aralık daraltılır. E-posta ve WhatsApp işlemsel iletidir, hatırlatma tercihine bakılmaz |

### FIN-014 — Muhasebeci dönem dökümü (muhasebe eşik analizi M6)

| Alan | Değer |
|---|---|
| **Kimlik** | FIN-014 |
| **Başlık** | Muhasebeci dönem dökümü |
| **Kategori** | Finans |
| **Problem** | Klinik ay sonunda mali müşavire e-belge, tahsilat, gider ve kasa bilgisini ayrı ayrı raporlardan toplayıp gönderiyordu |
| **Önerilen çözüm** | Raporlar › Muhasebe › "Muhasebeci dökümü": dönem seçilir (varsayılan geçen ay), tek Excel inir. Sayfalar: Özet, e-Belgeler, Tahsilatlar, Giderler, Kasa ve Banka. Resmî defter (yevmiye, mizan) değildir; dosyanın başında bu not yazar |
| **Kullanıcı değeri** | Ay sonu muhasebeci teslimi tek tıkla; muhasebeci matrah/KDV, tahsilat ve gideri tek dosyada görür |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Düşük-Orta |
| **Durum** | Geliştirildi (2026-12-07), dal `feature/muhasebeci-dokumu` (BE ve panel), main'e birleşmedi, origin'e gönderilmedi. Migration yok, yeni izin yok, her pakette açık. Panel sahte API ile ekran görüntüsünde görüldü; gerçek backend ile tarayıcıda denenmedi; Excel gerçek Excel/LibreOffice'te açılmadı |
| **Bağımlılıklar** | FIN-010 (gider), FIN-011 (gelir-gider), FIN-012 (banka ve POS hesapları), ADR-036 (e-belge) |
| **Notlar** | Sözleşme backend `docs/ACCOUNTANT_PACKAGE_API_CONTRACT.md`. Kaynak `roadmap/MUHASEBE-ESIK-ANALIZI-2026-12.md` (dal `docs/muhasebe-esik-analizi`) M6. Kararlar (rakip pratiğinden türetildi, 2026-12-07): uç `Expenses.Read` (sahip, klinik yöneticisi); tek klinik, en çok 366 gün; her bölüm kendi okuma iznine bağlı, izni olmayan bölümün sayfası yazılmaz ve Özet'te "Yetkiniz olmadığı için dökümde yok" yazar. e-Belge dönemi kesilme zamanına göre; iptal edilen ve alıcının reddettiği belge listede durumuyla görünür, toplama girmez; test ortamı belgesi alınmaz; VKN/TCKN panelle aynı maskeli; matrah ve KDV oran bazında, e-SMM stopajı ayrı. Tahsilatlar işaretli (iptal ve kredi iadesi eksi), ödeme yöntemine göre net. İptal edilen gider yazılmaz. Kasa ve Banka sayfası kasa hareketleri raporunun satırlarıyla aynı; Özet'te hesap başına devreden, net tahsilat, (hareket varsa) giriş/çıkış/aktarım, dönem sonu. JSON önizleme ve denetim kaydı yok. Ortak Excel yazıcısı çok sayfalı çalışma kitabını ve bilgi satırlarını destekler (`RegisterXlsxWriter.AddSheet`) |

### FIN-015 — Borca vade ve hatırlatma (muhasebe eşik analizi M7)

| Alan | Değer |
|---|---|
| **Kimlik** | FIN-015 |
| **Başlık** | Borca vade ve vadesi geçen borçlar |
| **Kategori** | Finans |
| **Problem** | Klinik "ay sonunda öderim" diyen müşterinin borcuna vade yazamıyordu; borç hatırlatıcısı vadeye bakmadan ücretten N gün sonra gidiyordu; vadesi geçenler ayrı listelenemiyordu |
| **Önerilen çözüm** | Ücrete isteğe bağlı ödeme vadesi (yeni ücrette alan; ücret listesinde ve müşteri kartında "Vade" ile var olan açık ücretlere toplu verilir/kaldırılır). Raporlar › Muhasebe › "Vadesi geçen borçlar": müşteri, telefon, vadesi geçen tutar, ücret sayısı, en eski vade, gecikme günü; en az gecikme ve arama filtresi; CSV/Excel/PDF. Müşteri kartında "Açık borç" altında vadesi geçen tutar ve gün; ücret listesinde vade etiketi; ekstrede ve ekstre PDF'inde ücret satırında vade. Borç hatırlatıcısı vadeli ücrette vadeden sonraki gün gider ve vadeyi yazar; vadesiz ücret eski N gün kuralıyla devam eder |
| **Kullanıcı değeri** | Veresiye takibi: kime ne zaman ödeme sözü verildiği ve kimin geciktiği tek listede; hatırlatma doğru günde gider |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (2026-12-08), dal `feature/borc-vade` (BE ve panel), main'e birleşmedi, origin'e gönderilmedi. Migration `20261207222230_AddChargeDueDate` (yalnız ekleyici, `Charges.DueDate date NULL` + filtreli indeks); canlıya uygulanmadı. Yeni izin yok, her pakette açık. Panel sahte API ile ekran görüntüsünde görüldü; gerçek backend ile tarayıcıda denenmedi |
| **Bağımlılıklar** | FIN-013 (müşteri hesap ekstresi), otomatik hatırlatma kuralları (Debt), borç raporu (`OUTSTANDING_BALANCE_REPORT_API_CONTRACT.md`) |
| **Notlar** | Sözleşme backend `docs/CHARGE_DUE_DATE_API_CONTRACT.md`. Kaynak `roadmap/MUHASEBE-ESIK-ANALIZI-2026-12.md` (dal `docs/muhasebe-esik-analizi`) M7. Kararlar (rakip pratiğinden türetildi, 2026-12-08): K1 vade ücret düzeyinde, yalnız tarih; müşteri varsayılan vadesi yok. K2 bugün ≤ vade ≤ bugün+365; kaldırma serbest; ödenmiş ya da iptal ücrete vade verilmez (409). K3 vadesi geçmiş = vade < bugün (İstanbul) ve kalan > 0; vade günü gecikme sayılmaz. K4 vade vermek `Charges.Create` ister, denetim kaydı `Charge.SetDueDate`; tek istekte tek müşterinin en çok 100 ücreti, atomik. K5 vadeli ücret vadeden sonraki gün hatırlatma adayı olur, N yalnız vadesiz ücrete uygulanır. K6 iletide vade yazar, tutar yazmaz. K7 liste müşteri bazında. Bilinen sınırlar: vade uzatılırsa aynı ücrete ikinci ileti gitmez (tekilleştirme ücret başına); vadesiz ücretler bu listede yok (Borç raporunda); demo verisinde vadeli ücret yok |

### FIN-016 — Tedarikçi cari (muhasebe eşik analizi M5)

| Alan | Değer |
|---|---|
| **Kimlik** | FIN-016 |
| **Başlık** | Tedarikçi cari |
| **Kategori** | Finans |
| **Problem** | Tedarikçi kavramı yoktu (mal kabulde serbest metin ad); ecza deposuna ya da firmaya ne kadar borçlu olunduğu, hangi alışın vadesinin geçtiği izlenemiyordu |
| **Önerilen çözüm** | Muhasebe › "Tedarikçiler": tedarikçi kartı (ad, VKN/TCKN, telefon, e-posta, adres, not, aktif/pasif). Borç iki yoldan yazılır: mal kabulde tedarikçi seçilir (tutar varsayılanı maliyet toplamı, isteğe bağlı vade) ya da kartta "Alış ekle" (gün, vade, tutar, belge no). Ödeme tedarikçi seçilmiş giderdir (kasa/banka/POS çıkışı gider kuralıyla), kısmi ödeme serbest. Kartta bakiye, vadesi geçen tutar, en yakın vade ve dönemli ekstre (PDF/Excel). Raporlar › Muhasebe › "Tedarikçi borçları" (yalnız vadesi geçenler filtresi, CSV/Excel/PDF). Muhasebeci dökümünde "Tedarikçiler" sayfası |
| **Kullanıcı değeri** | Klinik depoya borcunu ve vadesini tek yerde görür; ödeme gider olarak gelir-gider raporuna zaten girer |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (2026-12-08), dal `feature/tedarikci-cari` (BE ve panel), main'e birleşmedi, origin'e gönderilmedi. Migration `20261208185130_AddSuppliers` (yalnız ekleyici: `Suppliers`, `SupplierBills`, `Expenses.SupplierId`); hiçbir paylaşılan veritabanına uygulanmadı. Yeni izin yok (gider izinleri), her pakette açık. Panel sahte API ile ekran görüntüsünde görüldü; gerçek backend ile tarayıcıda denenmedi |
| **Bağımlılıklar** | FIN-010 (gider), FIN-012 (banka ve POS hesapları), FIN-014 (muhasebeci dökümü), mal kabul (`GOODS_RECEIPT_API_CONTRACT.md`) |
| **Notlar** | Sözleşme backend `docs/SUPPLIERS_API_CONTRACT.md`, `docs/EXPENSES_API_CONTRACT.md`, `docs/GOODS_RECEIPT_API_CONTRACT.md`, `docs/ACCOUNTANT_PACKAGE_API_CONTRACT.md`. Kaynak `roadmap/MUHASEBE-ESIK-ANALIZI-2026-12.md` (dal `docs/muhasebe-esik-analizi`) M5. Kararlar (rakip pratiğinden türetildi, 2026-12-08): tek hesap yeri `SupplierLedger`; tedarikçi kiracı genelinde, alış tek klinikte; izinler okuma `Expenses.Read`, kart/alış/ödeme `Expenses.Create`, alış iptali `Expenses.Void`; mal kabulde borç `Expenses.Create` ister (yoksa 403, stok da yazılmaz); borçtan fazla ödeme yazılmaz (409, ADR-012 ile tutarlı), avans ve iade alışı sonraki dilim; ödeme alışa bağlanmaz, en eski alıştan kapatır; vadesi geçmiş = vade < bugün (İstanbul); ödemeyle kapanmış alış iptal edilmez (önce gider iptali); pasif tedarikçiye alış ve ödeme yazılmaz; muhasebeci dökümünde VKN/TCKN maskeli; yalnız TRY. Panelde ödeme penceresi tutarı bakiye, türü "Malzeme ve ilaç alımı" önerir. Bilinen sınırlar: mal kabuldeki eski serbest metin tedarikçi adları karta bağlanmadı; demo verisinde tedarikçi yok |

---

## CHECKOUT — Ziyaret kapanışı ve tahsilat

### CHECKOUT-001 — Ziyaret kapanışı ve tahsilat orkestrasyonu

| Alan | Değer |
|---|---|
| **Kimlik** | CHECKOUT-001 |
| **Başlık** | Ziyaret kapanışı ve tahsilat orkestrasyonu |
| **Kategori** | Checkout |
| **Problem** | Ziyaret kapanışında tahsilat, belge üretimi, teslim ve operasyonel durum kopuk ekranlarda toplanıyor |
| **Önerilen çözüm** | Ziyaret/encounter üzerinden checkout; açık fatura seçimi, tahsilat tutarı, ödeme yöntemi, kredi/mahsup, fazla tahsilat sonucu, checkout tarihi/kullanıcı, ziyaret durumu kapanışı, belge üretimi ve teslim tercihi, reminder görünürlüğü, audit izi |
| **Kullanıcı değeri** | Tek operasyonel kapanış; resepsiyon hızı; izlenebilirlik |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Canlıda (2026-11-20 API 20:27 BE `6931231a`, panel 20:28 `209307f8`; [sürüm notu](../release-notes/2026-11-20-hesabi-kapat-asi-saati.md); gerçek tahsilatla canlıda denenmedi). Önceki durum: Araştırıldı (2026-11-09, [not](../research/p2-arastirma-2026-11-09.md)): tek "Hesabı kapat" paneli (backend özet okuma ucu + mevcut yazma uçları, parçalı tahsilat, borçla kapatma, bilgi fişi "fatura değildir" ibaresiyle); yeni bakım durumu yok. Orta-büyük, ~5 dilim. Kararlar (kullanıcı "sırayla yap", öneriyle, 2026-11-09): kapanış zamanı ve kapatan kişi ilk sürümde gelişe kalıcı yazılmaz; başka gelişlerden kalan borç varsayılan seçili gelmez, yalnız gösterilir. Tasarım taslağı hazır (Fable, FE dal `taslak/hesabi-kapat`, main'e alınmaz) ve kullanıcı onayladı (2026-11-09, "tüm önerilerin okey"): yan panel; kalemler açılışta hepsi seçili; ücretsiz sayımda kısa gerekçe zorunlu; ana düğme metni duruma göre değişir; fişte kısa evde bakım özeti. Kodlamaya hazır |
| **Bağımlılıklar** | CHECKIN-005, RECORD-001 |
| **Notlar** | DaySmart sandbox observation (~28:13–35:25). Belge paketi → [IDEA-018](../research/ideas.md#idea-018--consent-and-document-signature-workflow), [PATTERN-024](../research/patterns.md#pattern-024--event-to-document-package), [PORTAL-005](#portal-005--dijital-onam-ve-imza). **Clients Module:** customer-scoped billing — → [daysmart.md](../competitors/daysmart.md#client-billing). **Billing Module:** — → [daysmart.md](../competitors/daysmart.md#sandbox--billing--financial-operations). **Reports Module:** AR Reconciliation (reopened invoice warning), Accounts Receivable, EOD/Cash Reconciliation, Collections by Type — → [daysmart.md](../competitors/daysmart.md#reports-billing), [daysmart.md](../competitors/daysmart.md#reports-ar-reconciliation). **Kapsam dışı:** POS, e-belge → [INT-005](#int-005--e-fatura--e-smm), [INT-006](#int-006--pos-ve-online-ödeme). → [IDEA-027](../research/ideas.md#idea-027--checkout-as-visit-completion-orchestrator). **E-Vet SMART:** Yeni Ziyaret > Satış **Kaydet / Öde** — UI kopyalanmaz — → [e-vet.md](../competitors/e-vet.md#yeni-ziyaret). Global **Doğrudan Satış** **Kaydet / Öde** → Fatura Ödemesi; split tender (ör. Nakit + Kredi Kartı); linked payment blocks Direct Sale deletion; related payment removed → same sale record deletable (UI/product — FK/cascade **iddia edilmez**) — → [e-vet.md](../competitors/e-vet.md#ödeme-bağımlılığı-ve-silme-canlı-test) |

---

## RECORD — Klinik kayıt yaşam döngüsü

### RECORD-001 — Record–finans bağlantısı görünürlüğü

| Alan | Değer |
|---|---|
| **Kimlik** | RECORD-001 |
| **Başlık** | Record–finans bağlantısı görünürlüğü |
| **Kategori** | Record |
| **Problem** | Klinik kaydın hangi fatura satırına bağlandığı görünmez |
| **Önerilen çözüm** | Record satırında fiyat ve bağlı invoice görünürlüğü |
| **Kullanıcı değeri** | Eksik ücret kontrolü; denetlenebilirlik |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): uygulama satırında ücret durumu (Charges.Read ile), pakete dahil durumu |
| **Bağımlılıklar** | EXAM-001 |
| **Notlar** | → [IDEA-007](../research/ideas.md#idea-007--clinical-to-financial-traceability), [PATTERN-005](../research/patterns.md#pattern-005--clinical-to-financial-traceability). **Patients Module:** History Invoice + Reference. **Clients Module:** customer-scoped invoice list — → [daysmart.md](../competitors/daysmart.md#client-billing). **Inventory Module:** Item Transactions — → [daysmart.md](../competitors/daysmart.md#inventory-transactions). **Billing Module:** Invoice workspace (Items/Payments/Credits/Returns/Late Fees tabs); line-level Patient/Provider; finansal özet (Subtotal…Balance) — → [daysmart.md](../competitors/daysmart.md#billing-invoices). **E-Vet SMART (2026-09-24):** Ziyaret Geçmişi (Fatura No, Toplam, Ödeme); Yeni Ziyaret > Satış fatura satırları — backend entity ayrımı **iddia edilmez** → [e-vet.md](../competitors/e-vet.md#ziyaret-geçmişi), [e-vet.md](../competitors/e-vet.md#yeni-ziyaret) |

### RECORD-002 — Record audit history

| Alan | Değer |
|---|---|
| **Kimlik** | RECORD-002 |
| **Başlık** | Record audit history |
| **Kategori** | Record |
| **Problem** | Kayıt değişiklikleri izlenemiyor |
| **Önerilen çözüm** | View changes / audit history; kim, ne zaman, ne değiştirdi |
| **Kullanıcı değeri** | Denetlenebilirlik; güven |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): 7 kayıt türünde alan bazlı değişiklik geçmişi, "Değişiklikleri gör"; migration `AddRecordChanges` |
| **Bağımlılıklar** | RECORD-001 |
| **Notlar** | DaySmart view changes gözlemlendi — sandbox doğrulanmadı → [IDEA-025](../research/ideas.md#idea-025--auditable-clinical-record-lifecycle), [PATTERN-019](../research/patterns.md#pattern-019--auditable-record-actions). **Inventory Module:** stock adjustment audit — → [daysmart.md](../competitors/daysmart.md#inventory-adjustments). **Reports Module:** Staff > Deleted Transactions report — deleted financial/transaction visibility — → [daysmart.md](../competitors/daysmart.md#reports-deleted-transactions) |

### RECORD-003 — Record attachment

| Alan | Değer |
|---|---|
| **Kimlik** | RECORD-003 |
| **Başlık** | Record attachment |
| **Kategori** | Record |
| **Problem** | Klinik kayda ilişkin dosyalar ayrı tutuluyor |
| **Önerilen çözüm** | Record satırına attachment ekleme |
| **Kullanıcı değeri** | Bağlamlı dokümantasyon |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Kısmen geliştirildi (main, 2026-10-24 kod incelemesi): yalnız görüntüleme ve lab kayıtlarında dosya eki; diğer kayıt türlerinde yok |
| **Bağımlılıklar** | RECORD-001 |
| **Notlar** | **E-Vet SMART:** Hasta kartı **Dosyalarım** — generic dosya satırları (tarih, bilgi, dosya seç, liste arama); lab/PACS/clinical document ile aynı capability sayılmamalı — → [e-vet.md](../competitors/e-vet.md#dosyalarım-attachments) |

### RECORD-004 — Record duplicate

| Alan | Değer |
|---|---|
| **Kimlik** | RECORD-004 |
| **Başlık** | Record duplicate |
| **Kategori** | Record |
| **Problem** | Benzer kayıtlar sıfırdan giriliyor |
| **Önerilen çözüm** | Record duplicate aksiyonu |
| **Kullanıcı değeri** | Hız; tutarlılık |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Düşük |
| **Durum** | Araştırıldı (2026-11-09, [not](../research/p2-arastirma-2026-11-09.md)): "Kopyasını oluştur" oluşturma formunu doldurur, ayrı uç yok; reçete (1. dilim), tedavi ve uygulama tekrarı (2. dilim); muayene ve aşı kapsam dışı (öneriyle kabul, 2026-11-09). Kopya mevcut kilit kurallarından geçer (ADR-013); kontrollü ilaçlı reçetede uyarı. **Tamamlandı (2026-11-11):** iki dilim frontend `main`e birleşti (`71633052`); **canlıda** (2026-11-14 git kontrolü: canlı sürümde) |
| **Bağımlılıklar** | RECORD-001 |
| **Notlar** | |

### RECORD-005 — Lot, expiry, route ve site izlenebilirliği

| Alan | Değer |
|---|---|
| **Kimlik** | RECORD-005 |
| **Başlık** | Lot, expiry, route ve site izlenebilirliği |
| **Kategori** | Record |
| **Problem** | İlaç ve aşı kayıtlarında lot/expiry/route detayları eksik kalabilir |
| **Önerilen çözüm** | Lot, üretici, son kullanma, uygulama yolu ve bölgesi alanları |
| **Kullanıcı değeri** | Klinik güvenlik; denetim |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): uygulama yolu (liste) ve bölge, ürün kartında üretici; migration `AddAdministrationRouteSiteAndManufacturer` |
| **Bağımlılıklar** | RECORD-001 |
| **Notlar** | DaySmart record satırı gözlemi. **Patients Module:** Pharmacy/Vaccines lot/route. **Inventory Module:** Purchases/Transactions/Alerts — → [daysmart.md](../competitors/daysmart.md#inventory-purchases). **Reports Module:** Controlled Substances Log — TR regulatory TBD — → [daysmart.md](../competitors/daysmart.md#reports-controlled-substances-log). **DaySmart (observed):** Inventory Shelf Management = Soonest Expiring vs purchase-date FIFO — → [daysmart.md](../competitors/daysmart.md#config-inventory-shelf). **Vetinity (implication):** expiring inventory için FEFO/FIFO policy değerlendirilebilir |

### RECORD-006 — Birleşik record modeli ve tip-bazlı dinamik form

| Alan | Değer |
|---|---|
| **Kimlik** | RECORD-006 |
| **Başlık** | Birleşik record modeli ve tip-bazlı dinamik form |
| **Kategori** | Record |
| **Problem** | Aşı, ilaç, prosedür, diagnostik ve vital kayıtları parçalı modellerde tutuluyor |
| **Önerilen çözüm** | Tek record entity; Vaccine/Medication/Procedure/Diagnostic/Vital tip metadata; tip seçimine göre dinamik form |
| **Kullanıcı değeri** | Tutarlı klinik kayıt modeli; ortak lifecycle |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Karar verildi (2026-11-14, [ADR-043](../decisions/ADR-043-birlesik-klinik-kayit-modeli.md) kabul): tek tablo ve JSON yok; kayıtlar ayrı ve tipli kalır, ortak kurallar tek yerde, tutarsızlıklar dilimlerle kapanır. Tek "Record" formu yapılmaz (hasta kartında "Kayıt ekle" menüsü); prosedür ayrı tür açılmaz; vital ölçümü [HOSP-004](#hosp-004--vital-ölçümü-ve-yatış-izlemi). Pilot öncesi dilimler: yatış iptali, aşı/reçete/tedavi eşzamanlılık belirteci, aşı ve tedavi gerekçeli iptali, görüntüleme değişiklik geçmişi, tedavi ve aşıya gerekçeli geç kayıt (ADR-013 Ek 2), güncellemede hasta değişiminin kapanması, lab rozeti. Pilot öncesi dilimler geliştirildi (2026-11-14, dal `feature/kayit-modeli-adr043`, main'e birleşti 2026-11-15 (backend `dc36b64d`, panel `da734556`); **canlıda** (2026-11-15 03:31–03:35 yayını, [sürüm notu](../release-notes/2026-11-15-kayit-modeli.md)); ayrıntı ADR-043 "Uygulama durumu"). Pilot sonrası: kilit kuralı API'den, panel tür kayıt defteri, fırsatçı form birleştirme. Araştırma: [ilk](../research/record-006-birlesik-kayit-modeli-2026-11.md), [ikinci değerlendirme](../research/adr043-degerlendirme-fable-2026-11.md) |
| **Bağımlılıklar** | RECORD-001 |
| **Notlar** | DaySmart sandbox observation (2026-08-02 bölüm 3); generic record architecture adayı → [IDEA-026](../research/ideas.md#idea-026--unified-dynamic-record-model), [PATTERN-020](../research/patterns.md#pattern-020--unified-record-with-dynamic-type-forms). **Canlı sandbox — Patients Module:** Records/Pharmacy/Labs/Images/Vaccines/Vitals History filtreleri aynı timeline read-model → [daysmart.md](../competitors/daysmart.md#records) |

### RECORD-007 — Muayene yeniden açma ve revizyon geçmişi

| Alan | Değer |
|---|---|
| **Kimlik** | RECORD-007 |
| **Başlık** | Muayene yeniden açma ve revizyon geçmişi |
| **Kategori** | Record |
| **Problem** | İlk sürümde kesinleşen muayene kilitlenir ve yalnız ek notla (addendum) düzeltilir; yanlışlıkla kesinleştirilen kayıt açılamaz |
| **Önerilen çözüm** | Yetkili kişi gerekçeyle muayeneyi yeniden açar; her kesinleştirmede anlık görüntü (revizyon) saklanır; eski sürümler görüntülenir ve karşılaştırılır; yeni izin ve audit |
| **Kullanıcı değeri** | Hatalı kesinleştirmenin düzeltilebilmesi; denetlenebilirlik |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta (tahmin: ek 2 backend dilimi, migration var; ölçülmedi) |
| **Durum** | Ertelendi (kullanıcı kararı 2026-10-11: önce kilit + ek not) |
| **Bağımlılıklar** | Aşama 4 dilim D (kesinleştirme) ve E (addendum); [RECORD-002](#record-002--record-audit-history) |
| **Notlar** | Aşama 4 keşfi D1 seçenek (b). Gerçek kullanımda "yanlışlıkla kilitledim" ihtiyacı görülürse öne alınır. Rakip: DaySmart kilit ikonu ve Lock Letter gözlemlendi, kilit açma yetkisi doğrulanmadı — [EXAM-015](#exam-015--medical-note-lock) |


### RECORD-008 — Reçete iptali ve kesinleşmiş muayenede düzeltme yolu

| Alan | Değer |
|---|---|
| **Kimlik** | RECORD-008 |
| **Başlık** | Reçete iptali ve kesinleşmiş muayenede düzeltme yolu |
| **Kategori** | Record |
| **Problem** | Reçetede iptal/durum kavramı yok; Aşama 5 D3 "gerekçeli iptal ve yeni kayıt" kararı reçete için uygulanmadı. Reçete satırlarının kimliği her değişiklikte yeniden üretiliyor |
| **Önerilen çözüm** | Reçeteye iptal durumu (gerekçe, denetim izi, silme yok), kararlı satır kimlikleri, kesinleşmiş muayenede sonradan ekleme için ADR-013 ilkelerinin reçeteye uyarlanması |
| **Kullanıcı değeri** | Hatalı reçete düzeltilebilir ve izlenebilir |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): gerekçeli reçete iptali, kesinleşmiş muayeneye gerekçeli reçete; defterde "İptal" durumu; migration `AddPrescriptionCancellationAndLateEntry`; ADR-013 eki |
| **Bağımlılıklar** | Aşama 5 Dilim 3 (reçete satırları); [ADR-013](../decisions/ADR-013-finalized-examination-late-entries-and-administration-void.md) |
| **Notlar** | Aşama 5 Dilim 3 raporu açık soruları; migration gerekir |
---

## PORTAL — Hasta sahibi portalı

### PORTAL-001 — Hasta sahibi portalı

| Alan | Değer |
|---|---|
| **Kimlik** | PORTAL-001 |
| **Başlık** | Hasta sahibi portalı |
| **Kategori** | Portal |
| **Problem** | Hasta sahibi klinik bilgilerine self-servis erişemiyor |
| **Önerilen çözüm** | Ayrı mobil-öncelikli web portalı (PWA); v0: davetle hesap, hayvanlarım, randevularım, aşı geçmişi/yaklaşan aşı, bakiye, klinik bilgisi |
| **Kullanıcı değeri** | Self-servis; resepsiyon yükü azalır |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi; v0 kapsamı) |
| **Bağımlılıklar** | — |
| **Notlar** | **Kullanıcı kararı (2026-10-16): zorunlu; P2→P1, pilot sonrası.** Kapsam, kimlik, KVKK, teknoloji ve açık kararlar → [ADR-031](../decisions/ADR-031-hasta-sahibi-portali-ve-mobil-uygulama.md). v1.0 dışı; rakip gözlemi → [IDEA-017](../research/ideas.md#idea-017--owner-portal-as-operational-extension), [PATTERN-013](../research/patterns.md#pattern-013--portal-to-clinic-continuity) |

### PORTAL-002 — Portal hayvan profili

| Alan | Değer |
|---|---|
| **Kimlik** | PORTAL-002 |
| **Başlık** | Portal hayvan profili |
| **Kategori** | Portal |
| **Problem** | Hasta sahibi hayvan detaylarına portal üzerinden erişemiyor |
| **Önerilen çözüm** | Fotoğraf, ırk, kilo, renk, cinsiyet/kısırlaştırma, doğum tarihi, mikroçip; Certificates/Notes/Records/Reminders/Visits |
| **Kullanıcı değeri** | Merkezi hayvan bilgisi |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Kısmen geliştirildi (main, 2026-10-24 kod incelemesi): temel profil ve aşılar var; fotoğraf, belgeler, notlar, ziyaretler yok |
| **Bağımlılıklar** | PORTAL-001 |
| **Notlar** | v1.0 dışı aday. Portal demografisi klinik hayvan kaydından türetilir. **Canlı sandbox — Patients Module:** Upload Photo modal; chip/birthdate Edit Profile — → [daysmart.md](../competitors/daysmart.md#edit-patient-profile) |

### PORTAL-003 — Portal reminders, visits ve documents

| Alan | Değer |
|---|---|
| **Kimlik** | PORTAL-003 |
| **Başlık** | Portal reminders, visits ve documents |
| **Kategori** | Portal |
| **Problem** | Hatırlatma ve ziyaret bilgisi dağınık kanallarda |
| **Önerilen çözüm** | Portal ana ekran ve hayvan profilinde reminders/visits; klinik belge listesi |
| **Kullanıcı değeri** | Proaktif hasta sahibi bilgilendirmesi |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Kısmen geliştirildi (main, 2026-10-24 kod incelemesi): yaklaşan aşı ve randevular var; ziyaret ve belge listesi yok |
| **Bağımlılıklar** | PORTAL-001 |
| **Notlar** | v1.0 dışı aday. **Reminders:** Klinik Reminders Detail ≠ portal reminder yüzeyi — → [daysmart.md](../competitors/daysmart.md#sandbox--reminders-reminders-detail). **DaySmart (observed):** Link Expiration policy — → [daysmart.md](../competitors/daysmart.md#config-observed-rows). **Vetinity (implication):** scoped access + expiration + revocation |

### PORTAL-004 — Açık fatura görüntüleme

| Alan | Değer |
|---|---|
| **Kimlik** | PORTAL-004 |
| **Başlık** | Açık fatura görüntüleme |
| **Kategori** | Portal |
| **Problem** | Hasta sahibi ödeme durumunu göremiyor |
| **Önerilen çözüm** | Portal Billing bölümünde açık faturalar ve durum etiketleri |
| **Kullanıcı değeri** | Şeffaf faturalama |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Kısmen geliştirildi (main, 2026-10-24 kod incelemesi): bakiye ve ödemeler var; fatura/durum etiketi modeli yok (ADR-012) |
| **Bağımlılıklar** | PORTAL-001 |
| **Notlar** | v1.0 dışı aday; online ödeme ayrı kapsam. **Clients Module:** Account Statement Email/Print; customer balance header — → [daysmart.md](../competitors/daysmart.md#client-billing) |

### PORTAL-005 — Dijital onam ve imza

| Alan | Değer |
|---|---|
| **Kimlik** | PORTAL-005 |
| **Başlık** | Dijital onam ve imza |
| **Kategori** | Portal |
| **Problem** | Onam formları basılı veya ayrı kanalla imzalanıyor |
| **Önerilen çözüm** | Belge görüntüleme + ekran imzası + durum güncelleme (open/approved/paid) |
| **Kullanıcı değeri** | Dijital süreç; resepsiyon tasarrufu |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Sıraya alındı (kullanıcı 2026-11-22, sıra 6; başlamadan onay biçimi kararı: "okudum, onaylıyorum" mı e-imza mı). Araştırılacak |
| **Bağımlılıklar** | PORTAL-003 |
| **Notlar** | v1.0 dışı aday; Türkiye hukuki geçerlilik araştırılmalı → [IDEA-018](../research/ideas.md#idea-018--consent-and-document-signature-workflow), [PATTERN-014](../research/patterns.md#pattern-014--document-to-signature-continuity). DaySmart sandbox observation (bölüm 3): Draw/Type Signature; Lock Letter after sign → [PATTERN-023](../research/patterns.md#pattern-023--post-signature-document-immutability). **Templates Module:** Forms — Designer/Preview/Logic; conditional form logic; multi-page — → [daysmart.md](../competitors/daysmart.md#templates-forms). **Clients Module** form template örnekleri — → [daysmart.md](../competitors/daysmart.md#documents). **E-Vet SMART:** Anestezi İzin Formu — auto-fill owner/patient; imza + PDF/print; metin nihai şablon değil — → [e-vet.md](../competitors/e-vet.md#hasta-formları) |

### PORTAL-006 — Portal kimliği, davet ve müşteri bağı

| Alan | Değer |
|---|---|
| **Kimlik** | PORTAL-006 |
| **Başlık** | Portal kimliği, davet ve müşteri bağı |
| **Kategori** | Portal |
| **Problem** | Hasta sahibinin sistemde kimliği yok; otomatik telefon eşleşmesi yanlış kişiye veri sızdırabilir |
| **Önerilen çözüm** | Ayrı hasta sahibi hesabı; klinik müşteri kartından süreli tek kullanımlık davet; SMS/e-posta kodu ile doğrulama; hesap↔Client bağı (kişi başına tek hesap, klinik başına bağ — AK-3); kod deneme sınırı, oturum/jeton yönetimi |
| **Kullanıcı değeri** | Güvenli ve doğru eşleşen self-servis giriş |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Yüksek (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | PORTAL-001, SEC-001 |
| **Notlar** | [ADR-031](../decisions/ADR-031-hasta-sahibi-portali-ve-mobil-uygulama.md) K3; giriş yöntemi AK-2. Backend önce, migration kullanıcı onayıyla |

### PORTAL-007 — Portal KVKK: sürümlü kabul, bildirim tercihi, veri talebi

| Alan | Değer |
|---|---|
| **Kimlik** | PORTAL-007 |
| **Başlık** | Portal KVKK: sürümlü kabul, bildirim tercihi, veri talebi |
| **Kategori** | Portal |
| **Problem** | ADR-029 kabulü yalnız klinik kullanıcıları içindir; hasta sahibi aydınlatma/kabul/silme talebi yolu yok |
| **Önerilen çözüm** | ADR-029 mekanizmasını hasta sahibi hesabına genişlet; ilk girişte aydınlatma + hasta sahibi varyantı kabulü; ayrı ve geri alınabilir bildirim tercihi; portalda erişim/düzeltme/silme talebi → klinik KVKK talep süreci; Ret/RemindersOptedOut uyumu |
| **Kullanıcı değeri** | Yasal uyum; güven |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi (P1 Dalga 4b, 2026-11-01; main + origin; main'e 2026-11-02, origin'e 2026-11-04): sürümlü kabul ve aydınlatma vardı; eklenen: bildirim tercihleri (push tercihi, hatırlatma, ticari ileti onayı — gönderim kapalı, İYS/ETK hukuki görüş bekler) ve "Verilerimle ilgili talep" (KVKK başvurusu, 30 gün, klinik gelen kutusuna düşer, yanıt e-postası). Hukuki noktalar çalışma varsayımı (HUKUKI-ONAY-LISTESI "Koda giren varsayımlar — Dalga 4b"). Migration `AddPortalPreferencesDataRequestsAndSettings` (canlı sürüm bu şemayı kullanıyor; canlı DB'ye bakılmadı) |
| **Bağımlılıklar** | PORTAL-006, TRIAL-009 |
| **Notlar** | [ADR-031](../decisions/ADR-031-hasta-sahibi-portali-ve-mobil-uygulama.md) K4; Vetinity'nin rolü ve İYS/ETK için hukuki görüş şart (AK-5); [HUKUKI-ONAY-LISTESI](../roadmap/HUKUKI-ONAY-LISTESI.md)'ne eklenir |

### PORTAL-008 — Portal API ayrımı ve kiracı izolasyonu

| Alan | Değer |
|---|---|
| **Kimlik** | PORTAL-008 |
| **Başlık** | Portal API ayrımı ve kiracı izolasyonu |
| **Kategori** | Portal |
| **Problem** | Portal uçları personel yüzeyiyle karışırsa yetki ve veri sızıntısı riski |
| **Önerilen çözüm** | Ayrı yol öneki, kimlik şeması/token hedef kitlesi, portal DTO'ları, 'yalnız kendi Client kayıtlarım' sahiplik kontrolü tek yardımcıda, çapraz kiracı ve çapraz token testleri, okuma denetim kaydı, hız sınırı |
| **Kullanıcı değeri** | Güvenli, sürdürülebilir portal yüzeyi |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Yüksek (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi; çapraz kiracı test kapsamı doğrulanmadı) |
| **Bağımlılıklar** | PORTAL-006 |
| **Notlar** | [ADR-031](../decisions/ADR-031-hasta-sahibi-portali-ve-mobil-uygulama.md) K6; backend sözleşmesi tek doğruluk kaynağı, önce backend |

### PORTAL-009 — Klinik panelinde portal yönetimi

| Alan | Değer |
|---|---|
| **Kimlik** | PORTAL-009 |
| **Başlık** | Klinik panelinde portal yönetimi |
| **Kategori** | Portal |
| **Problem** | Klinik hangi müşterinin portala davetli/bağlı olduğunu göremez, erişimi kapatamaz |
| **Önerilen çözüm** | Müşteri kartında portal durumu (davetli/bağlı/kapalı), davet gönder/iptal/yenile, erişimi kapat, klinik düzeyinde portalı aç/kapat (çıkış planı), portal talepleri için gelen kutusu girişi |
| **Kullanıcı değeri** | Klinik kontrolü; çıkış güvencesi |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi (P1 Dalga 4b, 2026-11-01; main + origin; main'e 2026-11-02, origin'e 2026-11-04): klinik düzeyinde portal aç/kapat (Ayarlar > Hasta sahibi portalı; kayıt yoksa açık, kapatınca hesap/bağ silinmez, bağ uçları ve yeni davet kapanır) ve portal gelen kutusu (KVKK veri talepleri, menü rozeti, bildirim merkezi türü). Davet kuralı: yalnız KVKK Ret engeller (ADR-031 K4 eki, 2026-11-01). **Davet iş akışında (2026-12-03, kullanıcı kararı; dal `feature/portal-davet-akista`, main'e alınmadı):** yeni müşteri formunda e-posta yazılınca varsayılan işaretli "Portal daveti gönder" kutusu; müşteri kartının üstündeki durum etiketleri tıklanınca ilgili yere götürür (Portal → Portal erişimi kartı, davet gönderilebiliyorsa düğmesi vurgulu; KVKK → Belgeler ve rıza; Hatırlatmalar/WhatsApp izni → Düzenle formundaki alan); Ayarlar > Hasta sahibi portalı'nda gönderim öncesi özetli toplu davet (istek başına 200, hız sınırlı, outbox, denetim kaydı). Kural tek yerde (backend `OwnerPortalInvitePolicy`): portala bağlı müşteriye hiçbir yoldan davet gitmez; elle davet (kart düğmesi) bunun dışında her zaman açıktır, bekleyen davet yenisiyle değişir; toplu davet yalnız hiç davet almamış müşteriye gider (bekleyen, süresi dolmuş, iptal edilmiş, bağlı ya da bağı kapatılmış müşteri "daha önce davet edilmiş" sayılıp atlanır). Sözleşme backend `docs/PORTAL_API_CONTRACT.md` §4.2, §4.5 |
| **Bağımlılıklar** | PORTAL-006 |
| **Notlar** | [ADR-031](../decisions/ADR-031-hasta-sahibi-portali-ve-mobil-uygulama.md) K3/K8; yeni portal yönetim izni (izin kataloğu). Bugün ekranı kurulum kartı (özellik tanıtma önerisi A'nın küçük hâli) kodlanmadı; yapılırsa adımlarından biri **"Müşterilerinizi portala davet edin"** olacak ve toplu davete götürecek (2026-12-03) |

### PORTAL-010 — Portal bildirimleri (e-posta, WhatsApp bağlantısı, push)

| Alan | Değer |
|---|---|
| **Kimlik** | PORTAL-010 |
| **Başlık** | Portal bildirimleri (e-posta, WhatsApp bağlantısı, push) |
| **Kategori** | Portal |
| **Problem** | Hatırlatma ve doğrulama için kanal seçimi ve tercih yönetimi tanımsız |
| **Önerilen çözüm** | Bildirim türü × kanal kuralı tek yerde (backend); v0 e-posta; personel gönderimli WhatsApp bağlantısı (ücretsiz, otomatik gönderim yok); v1 push; SMS bu aşamada yok; minimum veri içerikli metin; teslim durumu ve tercih |
| **Kullanıcı değeri** | Hasta sahibi doğru kanaldan zamanında haberdar olur |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Yüksek (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi (P1 Dalga 4b, 2026-11-01; main + origin; main'e 2026-11-02, origin'e 2026-11-04): tür × kanal kuralı tek yerde (`OwnerNotificationChannelPolicy`) ve dağıtıcı (e-posta outbox), push yalnız soyutlama (`NotConfiguredPushNotificationSender`; FCM/APNs dış bağımlılık), WhatsApp personel `wa.me` bağlantısı (müşteri kartında davet bilgisi; hatırlatma düğmesi müşteri kartı yeniden tasarımına bırakıldı). Mevcut e-posta gönderimleri dağıtıcıya taşınmadı (teknik borç) |
| **Bağımlılıklar** | PORTAL-006, APPT-013, APPT-023, INT-003 |
| **Notlar** | [ADR-031](../decisions/ADR-031-hasta-sahibi-portali-ve-mobil-uygulama.md) K7; Kullanıcı kararı 2026-10-21: SMS yerine WhatsApp (AK-6); Business API ve SMS sonraya, maliyet kararı ile |

### PORTAL-011 — Portal hesabını silme (self-servis)

| Alan | Değer |
|---|---|
| **Kimlik** | PORTAL-011 |
| **Başlık** | Portal hesabını silme (self-servis) |
| **Kategori** | Portal |
| **Problem** | Hukuki metin taslakları "hesabınızı istediğiniz zaman silebilirsiniz" diyor ama silme yolu yok; mağaza uygulaması (AK-4) için uygulama içi silme gerekiyor; klinik kayıtlarının akıbeti tanımsız |
| **Önerilen çözüm** | Portalda "Hesabı sil": e-posta koduyla yeniden doğrulama; hesap anında anonimleşir (e-posta, parola, ad silinir), oturum ve kodlar silinir, tüm klinik bağları "hesap silindi" gerekçesiyle kapanır; klinik kayıtları, kabul kayıtları ve denetim kaydı kalır; klinik panelinde durum görünür, klinik yeniden davet edebilir |
| **Kullanıcı değeri** | Hasta sahibi verisi üzerinde denetim; mağaza koşulu; kliniğin KVKK izi bozulmaz |
| **Öncelik** | P1 (mağaza yayınından önce zorunlu; öneri) |
| **Tahmini zorluk** | Orta (tahmin; ölçülmedi) |
| **Durum** | Uygulandı (2026-10-28; ADR-041 kabul, backend + portal + panel; yerelde tarayıcıda uçtan uca denendi). Canlıda; migration'lar 2026-11-10 canlı kurulumda uygulandı (CANLI-ISLETIM-KILAVUZU 11.1) |
| **Bağımlılıklar** | PORTAL-006, PORTAL-009 |
| **Notlar** | [ADR-041](../decisions/ADR-041-portal-hesap-silme.md) (seçenek C kabul: anonimleştirme + bağ kapatma; bekleme süresi yok). Uçlar: backend `docs/PORTAL_API_CONTRACT.md` §5.10. Hukuki bağımlılıklar çalışma varsayımıyla (ÇV-1…7), HUKUKI-ONAY-LISTESI C6. Klinikteki verilerin silinmesi kapsam dışı → [PORTAL-007](#portal-007--portal-kvkk-sürümlü-kabul-bildirim-tercihi-veri-talebi). Backend önce; migration kullanıcı onayıyla |

### PORTAL-012 — Portalda lab sonucu ve görüntüleme kaydı

| Alan | Değer |
|---|---|
| **Kimlik** | PORTAL-012 |
| **Başlık** | Portalda lab sonucu ve görüntüleme kaydı (hekim paylaşınca) |
| **Kategori** | Portal |
| **Problem** | Hasta sahibi tahlil ve röntgen sonucunu görmek için kliniği arıyor ya da sonuç kâğıdı/fotoğrafı WhatsApp'tan isteniyor; röntgen ve tahlil sonucunu sahibe iletmek klinikler için önemli bir iş |
| **Önerilen çözüm** | Lab ve görüntüleme kaydında hekim "Sahibiyle paylaş" der (varsayılan kapalı, geri alınabilir, isteğe bağlı "hekim notu (sahibi görür)"); yalnız sonuçlanmış lab ve iptal edilmemiş görüntüleme paylaşılır. Portalda hayvan sayfasında "Sonuçlar": tarih, tür, test/görüntüleme adı, değerler (referans aralığı, düşük/yüksek işareti), hekim notu, dosyaları görüntüleme/indirme. Paylaşılınca sahibe e-posta (içeriksiz, portala bağlantı). Muayene notu gizli kalır |
| **Kullanıcı değeri** | Sahip sonucu ve dosyayı kendisi görür; resepsiyon/hekim telefon ve WhatsApp yükü azalır |
| **Öncelik** | P1 (kullanıcı kararı 2026-12-03) |
| **Tahmini zorluk** | Orta (tahmin) |
| **Durum** | Geliştirildi, birleştirilmedi (2026-12-03): BE `feature/portal-sonuclar` (`977e5d76`, `5532c335`, `4b6bf435`, `8c40c302`; migration `AddOwnerResultShares`), FE `feature/portal-sonuclar` (`ea50576f` panel, `859b9e57` portal). Hedefli testler ve ekranlar (1280/375) yerel sentetik veriyle geçti; main'e alınmadı, yayında değil |
| **Bağımlılıklar** | PORTAL-006, PORTAL-010 |
| **Notlar** | [ADR-031](../decisions/ADR-031-hasta-sahibi-portali-ve-mobil-uygulama.md) AK-8 eki (2026-12-03). Sözleşme: backend `docs/PORTAL_API_CONTRACT.md` §15 |

### PORTAL-013 — Yatıştaki hastayı portaldan canlı izleme (kamera bağlantısı)

| Alan | Değer |
|---|---|
| **Kimlik** | PORTAL-013 |
| **Başlık** | Yatıştaki hastayı portaldan canlı izleme (kliniğin kamera bağlantısı) |
| **Kategori** | Portal |
| **Problem** | Hayvanı yatışta olan sahip durumunu öğrenmek için kliniği arıyor; kamerası olan klinikler izleme bağlantısını WhatsApp'tan elle paylaşıyor, bağlantı taburcudan sonra da açık kalıyor |
| **Önerilen çözüm** | Klinik, yatış kaydına kafesin kamera izleme bağlantısını (kliniğin kendi bulut kamera uygulamasından) yapıştırır. Portalda hayvanın yatış kartında "Canlı izle" düğmesi görünür; yalnız giriş yapmış ve o hayvana bağlı sahibe, yalnız yatış sürerken. Taburcu olunca düğme kalkar. İsteğe bağlı izleme saatleri. **Vetinity görüntü almaz, taşımaz, saklamaz: yalnız kliniğin verdiği bağlantıyı gösterir** (kullanıcı kararı 2026-12-03; görüntüyü portalın içinde oynatma yolu kapsam dışı) |
| **Kullanıcı değeri** | Sahip hayvanını kendisi görür, kliniğe telefon yükü azalır; satışta ayırt edici özellik |
| **Öncelik** | P2 (öneri) |
| **Tahmini zorluk** | Küçük–orta (tahmin): yatış kaydında bağlantı alanı + portal yatış kartında düğme |
| **Durum** | Planlandı (2026-12-03, kullanıcı fikri) |
| **Bağımlılıklar** | HOSP-001, PORTAL-006 |
| **Notlar** | Gizlilik: kamera yalnız o kafesi görmeli (çalışanlar ve başka sahipler görünmesin); bu klinikte uygulanır, panelde bağlantı alanının yanında kısa uyarı. Bağlantı yalnız portalda, oturumlu sahibe gösterilir; e-posta/bildirime yazılmaz. Kamera bağlantısı yalnız https olmalı |

---

## MSG — Klinik iletişim / inbox

### MSG-001 — Klinik inbox

| Alan | Değer |
|---|---|
| **Kimlik** | MSG-001 |
| **Başlık** | Klinik inbox |
| **Kategori** | Messaging |
| **Problem** | Müşteri iletişimi dağınık kanallarda |
| **Önerilen çözüm** | Müşteri bazlı konuşma listesi; aktif inbox |
| **Kullanıcı değeri** | Merkezi iletişim |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Sıraya alındı (kullanıcı 2026-11-22, sıra 5; önce araştırma ve tasarım). Araştırılacak |
| **Bağımlılıklar** | — |
| **Notlar** | **v1.0 dışı aday** → [IDEA-019](../research/ideas.md#idea-019--unified-client-communication-timeline). Inbox (active workspace) ≠ Communication History — → [daysmart.md](../competitors/daysmart.md#platform-inbox), [PATTERN-015](../research/patterns.md#pattern-015--conversation-to-patient-context). Outbound auto history capture (BCC örneği) — → [daysmart.md](../competitors/daysmart.md#config-bcc-forwarding) |

### MSG-002 — İki yönlü mesajlaşma

| Alan | Değer |
|---|---|
| **Kimlik** | MSG-002 |
| **Başlık** | İki yönlü mesajlaşma |
| **Kategori** | Messaging |
| **Problem** | Tek yönlü bildirimler diyalog sağlamıyor |
| **Önerilen çözüm** | Konuşma içinde iki yönlü mesajlaşma |
| **Kullanıcı değeri** | Etkileşimli iletişim |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Sıraya alındı (kullanıcı 2026-11-22, sıra 5; önce araştırma ve tasarım). Araştırılacak |
| **Bağımlılıklar** | MSG-001 |
| **Notlar** | v1.0 dışı aday. **DaySmart (observed):** global Inbox + Two-Way SMS — → [daysmart.md](../competitors/daysmart.md#platform-inbox) |

### MSG-003 — Konuşmaya attachment

| Alan | Değer |
|---|---|
| **Kimlik** | MSG-003 |
| **Başlık** | Konuşmaya attachment |
| **Kategori** | Messaging |
| **Problem** | Mesajla dosya paylaşımı yapılamıyor |
| **Önerilen çözüm** | Konuşmaya dosya ekleme |
| **Kullanıcı değeri** | Zengin iletişim |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Sıraya alındı (kullanıcı 2026-11-22, sıra 5; önce araştırma ve tasarım). Araştırılacak |
| **Bağımlılıklar** | MSG-002 |
| **Notlar** | v1.0 dışı aday |

### MSG-004 — Konuşmadan görev oluşturma

| Alan | Değer |
|---|---|
| **Kimlik** | MSG-004 |
| **Başlık** | Konuşmadan görev oluşturma |
| **Kategori** | Messaging |
| **Problem** | Mesajdan takip görevi manuel oluşturuluyor |
| **Önerilen çözüm** | Konuşmadan görev oluşturma aksiyonu |
| **Kullanıcı değeri** | Operasyonel takip |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Sıraya alındı (kullanıcı 2026-11-22, sıra 5; önce araştırma ve tasarım). Araştırılacak |
| **Bağımlılıklar** | MSG-001 |
| **Notlar** | v1.0 dışı aday. Client/Contact/Global task read-models — shared Task domain (**implementation inferred**) — → [daysmart.md](../competitors/daysmart.md#platform-global-tasks), [PATTERN-026](../research/patterns.md#pattern-026--unified-task-worklist). Reminder **değil** |

### MSG-005 — Konuşmayı hasta ile ilişkilendirme

| Alan | Değer |
|---|---|
| **Kimlik** | MSG-005 |
| **Başlık** | Konuşmayı hasta ile ilişkilendirme |
| **Kategori** | Messaging |
| **Problem** | Konuşma hangi hayvanla ilgili belirsiz kalabilir |
| **Önerilen çözüm** | Konuşmayı bir hasta kaydı ile ilişkilendirme |
| **Kullanıcı değeri** | Hasta odaklı iletişim |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Düşük |
| **Durum** | Sıraya alındı (kullanıcı 2026-11-22, sıra 5; önce araştırma ve tasarım). Araştırılacak |
| **Bağımlılıklar** | MSG-001 |
| **Notlar** | → [PATTERN-015](../research/patterns.md#pattern-015--conversation-to-patient-context) |

### MSG-006 — Konuşma arşivleme ve kapatma

| Alan | Değer |
|---|---|
| **Kimlik** | MSG-006 |
| **Başlık** | Konuşma arşivleme ve kapatma |
| **Kategori** | Messaging |
| **Problem** | Kapatılan konuşmalar kaybolabilir |
| **Önerilen çözüm** | Konuşmayı kapatma; müşteri iletişim geçmişine taşıma; silme |
| **Kullanıcı değeri** | Temiz inbox; erişilebilir geçmiş |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Sıraya alındı (kullanıcı 2026-11-22, sıra 5; önce araştırma ve tasarım). Araştırılacak |
| **Bağımlılıklar** | MSG-001 |
| **Notlar** | Sağ panel müşteri bağlamı → [PATTERN-015](../research/patterns.md#pattern-015--conversation-to-patient-context). **Clients Module:** Client Communications geçmişi. **Contacts Module:** Contact/Company communication feed — shared source — → [daysmart.md](../competitors/daysmart.md#contact-communications) |

---

## TIMELINE — Hasta geçmişi

### TIMELINE-001 — Hasta timeline

| Alan | Değer |
|---|---|
| **Kimlik** | TIMELINE-001 |
| **Başlık** | Hasta timeline |
| **Kategori** | Timeline |
| **Problem** | Hasta geçmişi modüller arasında dağınık |
| **Önerilen çözüm** | Kronolojik birleşik timeline görünümü |
| **Kullanıcı değeri** | Tek bakışta hasta hikâyesi |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | TIMELINE-002 |
| **Notlar** | → [ADR-006](../decisions/ADR-006-patient-timeline.md). **Canlı sandbox — Patients Module:** Patient Dashboard klinik kayıt merkezi; Overview due list + snapshot vitals; History filtreleri (Records…Communications, More); patient-scoped read-models → [daysmart.md](../competitors/daysmart.md#sandbox--patients-module). **E-Vet SMART (2026-09-24):** hasta bağlamında sol nav (randevu/ziyaret, muayene/aşı, lab/xray/pacs, hospitalizasyon, ekstre, dosya, form); E-Vet IA kopyalanmaz — → [e-vet.md](../competitors/e-vet.md#hasta-kartı--patient-workspace) |

### TIMELINE-002 — Timeline olay modeli

| Alan | Değer |
|---|---|
| **Kimlik** | TIMELINE-002 |
| **Başlık** | Timeline olay modeli |
| **Kategori** | Timeline |
| **Problem** | Timeline ayrı veri deposu olmamalı |
| **Önerilen çözüm** | Mevcut modül kayıtlarının birleştirilmiş görünümü |
| **Kullanıcı değeri** | Veri tutarlılığı |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | — |
| **Notlar** | Ayrı kopya yok. **Patients/Clients/Contacts/Inventory Modules** — scoped read-models. **Reports Module:** operational → entity read-model → clinic-wide report → dashboard KPI; report-only duplicate source yok — → [daysmart.md](../competitors/daysmart.md#reports-architecture), [ADR-006](../decisions/ADR-006-patient-timeline.md) |

### TIMELINE-003 — Timeline filtreleri

| Alan | Değer |
|---|---|
| **Kimlik** | TIMELINE-003 |
| **Başlık** | Timeline filtreleri |
| **Kategori** | Timeline |
| **Problem** | Uzun geçmişte kayıt bulmak zor |
| **Önerilen çözüm** | Olay türü, tarih aralığı filtreleri |
| **Kullanıcı değeri** | Hızlı geçmiş taraması |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-30): tarih aralığı filtresi uçtan uca testli, "Filtreleri temizle" |
| **Bağımlılıklar** | TIMELINE-001 |
| **Notlar** | DaySmart sandbox — History filtreleri… **Clients Module:** Declined Items client billing + patient History More — shared source — → [daysmart.md](../competitors/daysmart.md#client-billing). **E-Vet SMART:** Ziyaret Geçmişi tarih aralığı filtresi — → [e-vet.md](../competitors/e-vet.md#ziyaret-geçmişi) |

### TIMELINE-004 — Timeline derin bağlantıları

| Alan | Değer |
|---|---|
| **Kimlik** | TIMELINE-004 |
| **Başlık** | Timeline derin bağlantıları |
| **Kategori** | Timeline |
| **Problem** | Timeline'dan ilgili kayda geçiş gerekli |
| **Önerilen çözüm** | Her olay kaynağına derin link |
| **Kullanıcı değeri** | Keşiften detaya akış |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Düşük |
| **Durum** | Geliştirildi (main + origin, 2026-10-30): olaydan randevu ve bağlı tedaviye bağlantı; muayenesiz uygulama kaydının detay sayfası yok |
| **Bağımlılıklar** | TIMELINE-001 |
| **Notlar** | Derin linkler genel prensip. **Canlı sandbox — Patients Module:** History Reference → medical note; Invoice kolonu; Communications dynamic content → [daysmart.md](../competitors/daysmart.md#patient-profile--history) |

---

## IMG — Görüntüleme

### IMG-001 — Görüntüleme kayıtları

| Alan | Değer |
|---|---|
| **Kimlik** | IMG-001 |
| **Başlık** | Görüntüleme kayıtları |
| **Kategori** | Görüntüleme |
| **Problem** | Röntgen yalnızca dosya yükleme olarak düşünülmemeli |
| **Önerilen çözüm** | Imaging modülü; hayvan, muayene, timeline bağlantılı kayıtlar |
| **Kullanıcı değeri** | Klinik görüntü yönetimi |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi; migration uygulanması ve tarayıcı denemesi doğrulanmadı) |
| **Bağımlılıklar** | — |
| **Notlar** | → [ADR-007](../decisions/ADR-007-imaging-module.md). **Canlı sandbox — Patients Module:** Patient History > Images; clinic-wide Images worklist (View Online NON_INTEGRATED) — patient vs clinic scope → [daysmart.md](../competitors/daysmart.md#clinic-wide-labs--images--rx-requests--custom-diagnoses--analytics). **E-Vet SMART (2026-09-29):** Ayrı global **Pacs İstekleri** populated worklist + patient **Pacs Geçmişi** / **Yeni Pacs İstek**; **Xray İstekleri** ayrı yüzey ([PARTIAL](../competitors/e-vet.md#global-xray-i̇stekleri-partial)). Imaging operasyon ≠ generic **Dosyalarım** — → [e-vet.md](../competitors/e-vet.md#global-pacs-i̇stekleri-modül) |

### IMG-002 — Röntgen yükleme ve görüntüleme

| Alan | Değer |
|---|---|
| **Kimlik** | IMG-002 |
| **Başlık** | Röntgen yükleme ve görüntüleme |
| **Kategori** | Görüntüleme |
| **Problem** | Röntgen kayıtları yapılandırılmamış |
| **Önerilen çözüm** | Röntgen türü; tarih, açıklama, klinik not |
| **Kullanıcı değeri** | Düzenli röntgen arşivi |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | IMG-001 |
| **Notlar** | |

### IMG-003 — Ultrason kayıtları

| Alan | Değer |
|---|---|
| **Kimlik** | IMG-003 |
| **Başlık** | Ultrason kayıtları |
| **Kategori** | Görüntüleme |
| **Problem** | Ultrason ayrı tür olarak desteklenmeli |
| **Önerilen çözüm** | Ultrason görüntü türü |
| **Kullanıcı değeri** | Tam görüntüleme kapsamı |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | IMG-001 |
| **Notlar** | |

### IMG-004 — Klinik fotoğraf ve video

| Alan | Değer |
|---|---|
| **Kimlik** | IMG-004 |
| **Başlık** | Klinik fotoğraf ve video |
| **Kategori** | Görüntüleme |
| **Problem** | Klinik fotoğraf/video genel dosya olarak kayboluyor |
| **Önerilen çözüm** | Klinik fotoğraf ve video türleri |
| **Kullanıcı değeri** | Görsel klinik kayıt |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi; video kapsam dışı, ADR-007) |
| **Bağımlılıklar** | IMG-001 |
| **Notlar** | |

### IMG-005 — DICOM desteği araştırması

| Alan | Değer |
|---|---|
| **Kimlik** | IMG-005 |
| **Başlık** | DICOM desteği araştırması |
| **Kategori** | Görüntüleme |
| **Problem** | DICOM standart veteriner görüntülemede yaygın |
| **Önerilen çözüm** | DICOM okuma/görüntüleme fizibilite çalışması |
| **Kullanıcı değeri** | Profesyonel görüntüleme |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Araştırılacak |
| **Bağımlılıklar** | IMG-001 |
| **Notlar** | **E-Vet SMART (2026-09-29):** **Pacs İstekleri** > **İncele** on a **CR** record opened **Fujifilm Synapse Mobility** in a separate web viewer; real radiographic images and **DICOM-style** study/series/image metadata visible in the external viewer. Exact integration protocol / storage ownership **not verified** — → [e-vet.md](../competitors/e-vet.md#cr--external-pacs-viewer-handoff) |

### IMG-006 — Dijital röntgen cihazı entegrasyonu araştırması

| Alan | Değer |
|---|---|
| **Kimlik** | IMG-006 |
| **Başlık** | Dijital röntgen cihazı entegrasyonu araştırması |
| **Kategori** | Görüntüleme |
| **Problem** | Cihazdan otomatik veri alma ayrı seviye |
| **Önerilen çözüm** | Partner ve protokol araştırması |
| **Kullanıcı değeri** | Manuel yükleme azalır |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Araştırıldı; uygulama [ADR-059](../decisions/ADR-059-cihaz-entegrasyonu-klinik-koprusu.md) ile INT-009…INT-014'te (2026-12-04) |
| **Bağımlılıklar** | IMG-001, INT-002 |
| **Notlar** | Temel dosya yönetimiyle aynı özellik değil |

### IMG-007 — Görüntüleme ile muayene bağlantısı

| Alan | Değer |
|---|---|
| **Kimlik** | IMG-007 |
| **Başlık** | Görüntüleme ile muayene bağlantısı |
| **Kategori** | Görüntüleme |
| **Problem** | Görüntüler muayeneden kopuk |
| **Önerilen çözüm** | Görüntüleme kaydı muayeneyle ilişkilendirilebilir |
| **Kullanıcı değeri** | Klinik bağlam |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | IMG-001, EXAM-001 |
| **Notlar** | |

### IMG-008 — Görüntüleme ile timeline bağlantısı

| Alan | Değer |
|---|---|
| **Kimlik** | IMG-008 |
| **Başlık** | Görüntüleme ile timeline bağlantısı |
| **Kategori** | Görüntüleme |
| **Problem** | Görüntüler timeline'da görünmeli |
| **Önerilen çözüm** | Görüntüleme olayları timeline'da |
| **Kullanıcı değeri** | Birleşik hasta geçmişi |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | IMG-001, TIMELINE-001 |
| **Notlar** | **Canlı sandbox — Patients Module:** Images History filter; diagnostic record ≠ generic attachment — → [daysmart.md](../competitors/daysmart.md#pharmacy--labs--images--vaccines--vitals--communications) |

---

## AI — Yapay zeka

### AI-001 — AI muayene notu yapılandırma

| Alan | Değer |
|---|---|
| **Kimlik** | AI-001 |
| **Başlık** | AI muayene notu yapılandırma |
| **Kategori** | AI |
| **Problem** | Serbest metin muayene notları yapılandırılmamış kalıyor |
| **Önerilen çözüm** | Serbest notu şikâyet, bulgu, değerlendirme, plan alanlarına yapılandır |
| **Kullanıcı değeri** | Hız; tutarlı kayıt |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Canlıda (2026-11-20 06:30; BE `5a7e5b8e`, panel `944ac06f`; hiçbir klinikte açık değil, Claude API anahtarı girilene kadar kapalı) (önceki: sıra 3; BE `feature/ai-taslaklar`) (kullanıcı kararı 2026-11-19: ertelenen AI işleri sırayla yapılır; Claude API anahtarı girilene kadar kapalı çalışır; önceki karar 2026-10-30 pilottan sonra) |
| **Bağımlılıklar** | EXAM-001, AI-009 |
| **Notlar** | → [AI roadmap Aşama 1](../ai/ai-roadmap.md) |

### AI-002 — AI hasta geçmişi özeti

| Alan | Değer |
|---|---|
| **Kimlik** | AI-002 |
| **Başlık** | AI hasta geçmişi özeti |
| **Kategori** | AI |
| **Problem** | Uzun hasta geçmişi hızlıca taranamıyor |
| **Önerilen çözüm** | Hasta geçmişini özetleyen AI yardımcı |
| **Kullanıcı değeri** | Muayene öncesi hızlı hazırlık |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Canlıda (2026-11-20 06:30; BE `5a7e5b8e`, panel `944ac06f`; hiçbir klinikte açık değil, Claude API anahtarı girilene kadar kapalı) (önceki: sıra 1–2; BE `feature/ai-gecmis-ozeti`, FE `feature/ai-yan-panel`) (kullanıcı kararı 2026-11-19: ertelenen AI işleri sırayla yapılır; Claude API anahtarı girilene kadar kapalı çalışır; önceki karar 2026-10-30 pilottan sonra) |
| **Bağımlılıklar** | TIMELINE-001, AI-009 |
| **Notlar** | Taslak; kullanıcı onayı gerekir |

### AI-003 — AI hasta sahibi bilgilendirmesi

| Alan | Değer |
|---|---|
| **Kimlik** | AI-003 |
| **Başlık** | AI hasta sahibi bilgilendirmesi |
| **Kategori** | AI |
| **Problem** | Teknik klinik notları hasta sahibine uygun değil |
| **Önerilen çözüm** | Sade açıklama taslağı hazırla |
| **Kullanıcı değeri** | İletişim hızı |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Canlıda (2026-11-20 06:30; BE `5a7e5b8e`, panel `944ac06f`; hiçbir klinikte açık değil, Claude API anahtarı girilene kadar kapalı) (önceki: sıra 3; BE `feature/ai-taslaklar`) (kullanıcı kararı 2026-11-19: ertelenen AI işleri sırayla yapılır; Claude API anahtarı girilene kadar kapalı çalışır; önceki karar 2026-10-30 pilottan sonra) |
| **Bağımlılıklar** | AI-009 |
| **Notlar** | Taslak statüsü |

### AI-004 — AI taburcu talimatı

| Alan | Değer |
|---|---|
| **Kimlik** | AI-004 |
| **Başlık** | AI taburcu talimatı |
| **Kategori** | AI |
| **Problem** | Taburcu/evde bakım talimatları tekrarlı yazılıyor |
| **Önerilen çözüm** | Taburcu veya evde bakım talimatı taslağı |
| **Kullanıcı değeri** | Zaman tasarrufu |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Canlıda (2026-11-20 06:30; BE `5a7e5b8e`, panel `944ac06f`; hiçbir klinikte açık değil, Claude API anahtarı girilene kadar kapalı) (önceki: sıra 3; BE `feature/ai-taslaklar`) (kullanıcı kararı 2026-11-19: ertelenen AI işleri sırayla yapılır; Claude API anahtarı girilene kadar kapalı çalışır; önceki karar 2026-10-30 pilottan sonra) |
| **Bağımlılıklar** | AI-009 |
| **Notlar** | Taslak statüsü |

### AI-005 — Speech-to-text

| Alan | Değer |
|---|---|
| **Kimlik** | AI-005 |
| **Başlık** | Speech-to-text |
| **Kategori** | AI |
| **Problem** | Muayene sırasında yazmak zaman alıyor |
| **Önerilen çözüm** | Konuşmayı metne dönüştürme değerlendirmesi |
| **Kullanıcı değeri** | Eller serbest not alma |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Ertelendi (kullanıcı kararı 2026-11-20: "o şuan için fuzuli masraf", gerekirse bakılacak). Önceki durum: Araştırılacak, sıra 6 (değerlendirme taslağı ürün dalı `docs/ai-005-ses-degerlendirme`): ayrı ücretli ses→yazı hizmeti gerekir, ücretli hesaplar ertelendi; önce değerlendirme (kullanıcı kararı 2026-11-19: ertelenen AI işleri sırayla yapılır; Claude API anahtarı girilene kadar kapalı çalışır; önceki karar 2026-10-30 pilottan sonra) |
| **Bağımlılıklar** | EXAM-001 |
| **Notlar** | → [AI roadmap Aşama 2](../ai/ai-roadmap.md). DaySmart STT penceresi gözlemlendi (~20 dk süre); teknik sağlayıcı doğrulanmadı. **v1.0 dışı aday**; premium/ileri faz → [IDEA-022](../research/ideas.md#idea-022--voice-assisted-clinical-documentation). Snippet sisteminden ayrı. Bağlamsal özet yan paneli (Summarize/SOAP summary) STT değildir → [AI-102](#ai-102--patient-summary), [AI-103](#ai-103--examination-assistant), [IDEA-008](../research/ideas.md#idea-008--embedded-ai-instead-of-separate-ai-module) |

### AI-006 — Doğal dille hasta kayıtlarında arama

| Alan | Değer |
|---|---|
| **Kimlik** | AI-006 |
| **Başlık** | Doğal dille hasta kayıtlarında arama |
| **Kategori** | AI |
| **Problem** | Yapılandırılmış arama karmaşık sorguları desteklemiyor |
| **Önerilen çözüm** | Doğal dil arama |
| **Kullanıcı değeri** | Hızlı kayıt bulma |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Canlıda (2026-11-20 06:30; BE `5a7e5b8e`, panel `944ac06f`; hiçbir klinikte açık değil, Claude API anahtarı girilene kadar kapalı) (önceki: sıra 5; BE ve FE `feature/ai-dogal-arama`) (kullanıcı kararı 2026-11-19: ertelenen AI işleri sırayla yapılır; Claude API anahtarı girilene kadar kapalı çalışır; önceki karar 2026-10-30 pilottan sonra) |
| **Bağımlılıklar** | — |
| **Notlar** | |

### AI-007 — AI kullanım kotası

| Alan | Değer |
|---|---|
| **Kimlik** | AI-007 |
| **Başlık** | AI kullanım kotası |
| **Kategori** | AI |
| **Problem** | AI maliyeti kontrolsüz artabilir |
| **Önerilen çözüm** | Tenant ve plan bazlı kullanım kotası |
| **Kullanıcı değeri** | Öngörülebilir maliyet |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Canlıda (2026-11-20 06:30; BE `5a7e5b8e`, panel `944ac06f`; hiçbir klinikte açık değil, Claude API anahtarı girilene kadar kapalı) (önceki: sıra 4; BE ve FE `feature/ai-kota`, migration `AddAiCredits`); kredi satışı ücretli ödeme canlıya açılınca. Kullanıcı kararı 2026-11-20: deneme süresinde hediye kredi yok (ADR-044 madde 5); dalda uygulandı `6bdee270` (kullanıcı kararı 2026-11-19: ertelenen AI işleri sırayla yapılır; Claude API anahtarı girilene kadar kapalı çalışır; önceki karar 2026-10-30 pilottan sonra) |
| **Bağımlılıklar** | — |
| **Notlar** | Claim ve abonelik planı ile sınırlandırılabilir |

### AI-008 — AI maliyet takibi

| Alan | Değer |
|---|---|
| **Kimlik** | AI-008 |
| **Başlık** | AI maliyet takibi |
| **Kategori** | AI |
| **Problem** | AI maliyeti görünür olmalı |
| **Önerilen çözüm** | Kullanım ve maliyet metrikleri |
| **Kullanıcı değeri** | Operasyonel kontrol |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Canlıda (2026-11-20 06:30; BE `5a7e5b8e`, panel `944ac06f`; hiçbir klinikte açık değil, Claude API anahtarı girilene kadar kapalı) (önceki: sıra 4, maliyet ekranı; `feature/ai-kota`) (kullanıcı kararı 2026-11-19: ertelenen AI işleri sırayla yapılır; Claude API anahtarı girilene kadar kapalı çalışır; önceki karar 2026-10-30 pilottan sonra) |
| **Bağımlılıklar** | AI-007 |
| **Notlar** | |

### AI-009 — AI çıktı onay akışı

| Alan | Değer |
|---|---|
| **Kimlik** | AI-009 |
| **Başlık** | AI çıktı onay akışı |
| **Kategori** | AI |
| **Problem** | AI çıktıları otomatik kayıt olmamalı |
| **Önerilen çözüm** | Taslak → kullanıcı inceleme → onay → kayıt |
| **Kullanıcı değeri** | Klinik güvenlik |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Canlıda (2026-11-20 06:30; BE `5a7e5b8e`, panel `944ac06f`; hiçbir klinikte açık değil, Claude API anahtarı girilene kadar kapalı) (önceki: sıra 2; BE `feature/ai-onay-akisi`) (kullanıcı kararı 2026-11-19: ertelenen AI işleri sırayla yapılır; Claude API anahtarı girilene kadar kapalı çalışır; önceki karar 2026-10-30 pilottan sonra) |
| **Bağımlılıklar** | — |
| **Notlar** | → [AI stratejisi](../ai/ai-strategy.md) |

### AI-010 — AI audit metadatası

| Alan | Değer |
|---|---|
| **Kimlik** | AI-010 |
| **Başlık** | AI audit metadatası |
| **Kategori** | AI |
| **Problem** | AI kullanımı izlenebilir olmalı |
| **Önerilen çözüm** | AI istek/yanıt audit kayıtları (hassas veri loglanmadan) |
| **Kullanıcı değeri** | Uyumluluk; sorun giderme |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Canlıda (2026-11-20 06:30; BE `5a7e5b8e`, panel `944ac06f`; hiçbir klinikte açık değil, Claude API anahtarı girilene kadar kapalı) (önceki: sıra 2; BE `feature/ai-onay-akisi`) (kullanıcı kararı 2026-11-19: ertelenen AI işleri sırayla yapılır; Claude API anahtarı girilene kadar kapalı çalışır; önceki karar 2026-10-30 pilottan sonra) |
| **Bağımlılıklar** | — |
| **Notlar** | Hassas klinik veriler normal loglara yazılmaz |

---

### Epic AI-100 — Embedded Clinical Intelligence

| Alan | Değer |
|---|---|
| **Kimlik** | AI-100 |
| **Başlık** | Embedded Clinical Intelligence |
| **Kategori** | AI (Epic) |
| **Açıklama** | Vetinity'de yapay zekâ ayrı bir modül veya sohbet ekranı olarak değil, kullanıcıların çalıştığı ekranların doğal bir parçası olarak konumlandırılır. AI, veri özetleme, doğal dil sorgulama, karar desteği ve iş akışı hızlandırma amacıyla kullanılır. Klinik kararın sorumluluğu her zaman veteriner hekime aittir. |
| **Öncelik** | P1 |
| **Durum** | Canlıda (2026-11-20 06:30; BE `5a7e5b8e`, panel `944ac06f`, [sürüm notu](../release-notes/2026-11-20-yapay-zeka-ve-kvkk.md)). Klinik başına kapalı başlar, talep üzerine açılır; canlıda Claude API anahtarı ve fon yok, gerçek AI isteği denenmedi. Önceki durum: ertelendi (2026-10-30), kotalı ek paket modeli ADR-044, TIER-013 |
| **Alt maddeler** | AI-101, AI-102, AI-103, AI-104, AI-105, AI-106, AI-107, AI-108 |
| **Notlar** | Bu Epic, E-vet Smart Plus'ın SmartAI yaklaşımı incelendikten sonra oluşturulmuştur. Ancak Vetinity'nin hedefi AI'ı ayrı bir ekran yerine ürünün tamamına gömülü şekilde sunmaktır. SmartAI'daki doğal dil sorgulama ve hasta özeti yaklaşımları ürün vizyonu için referans alınmış, ancak kapsam muayene, timeline ve klinik iş akışlarını kapsayacak şekilde genişletilmiştir. → [ADR-008](../decisions/ADR-008-embedded-ai-assistant.md), [AI stratejisi](../ai/ai-strategy.md) |

#### AI-101 — AI Business Copilot

| Alan | Değer |
|---|---|
| **Kimlik** | AI-101 |
| **Başlık** | AI Business Copilot |
| **Kategori** | AI |
| **Problem** | Klinik yöneticisi günlük işletme verilerine hızlı erişmek için birden fazla ekrana gitmek zorunda |
| **Önerilen çözüm** | Doğal dil ile işletme sorgulama: günlük ciro, bekleyen randevular, kritik stok, borç bakiyesi, günlük işletme özeti |
| **Kullanıcı değeri** | Dashboard ve raporlar arasında gezinmeden anlık işletme görünürlüğü |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Canlıda (2026-11-20 06:30; BE `5a7e5b8e`, panel `944ac06f`, [sürüm notu](../release-notes/2026-11-20-yapay-zeka-ve-kvkk.md)). Klinik başına kapalı başlar, talep üzerine açılır; canlıda Claude API anahtarı ve fon yok, gerçek AI isteği denenmedi. Önceki durum: ertelendi (2026-10-30), kotalı ek paket modeli ADR-044, TIER-013 |
| **Bağımlılıklar** | AI-100, AI-009 |
| **Notlar** | Gömülü yardımcı; ayrı sohbet ekranı değil. **Inventory Module:** DaySmart Inventory Alerts (low balance, expiring); item Actions low-balance threshold — operasyonel alert UI ayrı değerlendirme → [daysmart.md](../competitors/daysmart.md#inventory-alerts) |

#### AI-102 — Patient Summary

| Alan | Değer |
|---|---|
| **Kimlik** | AI-102 |
| **Başlık** | Patient Summary |
| **Kategori** | AI |
| **Problem** | Uzun hasta geçmişi muayene öncesi hızlıca taranamıyor |
| **Önerilen çözüm** | Hasta geçmişini tek ekranda özetle: önemli olaylar, kronik problemler, tekrarlayan hastalıklar, aşı geçmişi, operasyon geçmişi, laboratuvar trendleri |
| **Kullanıcı değeri** | Muayene öncesi hızlı klinik hazırlık |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Canlıda (2026-11-20 06:30; BE `5a7e5b8e`, panel `944ac06f`, [sürüm notu](../release-notes/2026-11-20-yapay-zeka-ve-kvkk.md)). Klinik başına kapalı başlar, talep üzerine açılır; canlıda Claude API anahtarı ve fon yok, gerçek AI isteği denenmedi. Önceki durum: ertelendi (2026-10-30), kotalı ek paket modeli ADR-044, TIER-013 |
| **Bağımlılıklar** | AI-100, AI-009, TIMELINE-001 |
| **Notlar** | AI-002 ile ilişkili; Epic kapsamında genişletilmiş hasta özeti. DaySmart sandbox observation (~28:13–35:25): hasta profilinde bağlamlı AI yan paneli; aktif hasta otomatik bağlam; Summarize aksiyonu; hasta geçmişi/SOAP/ilaçlar kapsamı; AI hata uyarısı. **v1.0 dışı aday**; insan doğrulaması → [AI-009](#ai-009--ai-çıktı-onay-akışı). Halüsinasyon/klinik güvenlik riski; kaynak kapsamı doğrulanmadı |

#### AI-103 — Examination Assistant

| Alan | Değer |
|---|---|
| **Kimlik** | AI-103 |
| **Başlık** | Examination Assistant |
| **Kategori** | AI |
| **Problem** | Muayene notları düzensiz, yapılandırılmamış veya iyileştirme gerektiriyor |
| **Önerilen çözüm** | Muayene notlarını düzenleme; yapısal özet oluşturma; hekimin notlarını iyileştirme |
| **Kullanıcı değeri** | Tutarlı ve okunabilir muayene kayıtları; zaman tasarrufu |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Canlıda (2026-11-20 06:30; BE `5a7e5b8e`, panel `944ac06f`, [sürüm notu](../release-notes/2026-11-20-yapay-zeka-ve-kvkk.md)). Klinik başına kapalı başlar, talep üzerine açılır; canlıda Claude API anahtarı ve fon yok, gerçek AI isteği denenmedi. Önceki durum: ertelendi (2026-10-30), kotalı ek paket modeli ADR-044, TIER-013 |
| **Bağımlılıklar** | AI-100, AI-009, EXAM-001 |
| **Notlar** | AI-001 ile ilişkili; muayene ekranına gömülü. DaySmart sandbox observation (~28:13–35:25): SOAP summary hazır aksiyonu; klinik kaynaklarla sınırlı özet adayı. Çıktı doğrulanmadan kayda geçmemeli → [AI-009](#ai-009--ai-çıktı-onay-akışı). **v1.0 dışı aday** |

#### AI-104 — Timeline Insights

| Alan | Değer |
|---|---|
| **Kimlik** | AI-104 |
| **Başlık** | Timeline Insights |
| **Kategori** | AI |
| **Problem** | Uzun timeline'da kritik değişimler manuel taramayla bulunuyor |
| **Önerilen çözüm** | Timeline içerisindeki önemli değişimleri otomatik işaretleme |
| **Kullanıcı değeri** | Hasta hikâyesindeki dönüm noktalarının hızlı fark edilmesi |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Canlıda (2026-11-20 06:30; BE `5a7e5b8e`, panel `944ac06f`, [sürüm notu](../release-notes/2026-11-20-yapay-zeka-ve-kvkk.md)). Klinik başına kapalı başlar, talep üzerine açılır; canlıda Claude API anahtarı ve fon yok, gerçek AI isteği denenmedi. Önceki durum: ertelendi (2026-10-30), kotalı ek paket modeli ADR-044, TIER-013 |
| **Bağımlılıklar** | AI-100, AI-009, TIMELINE-001 |
| **Notlar** | Tanı koymaz; önemli olay vurgusu |

#### AI-105 — Laboratory Summary

| Alan | Değer |
|---|---|
| **Kimlik** | AI-105 |
| **Başlık** | Laboratory Summary |
| **Kategori** | AI |
| **Problem** | Çok sayıda lab sonucu arasında anormal değerler hızlıca ayırt edilemiyor |
| **Önerilen çözüm** | Laboratuvar sonuçlarını özetleme; anormal değişimleri vurgulama |
| **Kullanıcı değeri** | Lab yorumlamasında hız; kritik değerlere odaklanma |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Canlıda (2026-11-20 06:30; BE `5a7e5b8e`, panel `944ac06f`, [sürüm notu](../release-notes/2026-11-20-yapay-zeka-ve-kvkk.md)). Klinik başına kapalı başlar, talep üzerine açılır; canlıda Claude API anahtarı ve fon yok, gerçek AI isteği denenmedi. Önceki durum: ertelendi (2026-10-30), kotalı ek paket modeli ADR-044, TIER-013 |
| **Bağımlılıklar** | AI-100, AI-009 |
| **Notlar** | Kesin tanı veya tedavi önerisi vermez; taslak özet. **Genişletme (kullanıcı kararı 2026-11-16, [ADR-049](../decisions/ADR-049-ilac-rehberi-ve-klinik-basvuru.md) açık karar 8):** hasta kaydına ve yapılandırılmış lab satırlarına (REF-001 Dilim 3) dayanan "Düşünülebilecek durumlar" ayırıcı tanı taslağı; her satırda dayandığı değer, uymayan bulgu ve eksik tetkik; "teşhis", olasılık ve yüzde yok; hekim onayı (AI-009). Pilotta doğruluk ölçülmeden tanıtıma girmez. Kural tabanlı "olası teşhis" ekranı yapılmaz |

#### AI-106 — Imaging Summary

| Alan | Değer |
|---|---|
| **Kimlik** | AI-106 |
| **Başlık** | Imaging Summary |
| **Kategori** | AI |
| **Problem** | Görüntüleme kayıtları arasında bağlam ve özet eksik |
| **Önerilen çözüm** | Röntgen / görüntüleme kayıtları için özet oluşturma |
| **Kullanıcı değeri** | Görüntüleme geçmişinin hızlı taranması |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Canlıda (2026-11-20 06:30; BE `5a7e5b8e`, panel `944ac06f`, [sürüm notu](../release-notes/2026-11-20-yapay-zeka-ve-kvkk.md)). Klinik başına kapalı başlar, talep üzerine açılır; canlıda Claude API anahtarı ve fon yok, gerçek AI isteği denenmedi. Önceki durum: ertelendi (2026-10-30), kotalı ek paket modeli ADR-044, TIER-013 |
| **Bağımlılıklar** | AI-100, AI-009, IMG-001 |
| **Notlar** | Tanı koymaz; yalnızca kayıt özeti |

#### AI-107 — Discharge Assistant

| Alan | Değer |
|---|---|
| **Kimlik** | AI-107 |
| **Başlık** | Discharge Assistant |
| **Kategori** | AI |
| **Problem** | Taburcu ve evde bakım talimatları tekrarlı ve zaman alıcı |
| **Önerilen çözüm** | Hasta sahibine uygun taburculuk ve bakım talimatı taslağı oluşturma |
| **Kullanıcı değeri** | İletişim hızı; tutarlı hasta sahibi bilgilendirmesi |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Canlıda (2026-11-20 06:30; BE `5a7e5b8e`, panel `944ac06f`, [sürüm notu](../release-notes/2026-11-20-yapay-zeka-ve-kvkk.md)). Klinik başına kapalı başlar, talep üzerine açılır; canlıda Claude API anahtarı ve fon yok, gerçek AI isteği denenmedi. Önceki durum: ertelendi (2026-10-30), kotalı ek paket modeli ADR-044, TIER-013 |
| **Bağımlılıklar** | AI-100, AI-009 |
| **Notlar** | AI-004 ile ilişkili; taslak statüsü |

#### AI-108 — Client Communication Assistant

| Alan | Değer |
|---|---|
| **Kimlik** | AI-108 |
| **Başlık** | Client Communication Assistant |
| **Kategori** | AI |
| **Problem** | SMS, WhatsApp ve e-posta taslakları manuel yazılıyor |
| **Önerilen çözüm** | SMS / WhatsApp / e-posta taslakları oluşturma |
| **Kullanıcı değeri** | Hasta sahibi iletişiminde hız |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Canlıda (2026-11-20 06:30; BE `5a7e5b8e`, panel `944ac06f`, [sürüm notu](../release-notes/2026-11-20-yapay-zeka-ve-kvkk.md)). Klinik başına kapalı başlar, talep üzerine açılır; canlıda Claude API anahtarı ve fon yok, gerçek AI isteği denenmedi. Önceki durum: ertelendi (2026-10-30), kotalı ek paket modeli ADR-044, TIER-013 |
| **Bağımlılıklar** | AI-100, AI-009, INT-003, INT-004 |
| **Notlar** | Gönderim kullanıcı onayı ile; trial'da gerçek gönderim kısıtlanabilir |

---

## APPT — Online booking ve randevu talepleri

> **Kaynak:** [DaySmart Vet — 2026-08-02 benchmark](../competitors/daysmart.md#2026-08-02--randevu-online-booking-ve-petcare-akışı)  
> **Not:** Online booking v1.0 Release Blocker değildir. SMS, WhatsApp, depozito ve widget ilk faza çekilmemiştir.

### APPT-001 — Kliniğe özel online randevu sayfası

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-001 |
| **Başlık** | Kliniğe özel online randevu sayfası |
| **Kategori** | Online booking |
| **Problem** | Hasta sahibi klinik dışı kanallardan randevu almak zorunda kalabilir |
| **Önerilen çözüm** | Klinik markasına ait public online randevu arayüzü |
| **Kullanıcı değeri** | 7/24 talep; klinik telefon yükü azalır |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): ADR-042 online randevu talebi ve bildirim merkezi; migration `AddOnlineAppointmentRequestsAndNotifications`, izin `AppointmentRequests.Manage` |
| **Bağımlılıklar** | APPT-002, APPT-009 |
| **Notlar** | → [IDEA-010](../research/ideas.md#idea-010--clinic-branded-online-booking) |

### APPT-002 — Klinik bazlı benzersiz randevu bağlantısı

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-002 |
| **Başlık** | Klinik bazlı benzersiz randevu bağlantısı |
| **Kategori** | Online booking |
| **Problem** | Her klinik için paylaşılabilir tek giriş noktası gerekir |
| **Önerilen çözüm** | Tenant/klinik bazlı benzersiz URL veya token |
| **Kullanıcı değeri** | Web sitesi, sosyal medya ve QR ile paylaşım |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): ADR-042 online randevu talebi ve bildirim merkezi; migration `AddOnlineAppointmentRequestsAndNotifications`, izin `AppointmentRequests.Manage` |
| **Bağımlılıklar** | — |
| **Notlar** | Widget/iframe öncesi minimum entegrasyon |

### APPT-003 — Hasta sahibi kayıtlı hayvan seçimi

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-003 |
| **Başlık** | Hasta sahibi kayıtlı hayvan seçimi |
| **Kategori** | Online booking |
| **Problem** | Yanlış hayvan için talep oluşabilir |
| **Önerilen çözüm** | Oturum/kimlik sonrası kayıtlı hayvan listesinden seçim |
| **Kullanıcı değeri** | Doğru hasta bağlamı |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): ADR-042 online randevu talebi ve bildirim merkezi; migration `AddOnlineAppointmentRequestsAndNotifications`, izin `AppointmentRequests.Manage` |
| **Bağımlılıklar** | APPT-001 |
| **Notlar** | Kimlik modeli araştırılacak |

### APPT-004 — Online akışta yeni hayvan ekleme

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-004 |
| **Başlık** | Online akışta yeni hayvan ekleme |
| **Kategori** | Online booking |
| **Problem** | Yeni hayvan için akıştan çıkmak gerekir |
| **Önerilen çözüm** | Online booking içinde minimal hayvan oluşturma |
| **Kullanıcı değeri** | Kesintisiz talep |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): ADR-042 online randevu talebi ve bildirim merkezi; migration `AddOnlineAppointmentRequestsAndNotifications`, izin `AppointmentRequests.Manage` |
| **Bağımlılıklar** | APPT-003 |
| **Notlar** | → [IDEA-009](../research/ideas.md#idea-009--context-preserving-inline-entity-creation) |

### APPT-005 — Tanımlanabilir randevu nedenleri

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-005 |
| **Başlık** | Tanımlanabilir randevu nedenleri |
| **Kategori** | Online booking |
| **Problem** | Serbest metin talepler standartlaşmaz |
| **Önerilen çözüm** | Klinik yapılandırılabilir ziyaret nedeni listesi |
| **Kullanıcı değeri** | Doğru süre, kaynak ve iş akışı eşleşmesi |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): ADR-042 online randevu talebi ve bildirim merkezi; migration `AddOnlineAppointmentRequestsAndNotifications`, izin `AppointmentRequests.Manage` |
| **Bağımlılıklar** | — |
| **Notlar** | Equine vb. segmentler target-markets ile uyumlu değerlendirilmeli. **Settings Module:** Appointment Types = workflow preset (medical note, bundle, forms, reminders, eligibility) — metadata-only değil — → [daysmart.md](../competitors/daysmart.md#settings-appointment-types) |

### APPT-006 — Randevu nedeni varsayılan süre

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-006 |
| **Başlık** | Randevu nedeni varsayılan süre |
| **Kategori** | Online booking |
| **Problem** | Yanlış slot süresi takvim çakışması yaratır |
| **Önerilen çözüm** | Neden bazlı varsayılan süre yapılandırması |
| **Kullanıcı değeri** | Doğru müsaitlik hesabı |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Düşük |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): ADR-042 online randevu talebi ve bildirim merkezi; migration `AddOnlineAppointmentRequestsAndNotifications`, izin `AppointmentRequests.Manage` |
| **Bağımlılıklar** | APPT-005 |
| **Notlar** | DaySmart sandbox: randevu türü varsayılan süre taşıyor (ör. 15 dk wellness). **Settings Module:** Appointment Types — Name, Duration, Color, Book Online, Pre-visit Confirmation, Default, Rules; workflow preset (medical note, bundle, forms, reminders, eligibility species/weight/age) — → [daysmart.md](../competitors/daysmart.md#settings-appointment-types). **E-Vet SMART:** Yeni Randevu **Süre (dk)**; 30 dk slot ızgarası — kapasite kuralları **TBD** → [e-vet.md](../competitors/e-vet.md#randevular). Global Takvim Düzenle / **+ Yeni Randevu** **Süre (dk)** — slot ızgarası **gözlemlenmedi** → [e-vet.md](../competitors/e-vet.md#mevcut-randevu--düzenle-modal) |

### APPT-007 — Neden ile hekim/kaynak eşleştirmesi

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-007 |
| **Başlık** | Neden ile hekim/kaynak eşleştirmesi |
| **Kategori** | Online booking |
| **Problem** | Her neden her hekime uygun değildir |
| **Önerilen çözüm** | Randevu nedeni → uygun hekim/kaynak kuralları |
| **Kullanıcı değeri** | Daha az red; doğru yönlendirme |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): ADR-042 online randevu talebi ve bildirim merkezi; migration `AddOnlineAppointmentRequestsAndNotifications`, izin `AppointmentRequests.Manage` |
| **Bağımlılıklar** | APPT-005, APPT-025 |
| **Notlar** | → [IDEA-014](../research/ideas.md#idea-014--configurable-scheduling-resources) |

### APPT-008 — Yalnızca müsait gün ve saatler

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-008 |
| **Başlık** | Yalnızca müsait gün ve saatler |
| **Kategori** | Online booking |
| **Problem** | Uyumsuz slot talebi operasyonel yük |
| **Önerilen çözüm** | Müsaitlik motoru ile filtrelenmiş slot listesi |
| **Kullanıcı değeri** | Hızlı self-service; daha az red |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): ADR-042 online randevu talebi ve bildirim merkezi; migration `AddOnlineAppointmentRequestsAndNotifications`, izin `AppointmentRequests.Manage` |
| **Bağımlılıklar** | APPT-006, APPT-007 |
| **Notlar** | → [IDEA-012](../research/ideas.md#idea-012--availability-only-booking), [PATTERN-009](../research/patterns.md#pattern-009--availability-driven-self-service) |

### APPT-009 — Randevu talebi oluşturma

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-009 |
| **Başlık** | Randevu talebi oluşturma |
| **Kategori** | Online booking |
| **Problem** | Online self-service kesin randevu riski |
| **Önerilen çözüm** | Hasta sahibi talep kaydı; klinik onayı bekleyen durum |
| **Kullanıcı değeri** | Klinik kontrolü korunur |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): ADR-042 online randevu talebi ve bildirim merkezi; migration `AddOnlineAppointmentRequestsAndNotifications`, izin `AppointmentRequests.Manage` |
| **Bağımlılıklar** | APPT-001, APPT-008 |
| **Notlar** | Doğrudan onaylı randevu zorunlu değil → [PATTERN-008](../research/patterns.md#pattern-008--request-to-confirmation-workflow) |

### APPT-010 — Bekleyen randevu talepleri kuyruğu

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-010 |
| **Başlık** | Bekleyen randevu talepleri kuyruğu |
| **Kategori** | Online booking |
| **Problem** | Talepler takvimde kaybolabilir |
| **Önerilen çözüm** | Ayrı inceleme kuyruğu listesi |
| **Kullanıcı değeri** | Resepsiyon/ekip için net iş listesi |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): ADR-042 online randevu talebi ve bildirim merkezi; migration `AddOnlineAppointmentRequestsAndNotifications`, izin `AppointmentRequests.Manage` |
| **Bağımlılıklar** | APPT-009 |
| **Notlar** | → [IDEA-011](../research/ideas.md#idea-011--appointment-request-review-queue) |

### APPT-011 — Kabul, reddet, yeniden planla

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-011 |
| **Başlık** | Kabul, reddet, yeniden planla |
| **Kategori** | Online booking |
| **Problem** | Talep işleme aksiyonları dağınık olabilir |
| **Önerilen çözüm** | Accept / Reject / Reschedule / History aksiyon seti |
| **Kullanıcı değeri** | Standart operasyonel akış |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): ADR-042 online randevu talebi ve bildirim merkezi; migration `AddOnlineAppointmentRequestsAndNotifications`, izin `AppointmentRequests.Manage` |
| **Bağımlılıklar** | APPT-010 |
| **Notlar** | Yetki modeli değerlendirilmeli |

### APPT-012 — Onay ve red mesaj şablonları

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-012 |
| **Başlık** | Onay ve red mesaj şablonları |
| **Kategori** | Online booking |
| **Problem** | Her kabul/redde sıfırdan mesaj yazımı |
| **Önerilen çözüm** | Şablon + önizleme; isteğe bağlı düzenleme |
| **Kullanıcı değeri** | Hız ve tutarlılık |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): ADR-042 online randevu talebi ve bildirim merkezi; migration `AddOnlineAppointmentRequestsAndNotifications`, izin `AppointmentRequests.Manage` |
| **Bağımlılıklar** | APPT-011, APPT-013 |
| **Notlar** | → [IDEA-013](../research/ideas.md#idea-013--template-based-appointment-communications), [PATTERN-011](../research/patterns.md#pattern-011--template-first-communication). **Settings Module:** Email Defaults — event/workflow template binding (Appointment Accept/Confirmation/Decline/Reminder, Invoice, Labs, Medical Note vb.) — → [daysmart.md](../competitors/daysmart.md#settings-email-defaults) |

### APPT-013 — E-posta bildirimleri

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-013 |
| **Başlık** | E-posta bildirimleri |
| **Kategori** | Online booking |
| **Problem** | Talep/kabul/red sonrası hasta sahibi bilgilendirilmeyebilir |
| **Önerilen çözüm** | Onay, red, hatırlatma e-postaları |
| **Kullanıcı değeri** | Şeffaf iletişim |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): ADR-042 online randevu talebi ve bildirim merkezi; migration `AddOnlineAppointmentRequestsAndNotifications`, izin `AppointmentRequests.Manage` |
| **Bağımlılıklar** | APPT-012 |
| **Notlar** | Trial'da gerçek gönderim kısıtlanabilir. **Canlı sandbox — Boarding:** reservation event → otomatik transactional e-posta; unsubscribe footer — SMS/Mail altyapı ilişkisi **doğrulanmadı** → [daysmart.md](../competitors/daysmart.md#notification-flow). **Canlı sandbox — Reminders:** Resend selected toplu yeniden gönderim; Last Sent sütunu; Export print/download — → [daysmart.md](../competitors/daysmart.md#actions) |

### APPT-014 — Randevu hatırlatma tercihleri

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-014 |
| **Başlık** | Randevu hatırlatma tercihleri |
| **Kategori** | Online booking |
| **Problem** | Hatırlatma zamanı ve kanalı standart değil |
| **Önerilen çözüm** | Gün/kanal tercihi; devre dışı bırakma |
| **Kullanıcı değeri** | No-show azaltma |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-30): sahip portaldan hatırlatmaları kapatıp açar (KVKK Ret varken açamaz) |
| **Bağımlılıklar** | APPT-013 |
| **Notlar** | Klinik içi randevu oluşturmada da geçerli olabilir. Default reminder/confirmation clinic policy — → [daysmart.md](../competitors/daysmart.md#config-observed-rows). Pre-visit workflow — → [CHECKIN-002](#checkin-002--check-in-sırasında-medical-note-şablonu), [PORTAL-005](#portal-005--dijital-onam-ve-imza). Reminder ≠ Task |

### APPT-015 — Bildirim merkezi

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-015 |
| **Başlık** | Bildirim merkezi |
| **Kategori** | Online booking |
| **Problem** | Geçici toast sonrası olay kaybolur |
| **Önerilen çözüm** | Kalıcı bildirim listesi, rozet, tür filtresi |
| **Kullanıcı değeri** | Operasyonel olayların kaçmaması |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): ADR-042 online randevu talebi ve bildirim merkezi; migration `AddOnlineAppointmentRequestsAndNotifications`, izin `AppointmentRequests.Manage` |
| **Bağımlılıklar** | APPT-009 |
| **Notlar** | → [IDEA-015](../research/ideas.md#idea-015--real-time-operational-notification-center). **DaySmart (observed):** bell drawer ~30 gün — → [daysmart.md](../competitors/daysmart.md#platform-notification-center). Notification ≠ Task; notification→task workflow ayrı — → [IDEA-015](../research/ideas.md#idea-015--real-time-operational-notification-center) |

### APPT-016 — Takvimde filtrelenebilir pending görünüm

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-016 |
| **Başlık** | Takvimde filtrelenebilir pending görünüm |
| **Kategori** | Online booking |
| **Problem** | Pending talepler takvimi yoğunlaştırabilir |
| **Önerilen çözüm** | Pending durum + filtre/gizleme seçenekleri |
| **Kullanıcı değeri** | Yoğun kliniklerde okunabilir takvim |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): ADR-042 online randevu talebi ve bildirim merkezi; migration `AddOnlineAppointmentRequestsAndNotifications`, izin `AppointmentRequests.Manage` |
| **Bağımlılıklar** | APPT-009, APPT-010 |
| **Notlar** | Kuyruk ile birlikte değerlendirilmeli |

### APPT-017 — Inline müşteri oluşturma (klinik içi)

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-017 |
| **Başlık** | Inline müşteri oluşturma (klinik içi) |
| **Kategori** | Online booking |
| **Problem** | Randevu sırasında müşteri bulunamazsa akış kopar |
| **Önerilen çözüm** | Takvim/randevu akışında hızlı müşteri oluşturma |
| **Kullanıcı değeri** | Kesintisiz klinik randevu girişi |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): satır içi müşteri/hasta oluşturma vardı; arama metni hızlı forma taşınır |
| **Bağımlılıklar** | — |
| **Notlar** | Normal müşteri CRUD korunur → [PATTERN-007](../research/patterns.md#pattern-007--context-preserving-creation). **Clients Module:** Client List (A–Z, Pets, Status); Client Dashboard analytics P3 — → [daysmart.md](../competitors/daysmart.md#client-dashboard--client-list). **Boarding reservation:** Add Client — [daysmart.md](../competitors/daysmart.md#new-reservation) |

### APPT-018 — Inline hasta oluşturma (klinik içi)

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-018 |
| **Başlık** | Inline hasta oluşturma (klinik içi) |
| **Kategori** | Online booking |
| **Problem** | Randevu sırasında hasta bulunamazsa akış kopar |
| **Önerilen çözüm** | Seçili müşteriye bağlı hızlı hasta oluşturma |
| **Kullanıcı değeri** | Kesintisiz klinik randevu girişi |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): satır içi müşteri/hasta oluşturma vardı; arama metni hızlı forma taşınır |
| **Bağımlılıklar** | APPT-017 |
| **Notlar** | Progressive disclosure ile minimal alan seti değerlendirilmeli. DaySmart sandbox: iç içe modal — drawer/stepper tercih edilmeli. **Patients Module:** Patient List status (Active/Inactive/Deceased+date); Edit Profile demographics; Sex display birleşik (liste) vs ayrı (header) — domain model kopyalanmamalı. Yaş/birthdate SOT **doğrulanmadı** → [daysmart.md](../competitors/daysmart.md#sandbox--patients-module) |

### APPT-019 — Oluşturulan kaydın randevu bağlamına geri bağlanması

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-019 |
| **Başlık** | Oluşturulan kaydın randevu bağlamına geri bağlanması |
| **Kategori** | Online booking |
| **Problem** | Inline oluşturma sonrası seçim kaybolabilir |
| **Önerilen çözüm** | Yeni müşteri/hasta otomatik randevu formuna atanır |
| **Kullanıcı değeri** | Duplicate giriş önlenir |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin; main'e 2026-10-30, origin'e 2026-11-04): satır içi müşteri/hasta oluşturma vardı; arama metni hızlı forma taşınır |
| **Bağımlılıklar** | APPT-017, APPT-018 |
| **Notlar** | → [Product Principles — Minimize Duplicate Data Entry](../vision/product-principles.md) |

### APPT-020 — Kopyalanabilir HTML randevu butonu

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-020 |
| **Başlık** | Kopyalanabilir HTML randevu butonu |
| **Kategori** | Online booking |
| **Problem** | Klinik web sitesine entegrasyon zor |
| **Önerilen çözüm** | Book Appointment HTML snippet |
| **Kullanıcı değeri** | Hızlı web entegrasyonu |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Düşük |
| **Durum** | Geliştirildi (2026-11-09): main'de BE `f80ef4f2`, FE `d1b5cb02`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). Ayarlar > Online randevu > Sitenize ekleyin: satır içi stilli, erişilebilir "Online randevu al" bağlantısı, kopyala ve önizleme; `?kaynak=dis-site` (Talepler'de "Dış site"). Her pakette |
| **Bağımlılıklar** | APPT-001, APPT-002 |
| **Notlar** | — |

### APPT-021 — iframe embed kodu

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-021 |
| **Başlık** | iframe embed kodu |
| **Kategori** | Online booking |
| **Problem** | Bazı klinikler tam sayfa yönlendirme istemez |
| **Önerilen çözüm** | iframe embed snippet |
| **Kullanıcı değeri** | Site içi deneyim |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (2026-11-09): main'de BE `f80ef4f2`, FE `d1b5cb02`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). Başlıklı iframe ve yükseklik betiği; gömülüyken üst başlık yok, belgeler yeni sekmede. Yalnız `/randevu/*` gömülebilir; portal çerçevede diğer sayfaları çizmez (sözleşme §15). E-posta kodu gönderimi çerçevede denenmedi |
| **Bağımlılıklar** | APPT-001 |
| **Notlar** | Güvenlik ve responsive davranış değerlendirilmeli |

### APPT-022 — Klinik logo ve renk özelleştirmesi

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-022 |
| **Başlık** | Klinik logo ve renk özelleştirmesi |
| **Kategori** | Online booking |
| **Problem** | Generic booking sayfası marka güveni düşürür |
| **Önerilen çözüm** | Logo, renk ve temel marka alanları |
| **Kullanıcı değeri** | Klinik markası korunur |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (2026-11-09): main'de BE `f80ef4f2`, FE `d1b5cb02`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). Logo ve ana renk kliniğin yayındaki sitesinden (ADR-045), ikinci yükleme alanı yok; kontrastı yetmeyen renk uygulanmaz; sitesi olmayan klinikte varsayılan görünüm. Tarayıcıda görülmedi |
| **Bağımlılıklar** | APPT-001 |
| **Notlar** | — |

### APPT-023 — SMS bildirimleri

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-023 |
| **Başlık** | SMS bildirimleri |
| **Kategori** | Online booking |
| **Problem** | E-posta tek başına yetersiz kalabilir |
| **Önerilen çözüm** | Onay/hatırlatma SMS kanalı |
| **Kullanıcı değeri** | Daha yüksek ulaşılabilirlik |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Planlandı |
| **Bağımlılıklar** | APPT-013, INT-003 |
| **Notlar** | İlk faz zorunluluğu değil; trial kısıtı. **Canlı sandbox — Reminders:** Type SMS (Text) reminder listesi ve Edit Reminder'da seçenek; Filter Types çoklu seçim — → [daysmart.md](../competitors/daysmart.md#reminders-detail-ana-tablo) |

### APPT-024 — Randevu talebi geçmişi ve denetim izi

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-024 |
| **Başlık** | Randevu talebi geçmişi ve denetim izi |
| **Kategori** | Online booking |
| **Problem** | Kabul/red kararları izlenemeyebilir |
| **Önerilen çözüm** | Talep durum geçmişi ve audit metadata |
| **Kullanıcı değeri** | Hesap verebilirlik |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Yayında (2026-11-22): talep ayrıntısında durum geçmişi ve oluşan randevu satırı. Randevudan talebe geri bağlantı ve portal "taleplerim" geçmişi kapsam dışı |
| **Bağımlılıklar** | APPT-011 |
| **Notlar** | DaySmart sandbox — Census satırından Appointment History: gözlemlenen örnekte created olayı, zaman ve kullanıcı; tam randevu yaşam döngüsü **doğrulanmadı** → [daysmart.md](../competitors/daysmart.md#appointment-history) |

### APPT-025 — Kaynak bazlı takvim

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-025 |
| **Başlık** | Kaynak bazlı takvim |
| **Kategori** | Online booking |
| **Problem** | Yalnızca hekim kolonu yetersiz kalabilir |
| **Önerilen çözüm** | Hekim, oda, walk-in, ekipman kolonları |
| **Kullanıcı değeri** | Gerçekçi planlama |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | 1. dilim yayında (2026-11-22) — [ADR-053](../decisions/ADR-053-kaynak-bazli-takvim.md) kabul edildi; sonraki dilimler ADR'de |
| **Bağımlılıklar** | — |
| **Notlar** | → [PATTERN-012](../research/patterns.md#pattern-012--configurable-resource-calendar). DaySmart sandbox: gün/hafta, hekim + Tech Appts kolonları, All Columns, boş hücre → randevu modalı — sandbox gözlemi. **Canlı sandbox — Boarding:** oda-kaynak timeline; Max:N kapasite; gün/hafta/ay — **doğrulanmadı** → [daysmart.md](../competitors/daysmart.md#reservation-calendar). **E-Vet SMART:** Yeni Randevu — Bölüm + Veteriner seçimi; slot ızgarası — → [e-vet.md](../competitors/e-vet.md#randevular). Global **Randevular** Ay/Hafta/Gün + Bölüm/Veteriner filtre — → [e-vet.md](../competitors/e-vet.md#randevular--global-calendar) |

### APPT-026 — Kayıtlı filtreler ve talep görünüm tercihleri

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-026 |
| **Başlık** | Kayıtlı filtreler ve talep görünüm tercihleri |
| **Kategori** | Online booking |
| **Problem** | Tekrarlayan filtreleme yükü |
| **Önerilen çözüm** | Kayıtlı takvim/kuyruk filtreleri |
| **Kullanıcı değeri** | Kişisel verimlilik |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Düşük |
| **Durum** | Canlıda (kısmen): kayıtlı filtreler randevu takviminde ve talep listesinde (2026-11-20 20:28, panel `d5edb75a`; sözleşme BE `98a19316`); talep görünüm tercihlerinin geri kalanı doğrulanmadı. Önceki durum: Planlandı |
| **Bağımlılıklar** | APPT-010, APPT-016 |
| **Notlar** | — |

### APPT-027 — JavaScript booking widget

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-027 |
| **Başlık** | JavaScript booking widget |
| **Kategori** | Online booking |
| **Problem** | iframe dışı esnek entegrasyon |
| **Önerilen çözüm** | JS embed widget |
| **Kullanıcı değeri** | Gelişmiş site entegrasyonu |
| **Öncelik** | P3 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Araştırılacak |
| **Bağımlılıklar** | APPT-021 |
| **Notlar** | İlk sürüm zorunluluğu değil |

### APPT-028 — Online depozito

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-028 |
| **Başlık** | Online depozito |
| **Kategori** | Online booking |
| **Problem** | No-show riski |
| **Önerilen çözüm** | Randevu nedeni bazlı depozito tahsilatı |
| **Kullanıcı değeri** | Klinik korunması |
| **Öncelik** | P3 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Araştırılacak |
| **Bağımlılıklar** | APPT-005, INT-006 |
| **Notlar** | → [IDEA-016](../research/ideas.md#idea-016--deposit-aware-appointment-types) |

### APPT-029 — Depozito iade ve iptal politikaları

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-029 |
| **Başlık** | Depozito iade ve iptal politikaları |
| **Kategori** | Online booking |
| **Problem** | Depozito operasyonel belirsizlik |
| **Önerilen çözüm** | İptal/iade kural yapılandırması |
| **Kullanıcı değeri** | Şeffaf hasta sahibi deneyimi |
| **Öncelik** | P3 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Araştırılacak |
| **Bağımlılıklar** | APPT-028 |
| **Notlar** | — |

### APPT-030 — WhatsApp bildirimleri

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-030 |
| **Başlık** | WhatsApp bildirimleri |
| **Kategori** | Online booking |
| **Problem** | Türkiye'de WhatsApp tercih edilir |
| **Önerilen çözüm** | Onay/hatırlatma WhatsApp kanalı |
| **Kullanıcı değeri** | Yüksek ulaşılabilirlik |
| **Öncelik** | P3 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Kısmen canlıda (2026-12-01): hatırlatma WhatsApp'tan tek tık ve otomatik (INT-004); onay kanalı yok |
| **Bağımlılıklar** | APPT-013, INT-004 |
| **Notlar** | İlk faz dışı |

### APPT-031 — Google Calendar senkronizasyonu

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-031 |
| **Başlık** | Google Calendar senkronizasyonu |
| **Kategori** | Online booking |
| **Problem** | Hekim kişisel takviminde görünmez |
| **Önerilen çözüm** | Google Calendar sync |
| **Kullanıcı değeri** | Kişisel planlama uyumu |
| **Öncelik** | P3 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Araştırılacak |
| **Bağımlılıklar** | — |
| **Notlar** | — |

### APPT-032 — .ics / Apple Calendar / Outlook desteği

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-032 |
| **Başlık** | .ics / Apple Calendar / Outlook desteği |
| **Kategori** | Online booking |
| **Problem** | Takvim dışa aktarım ihtiyacı |
| **Önerilen çözüm** | .ics export veya abonelik |
| **Kullanıcı değeri** | Evrensel takvim uyumu |
| **Öncelik** | P3 |
| **Tahmini zorluk** | Orta |
| **Durum** | Araştırılacak |
| **Bağımlılıklar** | — |
| **Notlar** | — |

### APPT-033 — QR kod ile randevu sayfası

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-033 |
| **Başlık** | QR kod ile randevu sayfası |
| **Kategori** | Online booking |
| **Problem** | Fiziksel klinikte hızlı erişim |
| **Önerilen çözüm** | APPT-002 URL için QR üretimi |
| **Kullanıcı değeri** | Resepsiyon/klinik içi self-service |
| **Öncelik** | P3 |
| **Tahmini zorluk** | Düşük |
| **Durum** | Planlandı |
| **Bağımlılıklar** | APPT-002 |
| **Notlar** | — |

### APPT-034 — Mini klinik sayfası

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-034 |
| **Başlık** | Mini klinik sayfası |
| **Kategori** | Online booking |
| **Problem** | Web sitesi olmayan klinikler entegre olamaz |
| **Önerilen çözüm** | Vetinity barındırmalı basit klinik landing + booking |
| **Kullanıcı değeri** | Dijital varlık + randevu tek yerde |
| **Öncelik** | P3 |
| **Tahmini zorluk** | Orta |
| **Durum** | Ertelendi (TIER-002 kapsamına alındı, 2026-11-06) |
| **Bağımlılıklar** | APPT-001 |
| **Notlar** | Yerine geçen madde: TIER-002 |

### APPT-035 — AI destekli uygun saat önerisi

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-035 |
| **Başlık** | AI destekli uygun saat önerisi |
| **Kategori** | Online booking |
| **Problem** | Slot seçimi hasta sahibi için zor olabilir |
| **Önerilen çözüm** | Bağlamsal slot önerisi (taslak/yardımcı) |
| **Kullanıcı değeri** | Daha hızlı booking |
| **Öncelik** | P3 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Araştırılacak |
| **Bağımlılıklar** | APPT-008, AI-009 |
| **Notlar** | Klinik karar hekimde; otomatik kesinleştirme yok |

### APPT-036 — Provider seçimlerinde uygunluk ve rol filtresi

| Alan | Değer |
|---|---|
| **Kimlik** | APPT-036 |
| **Başlık** | Provider seçimlerinde uygunluk ve rol filtresi |
| **Kategori** | Online booking |
| **Problem** | Provider/hekim atama alanlarında uygun olmayan kullanıcılar listelenirse veri kalitesi ve güven düşer; sorun yalnızca randevuya özgü değildir |
| **Önerilen çözüm** | Tüm provider seçimlerinde (Assign To, Primary Provider, muayene sağlayıcısı vb.) ortak uygunluk politikası: yalnızca aktif klinik üyeleri; yalnızca klinik hizmet sağlayıcısı/provider olarak yetkilendirilmiş kullanıcılar; mevcut klinik bağlamı; pasif kullanıcılar ve başka klinikteki kullanıcılar dışlanır; rol adı yerine capability/permission veya provider niteliği esas alınır |
| **Kullanıcı değeri** | Doğru atama; tutarlı seçim listeleri; rol netliği |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Kısmen geliştirildi (main, 2026-10-24 kod incelemesi): geliş diyaloğunda hekim süzgeci var; tüm sağlayıcı seçimlerinde ortak politika doğrulanmadı |
| **Bağımlılıklar** | APPT-007 |
| **Notlar** | APPT kapsamında kayıtlı; randevu, hasta, muayene ve diğer klinik kayıtlarındaki provider seçimlerine uygulanır. DaySmart sandbox: veteriner olmayan hesap listede göründü — sandbox konfigürasyonu veya provider ataması doğrulanmadı; kesin yetkilendirme hatası iddiası yok |

---

## INT — Entegrasyonlar

### INT-001 — Laboratuvar cihazı entegrasyonu araştırması

| Alan | Değer |
|---|---|
| **Kimlik** | INT-001 |
| **Başlık** | Laboratuvar cihazı entegrasyonu araştırması |
| **Kategori** | Entegrasyon |
| **Problem** | Manuel lab sonuç girişi yavaş |
| **Önerilen çözüm** | Cihaz partner ve protokol araştırması |
| **Kullanıcı değeri** | Otomatik sonuç aktarımı |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Araştırıldı; uygulama [ADR-059](../decisions/ADR-059-cihaz-entegrasyonu-klinik-koprusu.md) ile INT-009…INT-014'te (2026-12-04) |
| **Bağımlılıklar** | — |
| **Notlar** | Paket (2026-11-06, ADR-035): cihaz ve IDEXX entegrasyonu Kurumsal; üretici tarafı gerekir. **Canlı sandbox — Patients Module:** Patients > Labs clinic worklist (Lab Vendor, integration status); patient History > Labs ayrı scope — **P3** MVP dışı → [daysmart.md](../competitors/daysmart.md#clinic-wide-labs--images--rx-requests--custom-diagnoses--analytics) |

### INT-002 — Dijital röntgen entegrasyonu araştırması

| Alan | Değer |
|---|---|
| **Kimlik** | INT-002 |
| **Başlık** | Dijital röntgen entegrasyonu araştırması |
| **Kategori** | Entegrasyon |
| **Problem** | Manuel röntgen yükleme verimsiz |
| **Önerilen çözüm** | Dijital röntgen cihaz entegrasyonu araştırması |
| **Kullanıcı değeri** | Doğrudan görüntü aktarımı |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Araştırıldı; uygulama [ADR-059](../decisions/ADR-059-cihaz-entegrasyonu-klinik-koprusu.md) ile INT-009…INT-014'te (2026-12-04) |
| **Bağımlılıklar** | IMG-001 |
| **Notlar** | Temel dosya yönetiminden ayrı seviye |

### INT-009 — Vetinity Köprü (klinik cihaz köprüsü)

| Alan | Değer |
|---|---|
| **Kimlik** | INT-009 |
| **Başlık** | Vetinity Köprü (klinik cihaz köprüsü) |
| **Kategori** | Entegrasyon |
| **Problem** | Bulut sunucu klinik ağındaki cihazlara erişemez; sonuçlar elle yazılıyor |
| **Önerilen çözüm** | Kliniğe kurulan Windows servisi: DICOM, HL7 MLLP, ham TCP ve HTTP dinleyicileri, yerel çevrimdışı kuyruk, yalnız giden HTTPS. Panelden köprü kaydı, döndürülebilir/iptal edilebilir anahtar, durum (son görülme, kuyruk, hata) |
| **Kullanıcı değeri** | Cihaz sonuçları kendiliğinden hasta kartına düşer |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Geliştiriliyor (2026-12-04), dal `feature/cihaz-entegrasyonu` (backend+köprü, panel); main'e birleşmedi |
| **Bağımlılıklar** | — |
| **Notlar** | [ADR-059](../decisions/ADR-059-cihaz-entegrasyonu-klinik-koprusu.md) K1–K3, K8–K11. Kurulum paketi imzasız (kod imzalama masrafı ertelendi). Paket özelliği `DeviceIntegration`, pilot boyunca tüm paketlerde açık; ücret kararı yok. Sözleşme backend `docs/DEVICE_INTEGRATION_API_CONTRACT.md` |

### INT-010 — Hasvet VH3 hemogram bağlantısı (HL7)

| Alan | Değer |
|---|---|
| **Kimlik** | INT-010 |
| **Başlık** | Hasvet VH3 hemogram bağlantısı (HL7) |
| **Kategori** | Entegrasyon |
| **Problem** | Hemogram sonuçları elle yazılıyor |
| **Önerilen çözüm** | Köprüde HL7 v2 MLLP dinleyici ve istemci; ORU^R01 değerleri lab değer satırı olur, ham mesaj saklanır |
| **Kullanıcı değeri** | Hemogram değerleri ve referans aralıkları otomatik gelir |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştiriliyor (2026-12-04), dal `feature/cihaz-entegrasyonu` (backend+köprü, panel); main'e birleşmedi |
| **Bağımlılıklar** | INT-009, INT-013 |
| **Notlar** | [ADR-059](../decisions/ADR-059-cihaz-entegrasyonu-klinik-koprusu.md) K5. Gerçek mesaj örneği yok; ayrıştırıcı varsayılan HL7 v2.3.1 için yazıldı, benzeticiyle test edildi. Doğrulanacak: cihazın istemci/sunucu rolü, HL7 sürümü, numaranın yazıldığı alan (araştırma raporu bölüm 6) |

### INT-011 — Regius Σ II röntgen görüntüsü alma (DICOM)

| Alan | Değer |
|---|---|
| **Kimlik** | INT-011 |
| **Başlık** | Regius Σ II röntgen görüntüsü alma (DICOM) |
| **Kategori** | Entegrasyon |
| **Problem** | Röntgen görüntüleri hasta kaydına elle yükleniyor ya da hiç girmiyor |
| **Önerilen çözüm** | Köprüde DICOM C-STORE alıcısı; sunucu orijinali saklar, önizleme PNG'si üretip görüntüleme kaydına ekler |
| **Kullanıcı değeri** | Çekilen film hasta kartında ve sahibiyle paylaşımda görünür |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştiriliyor (2026-12-04), dal `feature/cihaz-entegrasyonu` (backend+köprü, panel); main'e birleşmedi |
| **Bağımlılıklar** | INT-009, INT-013 |
| **Notlar** | [ADR-059](../decisions/ADR-059-cihaz-entegrasyonu-klinik-koprusu.md) K6. Konsolun (CS-7/ImagePilot) hedef ayarı servis erişimi isteyebilir. Tam DICOM görüntüleyici ve görüntü kotası INT-014 |

### INT-012 — MNCHIP Pointcare biyokimya bağlantısı

| Alan | Değer |
|---|---|
| **Kimlik** | INT-012 |
| **Başlık** | MNCHIP Pointcare biyokimya bağlantısı |
| **Kategori** | Entegrasyon |
| **Problem** | Biyokimya sonuçları elle yazılıyor; cihazın LIS mesaj biçimi bilinmiyor |
| **Önerilen çözüm** | Köprüde ham TCP ve yerel HTTP POST alıcısı; veri ayrıştırılmadan saklanır. Firma belgesi gelince ayrıştırıcı yazılır, bekleyen kayıtlar yeniden işlenir |
| **Kullanıcı değeri** | Belge gelince o güne kadarki sonuçlar da aktarılır |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Ham yakalama geliştiriliyor (2026-12-04); ayrıştırıcı firma belgesini bekliyor |
| **Bağımlılıklar** | INT-009 |
| **Notlar** | [ADR-059](../decisions/ADR-059-cihaz-entegrasyonu-klinik-koprusu.md) K5. Belge: "LIS protocol" ve "HTTP LIS integration protocol" (MNCHIP servis). Model (V2/V3/M4) klinikte doğrulanacak |

### INT-013 — Cihaz numarası ve eşleşmeyen sonuçlar kutusu

| Alan | Değer |
|---|---|
| **Kimlik** | INT-013 |
| **Başlık** | Cihaz numarası ve eşleşmeyen sonuçlar kutusu |
| **Kategori** | Entegrasyon |
| **Problem** | Cihazdan gelen sonucun hangi hastaya ait olduğu bilinmeli; yanlış eşleşme tehlikeli |
| **Önerilen çözüm** | Vetinity hasta ve lab istemine 6 haneli cihaz numarası verir (Luhn denetim haneli); personel cihaza bu numarayı yazar. Eşleşmeyen sonuç kutuya düşer; panelden hastaya bağlanır ya da yok sayılır. Ad/doğum tarihiyle tahmini eşleştirme yok |
| **Kullanıcı değeri** | Sonuç kaybolmaz, yanlış hastaya gitmez |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştiriliyor (2026-12-04), dal `feature/cihaz-entegrasyonu` (backend+köprü, panel); main'e birleşmedi |
| **Bağımlılıklar** | INT-009 |
| **Notlar** | [ADR-059](../decisions/ADR-059-cihaz-entegrasyonu-klinik-koprusu.md) K4, K7 |

### INT-014 — DICOM iş listesi (MWL), görüntü kotası ve tam görüntüleyici

| Alan | Değer |
|---|---|
| **Kimlik** | INT-014 |
| **Başlık** | DICOM iş listesi (MWL), görüntü kotası ve tam görüntüleyici |
| **Kategori** | Entegrasyon |
| **Problem** | Röntgen konsoluna hasta bilgisi elle yazılıyor; DICOM orijinalleri depolamada büyük yer tutar |
| **Önerilen çözüm** | Vetinity istemlerini konsola iş listesi olarak sunmak (MWL SCP), görüntü depolama kotası ve ücreti, tarayıcıda DICOM görüntüleyici |
| **Kullanıcı değeri** | Konsolda numara yazma hatası biter; depolama maliyeti kontrol altında |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Sonra (ADR-059 K13) |
| **Bağımlılıklar** | INT-011 |
| **Notlar** | [ADR-059](../decisions/ADR-059-cihaz-entegrasyonu-klinik-koprusu.md) K13. Konsolun MWL desteği doğrulanınca; kota ücret kararıyla birlikte |

### INT-003 — SMS entegrasyonu

| Alan | Değer |
|---|---|
| **Kimlik** | INT-003 |
| **Başlık** | SMS entegrasyonu |
| **Kategori** | Entegrasyon |
| **Problem** | Hatırlatma ve bildirimler SMS gerektirir |
| **Önerilen çözüm** | SMS sağlayıcı entegrasyonu |
| **Kullanıcı değeri** | Otomatik hatırlatmalar |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Ertelendi (kullanıcı kararı 2026-11-15: SMS'e şimdilik ödeme yapılmayacak). Deneme kaydı için başlanan SMS telefon doğrulaması (Netgsm OTP) geri alındı; yerine e-posta kodu ve Cloudflare Turnstile (TRIAL-001) |
| **Bağımlılıklar** | TRIAL-004 |
| **Notlar** | Trial'da gerçek SMS sınırlandırılır. **E-Vet SMART:** Takvim SMS bakiye; Hatırlatma / Düzenle modal gönder / Sms Geçmişi — → [e-vet.md](../competitors/e-vet.md#global-takvim-modül). **E-Vet SMART (2026-10-01):** Müşteri Kartı → Doğrudan Satış Geçmişi **Sms Gönder** → Durum modal (SMS Id + success indicator); carrier delivery **doğrulanmadı** — → [e-vet.md](../competitors/e-vet.md#müşteri-modül) |

### INT-004 — WhatsApp entegrasyonu

| Alan | Değer |
|---|---|
| **Kimlik** | INT-004 |
| **Başlık** | WhatsApp entegrasyonu |
| **Kategori** | Entegrasyon |
| **Problem** | Hasta sahibi iletişimi WhatsApp üzerinden yapılıyor |
| **Önerilen çözüm** | WhatsApp Business entegrasyonu değerlendirmesi |
| **Kullanıcı değeri** | Tanıdık iletişim kanalı |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Canlıda (2026-12-01: tek tık WhatsApp hatırlatma 12:20, otomatik Meta Cloud API 19:03; [ADR-057](../decisions/ADR-057-whatsapp-cloud-api-klinik-hesabi.md)). Gerçek Meta hesabıyla gönderim denenmedi |
| **Bağımlılıklar** | — |
| **Notlar** | **2026-12-01 ([ADR-057](../decisions/ADR-057-whatsapp-cloud-api-klinik-hesabi.md)):** otomatik randevu ve aşı hatırlatması kliniğin kendi Meta Cloud API hesabıyla (aracı yok); dal `feature/whatsapp-cloud-api`, kurulum [operations/whatsapp-klinik-kurulumu.md](../operations/whatsapp-klinik-kurulumu.md). Embedded Signup sonra. Paket (2026-11-06, ADR-035): Profesyonel ve Kurumsal; sağlayıcı anlaşması gerekir. **E-Vet SMART (2026-09-27):** Takvim > Hatırlatma — WhatsApp Web handoff, prefilled reminder metni; Business API / server-side send **doğrulanmadı** — → [e-vet.md](../competitors/e-vet.md#whatsapp-web-handoff-hatırlatma). **E-Vet SMART (2026-10-01):** Müşteri Kartı → Whatsapp — person-message handoff (in-app inbox **gözlemlenmedi**); API/server-side **doğrulanmadı** — → [e-vet.md](../competitors/e-vet.md#müşteri-modül) |

### INT-005 — e-Fatura / e-SMM

| Alan | Değer |
|---|---|
| **Kimlik** | INT-005 |
| **Başlık** | e-Fatura / e-SMM |
| **Kategori** | Entegrasyon |
| **Problem** | Türkiye'de yasal fatura gereksinimleri |
| **Önerilen çözüm** | e-Fatura ve e-SMM entegrasyonu |
| **Kullanıcı değeri** | Yasal uyumluluk |
| **Öncelik** | P1 (ilk ücretli canlı müşteriden önce; ADR-036 AK-7 kabul, 2026-10-21) |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Canlıda (2026-11-20 git kontrolü; önceki: kısmen, 2026-11-14): ADR-036 Dilim 1 (veri modeli) ve Dilim 3–4 (belge kes, liste, PDF, iptal) Nilvera ile canlı sürümde; e-SMM, e-Arşiv ve e-Fatura Nilvera test ortamında uçtan uca denendi (canlıda gerçek belge kesimi denenmedi). Paraşüt kodu var, canlıda ayarla kapalı (kullanıcı kararı 2026-11-13). e-Fatura ticari senaryo ve "Alıcı reddetti" durumu canlıda (BE `6add514c`, panel `7b53100b`; 2026-11-14 02:40). Diğer entegratörler: [görüşme paketi](../operations/hbs-e-belge-gorusme-paketi.md) |
| **Bağımlılıklar** | TRIAL-004 |
| **Notlar** | Trial'da gerçek işlem sınırlandırılır. **Settings Module:** Taxes config (rate, type, jurisdiction, applies-to) — US odaklı benchmark; Türkiye KDV/e-belge ayrı — → [daysmart.md](../competitors/daysmart.md#settings-taxes). **Inventory Module:** item-level tax applicability — → [daysmart.md](../competitors/daysmart.md#inventory-taxes). **E-Vet SMART (2026-09-27):** Doğrudan Satış e-Fatura\|SMM Notu alanları; **VIDEO OBSERVED** gelgeç müşteride e-Fatura düzenlenememe anlatımı — live kural **doğrulanmadı** — → [e-vet.md](../competitors/e-vet.md#ana-satış-ekranı). **E-Vet SMART (2026-10-04):** sol menü e-Fatura/e-SMM UI + Fatura Yönetim Paneli pre-send workflow; reviewed account config eksik → external lifecycle **NOT VERIFIED** — → [e-vet.md](../competitors/e-vet.md#e-fatura--e-smm-modül) (competitor evidence; scope değişmedi). **Keşif (2026-10-19):** kullanıcı beyanı "zorunlu"; serbest hekim hizmeti e-SMM, şirket klinik ve ayrı ticari satış fatura (e-Arşiv / e-Fatura), yol özel entegratör API'si — [keşif](../research/hbs-ve-e-belge-kesfi-2026-10.md), karar taslağı [ADR-036](../decisions/ADR-036-hbs-ve-e-belge-entegrasyonu.md) (Dilim 3–5). Öncelik P1, ilk ücretli canlı müşteriden önce (ADR-036 AK-7 kabul, 2026-10-21). **E-Vet SMART (2026-11-08):** Ayarlar'da entegratör seçimi (Altair, UyumSoft) ve kliniğin kendi entegratör kullanıcı adı/şifresi; e-SMM ayrı ekran değil (kullanıcı beyanı) — → [e-vet.md](../competitors/e-vet.md#ayarlar--e-fatura-bilgileri-2026-11-08). **2026-11-08 netleştirmeleri** (başvuru listesi, ilk yol pilot kliniğe göre, Vetinity'nin kendi faturası ayrı, kontörün pakete dahil edilmesi sonra): [ADR-036 Sonuçlar](../decisions/ADR-036-hbs-ve-e-belge-entegrasyonu.md#sonuçlar) |

### INT-006 — POS ve online ödeme

| Alan | Değer |
|---|---|
| **Kimlik** | INT-006 |
| **Başlık** | POS ve online ödeme |
| **Kategori** | Entegrasyon |
| **Problem** | Ödeme tahsilatı entegrasyon gerektirir |
| **Önerilen çözüm** | POS ve online ödeme entegrasyonu |
| **Kullanıcı değeri** | Kesintisiz tahsilat |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Planlandı |
| **Bağımlılıklar** | TRIAL-004 |
| **Notlar** | Trial'da gerçek POS sınırlandırılır |

### INT-007 — Otomatik fatura / e-belge oluşturma

| Alan | Değer |
|---|---|
| **Kimlik** | INT-007 |
| **Başlık** | Otomatik fatura / e-belge oluşturma (ücret ve tahsilattan) |
| **Kategori** | INT |
| **Problem** | Veteriner klinikleri e-Fatura / e-SMM'ye ek olarak ücret ve ödemeden **otomatik fatura oluşturan** bir yapı bekliyor (kullanıcı bilgisi, 2026-10-13). Bugün ücret/ödeme yalnız iç kayıt; resmi belge yok. Rakip (E-vet SMART) ana ekranında e-Fatura/e-SMM, müşteri kartında zorunlu Kimlik No ve doğum tarihi gösteriyor (2026-11-08: bu zorunluluk sabit kural değil, klinik ayarı) |
| **Önerilen çözüm** | Önce keşif: belge türleri (e-Fatura, e-Arşiv, e-SMM), entegratör seçenekleri, veri modeli eşleşmesi (KDV oranı/hizmet kataloğu [FIN-008](#), müşteri TC/vergi no ve fatura adresi, numaralandırma, iptal/iade [ADR-012](../decisions/ADR-012-basic-charges-payments-balance.md) ile uyum), otomatik kesme kuralı (ücret girilince / ödeme alınınca / ziyaret kapanınca / elle "fatura kes"). Sonra sözleşme ve dilimler |
| **Kullanıcı değeri** | Klinik, ayrı bir programda faturayı yeniden yazmaz; Vetinity eski sistemin yerini alabilir (canlıya geçiş koşulu) |
| **Öncelik** | P1 (pilotun gölge döneminde gerekmez; eski sistemi bırakma aşamasında gerekli) |
| **Tahmini zorluk** | Yüksek (tahmin: keşif + backend + entegratör + frontend; ölçülmedi) |
| **Durum** | Kısmen, canlıda (2026-11-14 git kontrolü): elle "Belge kes", ödemede kes ve otomatik kesme (Kapalı / Ödeme alınınca / Gün sonunda; varsayılan kapalı; çift kesim koruması ve durdurma) Nilvera ile canlı sürümde (ADR-036, 2026-11-11/12 kararları). Eksik: resepsiyon hastanın hesabını kapatırken panelin "Bu ziyaret için e-belge kesilsin mi?" diye sorması; bu soru "Hesabı kapat" ekranıyla (CHECKOUT-001) gelecek. Canlıda gerçek belge kesimi denenmedi |
| **Bağımlılıklar** | [INT-005](#int-005--e-fatura--e-smm), FIN-008 hizmet kataloğu, müşteri kimlik/adres alanları, ADR-014 (pilot) |
| **Notlar** | **Açık sorular (kullanıcıya, pilot kliniğe/muhasebeciye):** (1) hangi belge türü, (2) ne zaman kesilsin, (3) hangi entegratör, (4) hangi müşteriye hangi belge (bireysel/kurumsal). Hukuki/vergi tavsiyesi verilmez; ürün ekibi yalnız teknik uygunluğu çıkarır. Rakip ekran görüntüsü yorumu: Kimlik No zorunluluğu muhtemelen fatura ihtiyacından geliyor (doğrulanmadı). **2026-10-19:** açık sorular (1)–(4) [ADR-036](../decisions/ADR-036-hbs-ve-e-belge-entegrasyonu.md) AK-1…AK-4'e taşındı (öneri: elle "Belge kes" + kapanışta öneri v1, tam otomatik v2) |

### INT-008 — HBS e-Reçete ve ATS aşı kaydı yardımcısı

| Alan | Değer |
|---|---|
| **Kimlik** | INT-008 |
| **Başlık** | HBS e-Reçete ve ATS aşı kaydı yardımcısı |
| **Kategori** | Entegrasyon |
| **Problem** | Hekim reçeteyi (e-Reçete) ve aşıyı (ATS) Bakanlığın Hayvan Bilgi Sistemi'ne (HBS, e-Devlet girişi) ayrıca girmek zorunda; veri Vetinity'de yapılandırılmış ve hazır değilse iki kez yazar ve unutur. Kullanıcı beyanı (2026-10-19): HBS zorunlu. Klinik yazılımları için herkese açık resmî web servis bulunamadı (doğrulanmadı) |
| **Önerilen çözüm** | v1 manuel yardımcı: aşı/reçete kaydı kapanınca HBS'e girilecek veri tek ekranda alan alan, kopyalanabilir ve dışa aktarılabilir; HBS'ten dönen numaralar (e-Reçete No, aşı uygulama belgesi seri no, HBS hayvan kimlik no) geri kaydedilir; "HBS'e girilmedi" iş listesi. v2 otomatik gönderim yalnız resmî web servis izni çıkarsa. Portal otomasyonu/ekran kazıma yok |
| **Kullanıcı değeri** | Yasal kaydın unutulmaması, çift yazımın azalması; eski sistemi bırakma koşulu |
| **Öncelik** | P1 (pilot canlı veriden önce; ADR-036 AK-7 kabul edildi 2026-10-21) |
| **Tahmini zorluk** | Orta (tahmin; reçete kalemlerinin yapılandırılması dahil, ölçülmedi) |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi; tarayıcı denemesi ve pilot hekim eşleşmesi doğrulanmadı) |
| **Bağımlılıklar** | [ADR-036](../decisions/ADR-036-hbs-ve-e-belge-entegrasyonu.md) Dilim 1–2, ADR-015 (parti/SKT), Aşama 5 reçete yapısı, müşteri TCKN alanı |
| **Notlar** | Keşif: [research/hbs-ve-e-belge-kesfi-2026-10.md](../research/hbs-ve-e-belge-kesfi-2026-10.md). Rakip E-vet: HBS menüsü = e-Reçete + ATS listeleri, Excel dışa aktarma; gönderim semantiği doğrulanmadı — → [e-vet.md](../competitors/e-vet.md#hbs-modül). Sahip değişikliği/ölüm/kayıp bildirimi sahibin yükümlülüğü görünüyor (doğrulanmadı); kapsam dışı, en fazla bilgi notu. Kullanıcı adımları: pilot hekimle HBS ekran gözlemi, Bakanlığa web servis sorusu |

---

## MOBILE — Mobil

### MOBILE-001 — Hasta sahibi mobil deneyimi (PWA)

| Alan | Değer |
|---|---|
| **Kimlik** | MOBILE-001 |
| **Başlık** | Hasta sahibi mobil deneyimi (PWA) |
| **Kategori** | Mobil |
| **Problem** | Hasta sahibi telefonundan kolay erişim bekler |
| **Önerilen çözüm** | Portalın mobil-öncelikli, ana ekrana eklenebilir PWA olarak yayını; çevrimdışı yalnız son görüntülenen veri önbelleği |
| **Kullanıcı değeri** | Telefonla kolay erişim, mağaza gerekmeden |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | PORTAL-001 |
| **Notlar** | [ADR-031](../decisions/ADR-031-hasta-sahibi-portali-ve-mobil-uygulama.md) K5 (öneri: önce PWA); AK-4 |

### MOBILE-002 — Hasta sahibi mobil uygulaması (Capacitor, mağaza)

| Alan | Değer |
|---|---|
| **Kimlik** | MOBILE-002 |
| **Başlık** | Hasta sahibi mobil uygulaması (Capacitor, mağaza) |
| **Kategori** | Mobil |
| **Problem** | PWA'da iOS push ve mağaza varlığı sınırlı |
| **Önerilen çözüm** | Aynı Angular kod tabanını Capacitor ile iOS/Android paketle; yerel push, biyometrik kilit; mağaza hesabı şirket adına |
| **Kullanıcı değeri** | Mağazada bulunma, güvenilir push |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Yüksek (tahmin; ölçülmedi) |
| **Durum** | Geliştiriliyor; kod FE main'de ve web portalı canlıda (2026-11-14, birleştirme `fc24ebc0`, portal `main-ALYH5NUA.js`; tarayıcıda davranış değişmez, yerel özellikler yalnız mağaza paketinde). Capacitor 8 paketi (iskelet `fccc38dd`) üzerine anlık bildirim (izin, açılışta jeton yenileme, çıkışta jeton kaldırma, dokununca ilgili ekran), cihaz anahtar deposunda oturum, Hesabım > Uygulama kilidi (parmak izi/yüz; varsayılan kapalı; 5 dk arka plan sonrası yeniden kilit). Android debug derlemesi Android 16 emülatöründe yerel backend'le denendi: giriş, oturumun kalıcılığı, kilit ve kilitten çıkış çalıştı; portal 257 test geçti. Kalan: Firebase (kullanıcı) ve gerçek push denemesi, üretim `AllowedOrigins`'e `https://localhost` + `capacitor://localhost`, iOS derlemesi ve FCM jetonu (Mac), App Links/Universal Links sunucu dosyaları, imzalı .aab, mağaza kaydı. Ayrıntı FE `docs/PORTAL_MOBIL_PAKET.md` |
| **Bağımlılıklar** | MOBILE-001, MOBILE-003, PORTAL-011 |
| **Notlar** | [ADR-031](../decisions/ADR-031-hasta-sahibi-portali-ve-mobil-uygulama.md) K5; AK-4. Mağazalar uygulama içi hesap silme istiyor → PORTAL-011 ([ADR-041](../decisions/ADR-041-portal-hesap-silme.md), portalda var). **Açık karar (AK-4, 2026-11-13):** Apple kuruluş üyeliğini yalnız tüzel kişiliğe açıyor; şahıs işletmesi bireysel kaydoluyor, App Store'da satıcı adı kişi adı görünüyor (şirket kurulunca kuruluşa çevrilebilir). Google Play'de kuruluş hesabı D-U-N-S istiyor; alınamazsa kişisel hesapta üretim öncesi 12 kişi/14 gün kapalı test zorunlu. **Mağaza öncesi (2026-11-15):** portal giriş kodu, parola sıfırlama ve online randevu kodu Cloudflare Turnstile ister; WebView'da (Android `https://localhost`, iOS `capacitor://localhost`) denenmeli, kırılırsa `Turnstile:EnforcePortal=false` ve uygulama doğrulaması (Play Integrity / App Attest) ayrı iş (FE `docs/PORTAL_MOBIL_PAKET.md` §4.5) |

### MOBILE-003 — Push bildirim altyapısı

| Alan | Değer |
|---|---|
| **Kimlik** | MOBILE-003 |
| **Başlık** | Push bildirim altyapısı |
| **Kategori** | Mobil |
| **Problem** | Randevu/aşı hatırlatması için anında kanal yok |
| **Önerilen çözüm** | Cihaz jetonu kaydı/iptali, bildirim izni ve KVKK tercihi, sağlayıcı arayüzü arkasında gönderim |
| **Kullanıcı değeri** | Zamanında hatırlatma |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Yüksek (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi, kod tarafı (2026-11-05; dal `feat/push-altyapisi` main'in içinde, 2026-11-09 kontrolü: dalda main dışı commit yok): cihaz jetonu kaydı/iptali, hesap düzeyi tercih, outbox üzerinden FCM HTTP v1 gönderimi (anahtar yoksa no-op), portalda "Anlık bildirim" bölümü. Açılış FCM anahtarı (kullanıcı) ve MOBILE-002 push eklentisine bağlı |
| **Bağımlılıklar** | PORTAL-010 |
| **Notlar** | [ADR-031](../decisions/ADR-031-hasta-sahibi-portali-ve-mobil-uygulama.md) K7; MOBILE-002 ile birlikte |

### MOBILE-004 — Veteriner/çalışan mobil deneyimi

| Alan | Değer |
|---|---|
| **Kimlik** | MOBILE-004 |
| **Başlık** | Klinik panelinin çalışan için mobil kullanımı |
| **Kategori** | Mobil |
| **Problem** | Çalışan (hekim, resepsiyon) telefondan aynı klinik paneline girip işini yapamıyor veya zor yapıyor |
| **Önerilen çözüm** | Mevcut paneli telefon genişliğinde tam kullanılabilir yap (responsive denetim: Bugün, randevu, hasta/müşteri, muayene, ödeme); ana ekrana eklenebilir PWA; ayrı mağaza uygulaması AK-1b ile karara bağlanır |
| **Kullanıcı değeri** | Esneklik |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi (main + origin; main'e 2026-11-02, origin'e 2026-11-04); gerçek cihaz doğrulaması bekliyor |
| **Bağımlılıklar** | — |
| **Notlar** | [ADR-031](../decisions/ADR-031-hasta-sahibi-portali-ve-mobil-uygulama.md) Kullanıcı kararı (2026-10-16): çalışan mobilden aynı siteye girebilmeli; mağaza uygulaması AK-1b. Uygulama (2026-11-02): telefon eşiği ≤575 px (Tailwind `max-sm:`); dokunma hedefi 44 px (`--touch-target`, [ADR-026](../decisions/ADR-026-satir-eylem-simgeleri.md) eki); ayrı kart görünümü olmayan tablolar telefonda kart satırı (`table-stack-phone`); küçük bağlantılar `max-sm:touch-hit`. PWA: `manifest.webmanifest` (başlangıç /panel), service worker yalnız production/staging derlemesinde ve /panel, /auth yollarında kayıtlanır; API yanıtı önbelleğe alınmaz, çevrimdışı veri yok. Koordinatör kararları (2026-11-02): onay penceresi telefonda tam ekran olmaz, ortada kısa pencere kalır; telefonda klinik adı üst çubukta gösterilmez (menüde); manifest ortak `index.html`'de kalır, tanıtım sitesiyle ayrım ADR-033 adres düzeniyle çözülür. |

---

## SEC — Güvenlik ve sertleştirme

### SEC-001 — Hesap kilitleme ve giriş denemesi koruması

| Alan | Değer |
|---|---|
| **Kimlik** | SEC-001 |
| **Başlık** | Hesap kilitleme ve giriş denemesi koruması |
| **Kategori** | SEC |
| **Problem** | Güvenlik incelemesi (O3): hesap kilitleme yok, giriş sınırı yalnız IP başına; olmayan kullanıcıda parola doğrulaması çalışmadığı için zamanlama farkı var |
| **Önerilen çözüm** | Başarısız deneme sayacı ve geçici kilit (migration), sabit zamanlı doğrulama, kilit olayı denetim kaydı |
| **Kullanıcı değeri** | Parola tahmin saldırısına karşı koruma (canlıya çıkış koşulu) |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi (main + origin, 2026-10-29). Canlıda; migration'lar 2026-11-10 canlı kurulumda uygulandı (CANLI-ISLETIM-KILAVUZU 11.1) |
| **Bağımlılıklar** | Aşama 9 canlıya çıkış kontrol listesi |
| **Notlar** | `docs/SECURITY_REVIEW_2026-10.md` O3; migration gerektirir |

### SEC-002 — İzinlerin JWT'de taşınması ve yetki geri alma gecikmesi

| Alan | Değer |
|---|---|
| **Kimlik** | SEC-002 |
| **Başlık** | Yetki geri alma gecikmesi (izinler JWT'de, ömrü 60 dk) |
| **Kategori** | SEC |
| **Problem** | Güvenlik incelemesi (O6): yetkisi alınan kullanıcı JWT ömrü boyunca eski yetkisini kullanır |
| **Önerilen çözüm** | Kısa ömürlü erişim jetonu + yenileme, ya da izin sürümü/oturum iptal kontrolü; seçenekler ürün kararı |
| **Kullanıcı değeri** | Yetki kaldırma anında etkili olur |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi (2026-11-09): main'de BE `2a8092f2`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). İzin değişim damgası: rol, rolün izinleri, izin tanımı, kiracı üyeliği ya da klinik ataması değişince damgadan eski erişim token'ı 401 alır, frontend sessiz yeniler; platform yöneticisi dahil. Erişim token ömrü 30 dk. Damga bellekte, tek API süreci varsayımı (`SECURITY_CONFIGURATION.md`). Yan düzeltme: rol-izin ekleme/çıkarma ve yönetim API'sinden rol kaldırma veritabanına kaydedilmiyordu. Not: canlıda `RevokeSessionsOnPermissionChange=true` rolün izin listesi değişince oturumu hemen kapatır (koordinatör önerisi: böyle kalsın). Yenilemede klinik ataması denetimi ayrı düzeltmede |
| **Bağımlılıklar** | Aşama 9 |
| **Notlar** | `docs/SECURITY_REVIEW_2026-10.md` O6; tasarım kararı gerekir |

---

## WEB — Tanıtım sitesi (www)

> Kaynak: [research/tanitim-sitesi-analizi-2026-10.md](../research/tanitim-sitesi-analizi-2026-10.md), [ux/tanitim-sitesi-onerisi.md](../ux/tanitim-sitesi-onerisi.md), [ux/tanitim-sitesi-tasarim.md](../ux/tanitim-sitesi-tasarim.md). Kararlar: [ADR-034](../decisions/ADR-034-tanitim-sitesi-konumlandirma.md) kabul edildi (2026-10-16); AK-6 iletişim bilgileri bekliyor; hastane sonraki hedef, ayrı paket.

### WEB-001 — Tanıtım sitesi metin ve dil düzeltmeleri (ADR-022, boş iddialar)

| Alan | Değer |
|---|---|
| **Kimlik** | WEB-001 |
| **Başlık** | Tanıtım sitesi metin ve dil düzeltmeleri (ADR-022, boş iddialar) |
| **Kategori** | WEB |
| **Problem** | Sitede "pet", "Dashboard", "Admin/sekreter" gibi ADR-022'ye aykırı terimler; "öncelikli kullanım kapasitesi" gibi tanımsız iddialar; sahte "panel önizleme" kartı; ölü `pages/landing/*` kodu |
| **Önerilen çözüm** | ADR-022 diline geçiş, tanımsız iddiaların silinmesi, sahte önizleme kaldırma, `pages/landing/*` ve `public/demo` temizliği, `<title>`/`description` metnine "veteriner" |
| **Kullanıcı değeri** | Site ürünle aynı dili konuşur; yanıltıcı iddia kalmaz |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Düşük (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | — |
| **Notlar** | Analiz [research/tanitim-sitesi-analizi-2026-10.md](../research/tanitim-sitesi-analizi-2026-10.md) bölüm 3.5; öneri [ux/tanitim-sitesi-onerisi.md](../ux/tanitim-sitesi-onerisi.md) D1. Küçük iş (WORKFLOW), ADR gerekmez |

### WEB-002 — Tanıtım sitesi mobil menü ve erişilebilirlik

| Alan | Değer |
|---|---|
| **Kimlik** | WEB-002 |
| **Başlık** | Tanıtım sitesi mobil menü ve erişilebilirlik |
| **Kategori** | WEB |
| **Problem** | 375 px'te üst menü tamamen gizli (hamburger yok): Paketler, SSS, Giriş, Ücretsiz başla ulaşılamaz; tema düğmelerinin erişilebilir adı boş; 7 dokunma hedefi 44 px altında; "içeriğe atla" yok |
| **Önerilen çözüm** | Hamburger menü (odak tuzağı, Escape ile kapanma), tema düğmesine gerçek `aria-label`, dokunma hedefi ≥44 px, atla bağlantısı |
| **Kullanıcı değeri** | Telefonla gelen ziyaretçi paketlere ve kayda ulaşır |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Düşük (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi (main + origin; durum 2026-10-29 git ile senkronlandı; canlıda değil) |
| **Bağımlılıklar** | — |
| **Notlar** | Analiz [research/tanitim-sitesi-analizi-2026-10.md](../research/tanitim-sitesi-analizi-2026-10.md) bölüm 3.3–3.4. Devir notundaki "tema düğmesine aria-label" küçük işi buraya bağlanır |

### WEB-003 — Tanıtım sitesi teknik SEO (robots, sitemap, canonical, OG, JSON-LD, prerender)

| Alan | Değer |
|---|---|
| **Kimlik** | WEB-003 |
| **Başlık** | Tanıtım sitesi teknik SEO (robots, sitemap, canonical, OG, JSON-LD, prerender) |
| **Kategori** | WEB |
| **Problem** | `robots.txt`/`sitemap.xml` yok (index.html dönüyor); canonical origin'den türetiliyor (staging kendini asıl sayıyor, noindex yok); `og:image`/twitter kartı yok; sunucu HTML'inde `<h1>` yok (tamamen istemci tarafı), ~782 KB JS |
| **Önerilen çözüm** | Sabit `https://www.vetinity.com` canonical, staging `noindex`, robots ve sitemap, OG görseli, JSON-LD (Organization, SoftwareApplication, FAQPage), tanıtım sayfaları için prerender/SSG değerlendirmesi (ADR-033 ayrımıyla birlikte) |
| **Kullanıcı değeri** | Arama motorunda görünürlük; paylaşımda doğru kart |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Düşük–Orta (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi (main + origin, 2026-10-30): Organization ve FAQPage JSON-LD, staging robots Disallow; prerender ADR-033 kapsamında ayrı |
| **Bağımlılıklar** | ADR-033 (prerender/ayrı derleme kısmı) |
| **Notlar** | Analiz [research/tanitim-sitesi-analizi-2026-10.md](../research/tanitim-sitesi-analizi-2026-10.md) bölüm 3.1–3.2; öneri [ux/tanitim-sitesi-onerisi.md](../ux/tanitim-sitesi-onerisi.md) bölüm 6. Yazı tipi yerelleştirme ayrı iş (wt-font) |

### WEB-004 — Ana sayfanın problem odaklı yeniden yazımı

| Alan | Değer |
|---|---|
| **Kimlik** | WEB-004 |
| **Başlık** | Ana sayfanın problem odaklı yeniden yazımı |
| **Kategori** | WEB |
| **Problem** | Ana sayfa modül listesi ve jenerik sıfatlarla ürünün içini anlatıyor; kliniğin problemini, Türkiye'ye özgü güçlü yanları (defterler, KVKK, Bugün, geçiş) ve "ne yapmıyoruz"u anlatmıyor; gerçek ekran yok |
| **Önerilen çözüm** | Öneri belgesindeki 10 bölümlük omurga: kahraman (gerçek Bugün ekranı), kime göre, bir günün akışı, Türkiye'ye özgü (defter+KVKK), kayıt güvenliği, geçiş, yol haritası (dürüst), SSS 6–8, çağrı; yalnız doğrulanmış iddialar |
| **Kullanıcı değeri** | Ziyaretçi 30 saniyede "benim için mi" diyebilir; güven kurulur |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi) |
| **Bağımlılıklar** | WEB-005, AK-1/AK-3/AK-4/AK-5 kararları |
| **Notlar** | Öneri [ux/tanitim-sitesi-onerisi.md](../ux/tanitim-sitesi-onerisi.md) bölüm 3; iddia tablosu [research/tanitim-sitesi-analizi-2026-10.md](../research/tanitim-sitesi-analizi-2026-10.md) bölüm 4. "Mevzuata uygun"/"KVKK uyumlu" ifadeleri kullanılmaz |

### WEB-005 — Tanıtım için gerçek ekran görüntüleri (anonim test verisi)

| Alan | Değer |
|---|---|
| **Kimlik** | WEB-005 |
| **Başlık** | Tanıtım için gerçek ekran görüntüleri (anonim test verisi) |
| **Kategori** | WEB |
| **Problem** | Sitede gerçek ürün görseli yok; sahte önizleme kartı var |
| **Önerilen çözüm** | Analiz belgesi bölüm 7 listesi: Bugün, muayene alanı, hasta kartı/zaman çizelgesi, Aşı Kayıt Defteri + yazdırma, KVKK formu, ödeme/bakiye ve gün sonu, veri aktarma sihirbazı, mal kabul; açık + koyu tema, 2×, WebP, `alt` metni; sentetik ad/telefon |
| **Kullanıcı değeri** | Somut kanıt; sahte görsel yok |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Düşük (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi (2026-11-09): main'de FE `e483b123`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). Yerel ortamda Kurumsal deneme ve örnek klinik sentetik verisiyle 13 ekran, açık ve koyu tema: Bugün, muayene, kesinleştirme, hasta kartı, müşteri bakiyesi, gün sonu, stok, Muayene Kayıt Defteri, KVKK formu, aşı sihirbazı, gelişmiş raporlar, klinik web sitesi sihirbazı, telefonda Bugün. Eksik: portal, veri aktarma sihirbazı, mal kabul, Aşı Kayıt Defteri, şubeler özeti. Açık soru: örnek verideki gerçekçi adlar tanıtımda kalsın mı |
| **Bağımlılıklar** | Panelde sentetik veri (TEST kayıtları) |
| **Notlar** | [research/tanitim-sitesi-analizi-2026-10.md](../research/tanitim-sitesi-analizi-2026-10.md) bölüm 7. Portal görseli yayınlanana kadar yok |

### WEB-006 — Yeni tanıtım sayfaları: Özellikler, Defterler ve KVKK, Geçiş, İletişim/Demo, Hakkımızda/Destek

| Alan | Değer |
|---|---|
| **Kimlik** | WEB-006 |
| **Başlık** | Yeni tanıtım sayfaları: Özellikler, Defterler ve KVKK, Geçiş, İletişim/Demo, Hakkımızda/Destek |
| **Kategori** | WEB |
| **Problem** | İletişim, demo talebi, hakkımızda, destek, güvenlik/KVKK ve geçiş sayfaları yok; ziyaretçinin soru soracağı yer yok |
| **Önerilen çözüm** | Beş sayfa (adresler öneri belgesinde); iletişim/demo ilk sürümde form yerine e-posta/telefon olabilir (backend ucu yok); SSS ayrı sayfa |
| **Kullanıcı değeri** | Sorusu olan klinik ulaşabilir; Türkiye'ye özgü değer ayrı sayfada anlatılır |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi; içerik kalitesi doğrulanmadı) |
| **Bağımlılıklar** | AK-5, AK-6 (iletişim bilgileri, tüzel kişi) |
| **Notlar** | Öneri [ux/tanitim-sitesi-onerisi.md](../ux/tanitim-sitesi-onerisi.md) bölüm 2 ve 5. Blog şimdilik yok |

### WEB-007 — Paketler sayfası: fiyat kararı ve backend plan kataloğu ile tek kaynak

| Alan | Değer |
|---|---|
| **Kimlik** | WEB-007 |
| **Başlık** | Paketler sayfası: fiyat kararı ve backend plan kataloğu ile tek kaynak |
| **Kategori** | WEB |
| **Problem** | Üç kartta "Fiyat yakında"; site kullanıcı sınırları (1/5/∞) backend `SubscriptionPlanCatalog` (3/10/50) ile çelişiyor; klinik sınırı backend'de yok; deneme sonrası ne olacağı tanımsız |
| **Önerilen çözüm** | AK-2 kararına göre fiyat ya da "teklif al"; sınırların tek doğrusu backend'den (katalog ucu ya da aynı sabit); /pricing → /paketler yönlendirme; deneme sonu kuralı (TRIAL-007) netleşmeden SSS'de yazılmaz |
| **Kullanıcı değeri** | Fiyat belirsizliği güven kaybına yol açmaz; site ürünle çelişmez |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Düşük–Orta (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi (2026-11-05, 2026-11-06 fiyat ve sınır güncellemesi; main'de BE `e7fae61f`, FE `33031488`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde)): fiyat Temel ₺890 / Profesyonel ₺1.790 / Kurumsal ₺3.790 aylık, KDV hariç (kullanıcı onayı; `appsettings.json` `Billing:PlanPricesMinor`, tek okuyan kod `SubscriptionPlanPrices`; checkout, panel özeti ve site aynı kural); yıllık tutar `YearlyBilledMonths` kuralından (₺8.900 / ₺17.900 / ₺37.900); kullanıcı sınırı backend kataloğundan (3/5/15), klinik sınırı yazılmaz. Karşılaştırma tablosu 35 satır, koyu başlıklı görünüm, yok işareti kırmızı çarpı (2026-11-06, kullanıcı seçimi; 34 satır endpoint + ekran olarak kodda doğrulandı, 35. satır "Size özel geliştirmeler" hizmet taahhüdü, TIER-010); davet ekranında sınır mesajı üst paketi söyler. Anonim `GET /api/v1/public/subscription-plans`; site katalog alınamazsa "Fiyat için bize yazın". /pricing → /paketler yönlendirmesi zaten vardı. Canlıda ücretli checkout açılmadı (iyzico `PlanPricesTry` 0 kaldı). Tarayıcıda gözle bakılmadı |
| **Bağımlılıklar** | AK-2, TRIAL-004, TRIAL-007 |
| **Notlar** | [research/tanitim-sitesi-analizi-2026-10.md](../research/tanitim-sitesi-analizi-2026-10.md) bölüm 3.6 |

### WEB-008 — Tanıtım sitesinin ayrı derlemesi ve çerezsiz ziyaret sayacı

| Alan | Değer |
|---|---|
| **Kimlik** | WEB-008 |
| **Başlık** | Tanıtım sitesinin ayrı derlemesi ve çerezsiz ziyaret sayacı |
| **Kategori** | WEB |
| **Problem** | Tanıtım, panel ve portal aynı Angular derlemesinde; tanıtım ziyaretçisi panel JS'ini indiriyor; analitik yok, eklenirse KVKK/çerez sorusu |
| **Önerilen çözüm** | ADR-033 ile birlikte tanıtımın ayrı statik/prerender derlemesi; analitik: önce yok (sunucu günlüğü), sonra kendi barındırılan çerezsiz sayaç; dış kaynak (GA/Pixel) kullanılmaz; dönüşüm backend'den (TRIAL-008) |
| **Kullanıcı değeri** | Hızlı, hafif, KVKK açısından temiz tanıtım sitesi |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta (tahmin; ölçülmedi) |
| **Durum** | Sıraya alındı (kullanıcı 2026-11-22, sıra 4). Planlandı |
| **Bağımlılıklar** | ADR-033 uygulaması (kullanıcı), AK-7, AK-8 |
| **Notlar** | Öneri [ux/tanitim-sitesi-onerisi.md](../ux/tanitim-sitesi-onerisi.md) bölüm 6.3 ve 7 |

## Satış ortağı ve faturalandırma

### PARTNER-001 — Satış ortağı ve indirim kodu v1

| Alan | Değer |
|---|---|
| **Kimlik** | PARTNER-001 |
| **Başlık** | Satış ortağı ve indirim kodu v1 |
| **Kategori** | PARTNER |
| **Problem** | Satış ortakları müşteri getiriyor ama kod, indirim, komisyon ve ortak başına satış izlenemiyor |
| **Önerilen çözüm** | [ADR-037](../decisions/ADR-037-satis-ortagi-indirim-kodu.md): ortak/kod/kullanım kayıtları; kayıtta ve ilk ödemeden önce abonelikte "Ortak kodu"; `/r/KOD` bağlantısı (yalnız URL + oturum belleği); checkout'ta ilk 12 ay indirim; doğrulanmış tahsilatta net üzerinden komisyon, iadede geri alma; platform yöneticisine "Satış ortakları" ekranı (özet, kodlar, kullanım satırları, ödendi işareti, CSV) |
| **Kullanıcı değeri** | Ortak kanalıyla satış ölçülebilir; komisyon hesabı elle tablo tutmadan çıkar |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Orta (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi; satış ortakları tarayıcı denemesi doğrulanmadı) |
| **Bağımlılıklar** | ADR-035, ADR-037; yıllık seçenek için BILL-001 |
| **Notlar** | Uygulama notu ve keşif bulguları ADR-037 sonunda. Sağlayıcıdan iade olayı yok (elle işaretleme). Ortağın kendi satışını görmesi sonraki sürüm |

### BILL-001 — Yıllık ödeme dönemi (faturalandırma)

| Alan | Değer |
|---|---|
| **Kimlik** | BILL-001 |
| **Başlık** | Yıllık ödeme dönemi (faturalandırma) |
| **Kategori** | BILL |
| **Problem** | Ürün kararı yıllık ödeme (10 ay fiyatı, tek tahsilat) ama faturalandırma yalnız aylık dönem üretiyor |
| **Önerilen çözüm** | Abonelikte dönem (aylık/yıllık), yıllık dönem sonu, checkout'ta dönem seçimi; fiyat `SubscriptionPricing` (plan → yıllık → kod) üzerinden; satış ortağı komisyonu yıllıkta tek seferlik (kural hazır) |
| **Kullanıcı değeri** | Yıllık ödeyen klinik indirim alır, nakit akışı öne çekilir |
| **Öncelik** | P1 (sitede yıllık seçenek bu işe bağlı) |
| **Tahmini zorluk** | Orta (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi (main + origin, backend + frontend, 2026-10-26; durum 2026-10-29 git ile senkronlandı). Canlıda; migration'lar 2026-11-10 canlı kurulumda uygulandı (CANLI-ISLETIM-KILAVUZU 11.1) |
| **Bağımlılıklar** | ADR-035, ADR-037, PARTNER-001 |
| **Notlar** | Kullanıcı kararları (2026-10-26): aylıktan yıllığa hemen geçilir, mevcut ayın kalan günleri düşülür; yıllıktan aylığa dönem sonunda; dönem sonu aylıkla aynı (otomatik yenileme yok, salt okunur + yeniden ödeme); sağlayıcı iyzico + Manual (Stripe yıllıkta reddedilir); sitede Aylık/Yıllık anahtarı. Sözleşme: backend `docs/SUBSCRIPTION_YEARLY_BILLING_API_CONTRACT.md`. Tarayıcıda: paketler anahtarı ve abonelik sayfasında "Yıllığa geç" denendi; iyzico sandbox ödeme formu yerel ağdan açılamadı (DNS), yıllık ödeme ucu entegrasyon testiyle (Manual) doğrulandı. Ödeme akışı riskleri ayrı işlerde: BILL-002, BILL-003 |

### BILL-002 — Panel "finalize" ucu ödemeyi doğrulamadan aboneliği etkinleştiriyor

| Alan | Değer |
|---|---|
| **Kimlik** | BILL-002 |
| **Başlık** | Panel "finalize" ucu ödemeyi doğrulamadan aboneliği etkinleştiriyor |
| **Kategori** | BILL |
| **Problem** | `POST /tenants/{id}/subscription-checkout/{sessionId}/finalize` (`Subscriptions.Manage`) oturumu sağlayıcıdan doğrulamadan ücretli plana geçiriyor; arayüz yalnız Manual sağlayıcıda gösteriyor ama uç iyzico oturumunda da çağrılabiliyor → ödemesiz etkinleştirme |
| **Önerilen çözüm** | Finalize'ı yalnız Manual sağlayıcıya (geliştirme/test) sınırla ya da iyzico'da sonucu sağlayıcıdan sorgula (retrieve); üretimde etkinleştirme yalnız imzası doğrulanan webhook'tan |
| **Kullanıcı değeri** | Ödenmemiş abonelik açılmaz; gelir kaybı ve kötüye kullanım önlenir |
| **Öncelik** | P1 (ilk ücretli canlı müşteriden önce) |
| **Tahmini zorluk** | Düşük (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi; gerçek iyzico ile uçtan uca doğrulanmadı) |
| **Bağımlılıklar** | — |
| **Notlar** | Keşif (2026-10-22, PARTNER-001). Satış ortağı komisyonu zaten yalnız webhook tahsilatında yazılıyor |

### BILL-003 — Süresi dolmuş denemede üst plana geçiş 1 kuruş çekiyor

| Alan | Değer |
|---|---|
| **Kimlik** | BILL-003 |
| **Başlık** | Süresi dolmuş denemede üst plana geçiş 1 kuruş çekiyor |
| **Kategori** | BILL |
| **Problem** | Deneme bitmiş (salt okunur) kiracı üst plan seçince yükseltme farkı deneme penceresine göre oranlanıyor; kalan süre 0 olduğundan tutar 0'a, `Math.Max(1, …)` ile 1 kuruşa iniyor; kiracı ilk ayı neredeyse ücretsiz alıyor |
| **Önerilen çözüm** | Süresi dolmuş denemede (ve dolmuş ücretli dönemde) yükseltmeyi yenileme gibi hedef planın tam dönem fiyatıyla ücretlendir; oranlama yalnız etkin ücretli dönemde |
| **Kullanıcı değeri** | Denemeden ücretliye geçişte doğru tutar tahsil edilir |
| **Öncelik** | P1 (ilk ücretli canlı müşteriden önce) |
| **Tahmini zorluk** | Düşük (tahmin; ölçülmedi) |
| **Durum** | Geliştirildi (main + origin, 2026-10-24 kod incelemesi; gerçek iyzico ile uçtan uca doğrulanmadı) |
| **Bağımlılıklar** | — |
| **Notlar** | Keşif (2026-10-22, PARTNER-001): `StartSubscriptionCheckoutCommandHandler` + `SubscriptionProrationCalculator` |

### BILL-004 — Ödeme alınıyor ama abonelik açılmıyor; iptal sonrası "Geçersiz token"

| Alan | Değer |
|---|---|
| **Kimlik** | BILL-004 |
| **Başlık** | Ödeme alınıyor ama abonelik açılmıyor; iptal sonrası "Geçersiz token" |
| **Kategori** | BILL |
| **Problem** | Abonelik yalnız webhook ile açılıyordu: webhook ulaşmazsa (sunucu o an erişilemez) para alınıp paket açılmıyordu. Açık oturum 30 dk yeniden kullanıldığı için ödemesi tamamlanmış iyzico sayfası tekrar açılıp "Geçersiz token" veriyordu. Başka paket seçilince ödenmiş oturum da iptal ediliyor, sonradan gelen webhook onu etkinleştiremiyordu |
| **Önerilen çözüm** | Ödeme sonucunu sağlayıcıdan sorgula (iyzico CheckoutForm retrieve; BILL-002'de önerilen yol): dönüşte (callback), ödeme başlatmanın başında ve periyodik uzlaştırmada. Doğrulanmış ödeme oturum kapanmış olsa da etkinleştirir; ödenmiş oturum iptal edilmez; ödenebilir sayfa yeniden kullanılır, tükenmiş sayfa yenilenir |
| **Kullanıcı değeri** | Ödeyen kurumun paketi her durumda açılır; ölü ödeme sayfası gösterilmez |
| **Öncelik** | P1 (ilk ücretli canlı müşteriden önce) |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-28); iyzico sandbox'ta uçtan uca doğrulandı |
| **Bağımlılıklar** | BILL-002 (elle tamamlama yalnız Manual; korunuyor) |
| **Notlar** | Etkinleştirme kaynakları: `Webhook`, `ProviderVerified` (backend sağlayıcıya sordu), `Manual` (yalnız açık Manual oturum). Sandbox gözlemi: açılmamış/vazgeçilmiş form 5122, kart reddi ve 3D iptali FAILURE (sayfa yeniden denenebilir), başarılı ödeme SUCCESS ve sayfa "Geçersiz token". iyzico webhook'u yeniden deniyor. Ayrıntı: [DEVIR-2026-10-24](../roadmap/DEVIR-2026-10-24.md) madde 18 |

### BILL-005 — Çift ödeme: aynı denemede ikinci ödeme otomatik iade

| Alan | Değer |
|---|---|
| **Kimlik** | BILL-005 |
| **Başlık** | Çift ödeme: aynı denemede ikinci ödeme otomatik iade |
| **Kategori** | BILL |
| **Problem** | Paket ya da dönem değiştirilince eski oturum yalnız bizde iptal ediliyor; iyzico'daki eski ödeme sayfası ödenebilir kalıyor (sandbox'ta görüldü). Kullanıcı iki sekmede de öderse iki kez para çekiliyor |
| **Önerilen çözüm** | Kullanıcı kararı (2026-10-28): ilk işlenen ödeme paketi açar, aynı denemede sonra gelen ödeme paketi değiştirmez ve otomatik iptal/iade edilir; otomatik iade başarısızsa platform yöneticisi panelinde "Elle iade gerekli" çıkar. Kural: ödeme gelen oturum açıldıktan sonra kiracının başka oturumu tamamlanmışsa çift ödemedir. Paket değişirken bilgi satırı gösterilir |
| **Kullanıcı değeri** | Müşterinin kartından iki kez para çekilmiş halde kalmaz; iade unutulmaz |
| **Öncelik** | P1 (ilk ücretli canlı müşteriden önce) |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (main + origin, 2026-10-28); iyzico sandbox'ta uçtan uca doğrulandı |
| **Bağımlılıklar** | BILL-004 |
| **Notlar** | iyzico'da önce iptal (`Cancel`, aynı gün), olmazsa tutar bazlı iade; 3 denemeden sonra elle. Stripe otomatik iadesi yok (elle). Bilinen sınır: aynı anda işlenen iki ödeme (milisaniye yarışı) ikisi de paket açabilir. Ayrıntı: [DEVIR-2026-10-24](../roadmap/DEVIR-2026-10-24.md) madde 19 |

## Paket farkları ve üst paket işleri

> Kullanıcı kararı (2026-11-06): üst paketlerin değeri, Temel'deki özellikleri kısarak değil üst paketlere ekstra ve kaliteli yeni işler koyarak yaratılır. Paket dağılımı [ADR-035](../decisions/ADR-035-paketler-ve-fiyat.md) notunda. Liste Kolayvet'in fiyat sayfasındaki "Yalnızca Bizde" 12 özelliğinden ve kullanıcının klinik sayfası fikrinden çıktı; görünüm kopyalanmaz. Bir iş çalışır hale gelmeden sitede yazılmaz (ADR-034 karar 6). TIER-001'den TIER-012'ye yapım sırası numara sırasıdır; dış bağımlı işler anlaşma çıktıkça. AI eklentisi (TIER-013, TIER-014) pilottan sonra. Zorluklar tahmindir, ölçülmedi.

### TIER-001 — Paket özelliklerinin uygulamada zorlanması

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-001 |
| **Başlık** | Paket özelliklerinin uygulamada zorlanması |
| **Kategori** | TIER |
| **Problem** | Uygulamada yalnız kullanıcı sınırı zorlanıyor; sitede pakete bağlı yazan portal, portaldan randevu ve çok klinik Temel'de de kullanılabiliyor. Sonraki üst paket işlerinin de bağlanacağı bir kural yok |
| **Önerilen çözüm** | Paket → özellik kuralı tek yerde (backend); kural dışı istek reddedilir; panelde kilitli özellik için "üst pakete geç" ekranı. İlk bağlananlar portal, portaldan randevu ve çok klinik. Yasal kayıt defterleri ve KVKK araçları kilitlenmez. Paket düşürmede mevcut veri ve kullanım kararı ayrıca verilir |
| **Kullanıcı değeri** | Sitede yazan paket farkı üründe gerçekten geçerli olur; üst paketin satın alma nedeni oluşur |
| **Öncelik** | P1 (ilk ücretli canlı müşteriden önce) |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (2026-11-07; kullanıcı kararlarıyla güncellendi 2026-11-08): ilk sürüm origin'de (BE `e9ab6e70`, FE `a3bf35a8`); kararlar main'de BE `77239c6d`, FE `1edefc44`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). Panel ekranları tarayıcıda görülmedi |
| **Bağımlılıklar** | WEB-007, ADR-035 |
| **Notlar** | Sözleşme backend `docs/PLAN_FEATURES_API_CONTRACT.md`. Kullanıcı kararı (2026-11-08, ADR-035): **paket düşürme A**, aktif klinik ve üye (bekleyen davet dahil) hedef pakete sığmıyorsa planlı düşürme, denemede değişim ve ücretliye geçiş 409 alır; yanıt ve panel fazlalığı ve yapılacakları söyler; dönem sonunda sınır aşıldıysa planlı düşürme uygulanmaz, abonelik mevcut pakette kalır. Portalsız pakette bağ okuması ve bağ üzerinden randevu talebi kapanır; aydınlatma, veri talebi, tercihler ve hesap silme açık. **Deneme seçilen pakete göre**, çok klinik dahil (TRIAL_LIMITS K7 güncellendi). Açık: dönem sonunda uygulanmayan düşürme için e-posta yok. Düzeltildi (2026-11-09, BE `8be30f0f`): planlı düşürme dönem sonunda ödemesiz yeni dönem açıyordu (denemede de ücretli döneme çeviriyordu); artık yalnız paketi değiştirir, ödeme yoksa abonelik salt okunur kalır |

### TIER-002 — Klinik web sitesi oluşturucu

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-002 |
| **Başlık** | Klinik web sitesi oluşturucu |
| **Kategori** | TIER |
| **Problem** | Web sitesi olmayan klinik, müşterisine gönderecek tek bir adres bulamıyor |
| **Önerilen çözüm** | Ayrıntı ADR-045. Klinik başına bir site, taslak ve yayın ayrı, sürüm geçmişi. 7 adımlı sihirbaz, yanında canlı önizleme; çok sayfalı site; dört konsept (Modern, Premium, Friendly, Nature) ve bölüm başına tasarım alternatifi; kural tabanlı tasarım önerisi; `vetinity.com/k/...` adresi. Paket: Temel, Profesyonel ve Kurumsal, hepsinde (ADR-045 K13). İlk sürümde yorum, kendi alan adı, fiyat, kampanya, hasta verisi ve AI yok |
| **Kullanıcı değeri** | Klinik, ajanstan çıkmış gibi görünen kendi sitesine sihirbazla kavuşur; ara, yol tarifi ve randevu tek yerde |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Yüksek (tek sayfalık önceki tahmin Orta idi; ölçülmedi) |
| **Durum** | Geliştirildi (2026-11-07): origin'de BE `6995bd54`, FE `4214ba75`. Canlıda: site Node süreci (`/k/*`) ve ADR-033 geçişi 2026-11-10 canlı kurulumda (`operations/CANLI-ISLETIM-KILAVUZU.md` 11.1). Açık: hazır fotoğraf setinin lisansı (ADR-045 K7). Son test: BE domain 986, application 3788, entegrasyon 1834 geçti, 2 atlandı; FE panel 2758, portal 190, site 18 geçti |
| **Bağımlılıklar** | ADR-045, ADR-033 (müşterinin görebilmesi için geçiş; kullanıcı söyleyince), ADR-042, TIER-017 |
| **Notlar** | APPT-034'ün yerine geçer. Yayın, adres, veri kaynağı ve randevu kararları ADR-045'te. Hazır fotoğraf seti kullanıcıdan gelecek (K7). Veteriner reklam kuralları kontrol edilmedi. Kapsamdaki SaaS fikirleri (2026-11-06): yayın öncesi zorunlu liste; önceki yayına dön, "değişiklik var" şeridi; boş bölüm görünmez; adres değişince eski bağlantı ve QR çalışır; sayfayı geçici kapatma; Google görünümü otomatik, ayar Gelişmiş'te; önizleme önce telefon, bağlantı ve QR yayından sonra; canlı örnek sayfa. En yakın müsait saat TIER-017 |

### TIER-003 — Otomatik hatırlatıcılar

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-003 |
| **Başlık** | Otomatik hatırlatıcılar |
| **Kategori** | TIER |
| **Problem** | Bugün e-posta ile aşı ve randevu hatırlatması var; klinik diğer takipleri elle yapıyor |
| **Önerilen çözüm** | Paket: kontrol ve borç kuralı tüm paketlerde, "uzun süredir gelmeyen" (ticari ileti) Profesyonel ve Kurumsal (2026-12-06 kullanıcı kararı, ADR-035; önce yalnız Profesyonel ve Kurumsal). Klinik başına ayarlanabilir kurallar (ör. kontrol muayenesi, borç); kanal önce e-posta, SMS ve WhatsApp entegrasyonlar gelince. Bugünkü e-posta hatırlatması Temel'de kalır. Kural listesi tasarımda netleşir |
| **Kullanıcı değeri** | Müşteri geri dönüşü elle takip gerektirmez |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (2026-11-07): main'de BE `0691420b`, FE `abc9ed4e`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). Kontrol ve borç kuralı e-posta kuyruğuna ileti alır, teslimat görülmedi; "uzun süredir gelmedi" kuralı ticari ileti sayılabileceği için hukuki onay ve İYS kaydına kadar göndermez. Kural listesi ve varsayılanlar çalışma varsayımı, kullanıcı onayı bekliyor |
| **Bağımlılıklar** | TIER-001; kanal için INT-003, INT-004 |
| **Notlar** | Sözleşme backend `docs/AUTOMATED_REMINDERS_API_CONTRACT.md`. Kurallar: kontrol muayenesi (N gün önce, varsayılan 3), ödenmemiş bakiye (N gün sonra, 30), uzun süredir gelmedi (N gün sonra, 180). Klinik başına, varsayılan kapalı, yalnız e-posta. Açınca birikmiş kayıtlara ileti gitmez. Borç iletisinde tutar yazılmaz. Migration `AddClinicReminderRules`: canlı sürüm bu şemayı kullanıyor (canlı DB'ye bakılmadı) |

### TIER-004 — Gelişmiş raporlar

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-004 |
| **Başlık** | Gelişmiş raporlar |
| **Kategori** | TIER |
| **Problem** | Rapor merkezi temel rakamları veriyor; dönem karşılaştırması ve daha derin kırılımlar yok |
| **Önerilen çözüm** | Paket: Profesyonel ve Kurumsal. Bugünkü raporlar Temel'de kalır; ek olarak dönem karşılaştırması ve hekim, hizmet gibi kırılımlar. Kapsam tasarımda netleşir |
| **Kullanıcı değeri** | Klinik sahibi işin nereye gittiğini görür |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (2026-11-08): main'de BE `2fe30cc7`, FE `d41b2642`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). İşletme performansı sayfasına "Kırılımlar": hekim (muayene, net ciro), hizmet/ürün, en çok ciro yapan 10 kalem, hayvan türü, geliş ve gelen hasta sahibi; her biri önceki dönemle. Varsayımlar kullanıcı onayı bekliyor |
| **Bağımlılıklar** | TIER-001, REPORT-008 |
| **Notlar** | Sözleşme backend `docs/PERFORMANCE_BREAKDOWNS_API_CONTRACT.md`. Bugünkü raporlar ve özetteki önceki dönem karşılaştırması Temel'de kalır. Yeni izin `Reports.Performance` (Admin, Owner, ClinicAdmin; UX taslağı S1); mevcut özel roller elle almalı (deploy notu). Veri modeli değişmedi, migration yok. Alınmayanlar: ürün bazlı satış (ücret satırında ürün kimliği yok), yeni müşteri (içe aktarma işareti yok), geçen yılın aynı dönemi, hekim filtresi. Paketler tablosuna satır eklenmedi |

### TIER-005 — Otomatik aşı sihirbazı

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-005 |
| **Başlık** | Otomatik aşı sihirbazı |
| **Kategori** | TIER |
| **Problem** | Aşı takibi var ama aşı takvimi hekim tarafından tek tek planlanıyor |
| **Önerilen çözüm** | Paket: tüm paketler (2026-12-06 kullanıcı kararı, ADR-035; önce Profesyonel ve Kurumsal). Tür ve yaşa göre klinikçe tanımlı takvimden önerilen aşı planı; hekim onaylar. Bugünkü aşı takibi Temel'de kalır. Klinik içerik tasarımda netleşir |
| **Kullanıcı değeri** | Aşı planı hızlanır, atlanan doz azalır |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (2026-11-08): main'de BE `5d7ea8f9`, FE `ceba6c50`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). Tanımlar > Aşı takvimi: tür + aşı başına ilk doz haftası, temel seri doz sayısı ve aralığı, tekrar aralığı; isteğe bağlı başlangıç şablonu (kedi, köpek; tıbbi tavsiye değildir). Hasta kartından "Aşı planı öner": kalan dozlar doğum tarihi ve uygulanmış dozlardan hesaplanır, hekim seçip tarihini değiştirerek onaylar, onaylananlar planlı aşı kaydı olur. Varsayımlar kullanıcı onayı bekliyor |
| **Bağımlılıklar** | TIER-001 |
| **Notlar** | Sözleşme backend `docs/VACCINATION_SCHEDULE_API_CONTRACT.md`. Paket Profesyonel ve Kurumsal (`PlanFeature.VaccinationWizard`); takvim okuma her pakette açık. Bugünkü aşı kaydı, planlı aşı ve aşı hatırlatması Temel'de kalır. Takvim kiracı başına. Yeni izin yok (takvim `VaccineDefinitions.Update`, öneri `Vaccinations.Read`, onay `Vaccinations.Create`). Migration `AddVaccinationScheduleItems`: canlı sürüm bu şemayı kullanıyor (canlı DB'ye bakılmadı). Paketler tablosuna satır eklenmedi. Rakibin özelliği doğrulanmadı; görünüm kopyalanmadı |

### TIER-006 — Mobil barkod

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-006 |
| **Başlık** | Mobil barkod |
| **Kategori** | TIER |
| **Problem** | Stok ve satışta ürün elle aranıyor |
| **Önerilen çözüm** | Paket: tüm paketler (2026-11-23 kullanıcı kararı; önce Profesyonel ve Kurumsal). Telefon kamerasıyla barkod okutarak stok ve satışta ürün bulma |
| **Kullanıcı değeri** | Mal kabul ve satış hızlanır, yanlış ürün seçimi azalır |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (2026-11-08): main'de BE `878d5eab`, FE `0d76a443`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). Gerçek telefon kamerasıyla doğrulama bekliyor |
| **Bağımlılıklar** | TIER-001, MOBILE-004 |
| **Notlar** | Ürün kartındaki barkod kiracı içinde benzersiz (pasif dahil), boş bırakılabilir; barkod alanı ve elle/okuyucuyla barkod araması her pakette açık. Kamerayla okutma 2026-11-23'ten beri Temel dahil tüm paketlerde (`MobileBarcode`, ADR-035 ek; dal `feature/barkod-tum-paketler`, BE `51e1f48f`, FE `3546fa86`; canlıda 2026-11-23 09:45); mal kabul, satış, ürün listesi ve ürün kartında. Önce tarayıcının yerel BarcodeDetector'ı, yoksa `barcode-detector` 3.2.3 (MIT) kütüphanesi; WASM dosyası kendi sunucumuzdan. Kamera yalnız HTTPS/localhost'ta açılır, izin reddinde elle giriş kalır. İlaç karekodundan (GS1 DataMatrix) yalnız GTIN alınır. Sözleşme backend `docs/MOBILE_BARCODE_API_CONTRACT.md`. Migration `AddProductBarcodeUniqueIndex`: canlı sürüm bu şemayı kullanıyor (canlı DB'ye bakılmadı); paylaşılan/üretim DB'de önce çift barkod kontrolü (sözleşme §6). Çalışma varsayımları (kullanıcı onayı bekliyor): pasif ürün dahil benzersizlik, ürün başına tek barkod, karekoddaki parti/SKT'nin mal kabule yazılmaması. Öneri (ayrı iş): karekoddan parti ve SKT'yi mal kabul satırına doldurmak |

### TIER-007 — Patron ekranı

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-007 |
| **Başlık** | Patron ekranı |
| **Kategori** | TIER |
| **Problem** | Birden fazla şubesi olan işletme sahibi şubeleri tek tek açarak izliyor |
| **Önerilen çözüm** | Paket: Kurumsal. Tüm şubelerin ciro, tahsilat, borç ve iş yükünü tek özette gösteren ekran |
| **Kullanıcı değeri** | Sahip işletmeyi tek bakışta görür |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (2026-11-08): main'de BE `039e53d3`, FE `6f26b27c`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). Rapor Merkezi > Yönetim > "Şubeler özeti": erişilebilen tüm aktif şubelerin ciro, tahsilat, bugünkü açık alacak, geliş, muayene ve tamamlanan randevusu; toplam satırı ve önceki döneme göre fark; telefonda şube kartları. Tarayıcıda görülmedi. Varsayımlar kullanıcı onayı bekliyor |
| **Bağımlılıklar** | TIER-001, REPORT-008 |
| **Notlar** | Sözleşme backend `docs/CLINICS_OVERVIEW_API_CONTRACT.md`. Paket yalnız Kurumsal (`PlanFeature.ClinicsOverview`); şube başına İşletme performansı her pakette kalır. Şube satırı aynı klinikle açılan özetle aynı hesap, entegrasyon testiyle sabit. Toplamda alacaklı müşteri tekil. Kapsam raporlarla aynı (Admin ve Owner kiracı geneli, diğerleri atandıkları klinikler). Yeni izin yok, migration yok. Pasif klinik listelenmez, aşı sayısı yok. Paketler tablosuna satır eklenmedi |

### TIER-008 — Çoklu kasa ve nakit yönetimi

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-008 |
| **Başlık** | Çoklu kasa ve nakit yönetimi |
| **Kategori** | TIER |
| **Problem** | Tahsilat ve gün sonu tek kasa gibi izleniyor; şube ve kasa bazında nakit takibi yok |
| **Önerilen çözüm** | Paket: Kurumsal. Birden fazla kasa, kasalar arası aktarım, kasa bazında gün sonu; ilk dilim günlük kasa kontrol ekranı (2026-11-06, SaaS taraması) |
| **Kullanıcı değeri** | Nakit farkı kasa bazında görülür |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Çoklu kasa geliştirildi (2026-11-09): main'de BE `24556f37`, FE `88156abf`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). Paket Profesyonel ve Kurumsal (kullanıcı kararı). Kasalar (silinemeyen Ana kasa), nakit tahsilat/satış/kredi iadesinde kasa seçimi (yalnız birden fazla aktif kasa varsa), kasaya giriş/çıkış (gelir/gider türüyle), kasalar arası aktarım (iki bacak, birlikte iptal), kasa bazında sayım, kasa hareketleri raporu (devreden, dönem sonu; CSV/Excel). Temel'de görünmeyen tek Ana kasa. Tarayıcıda uçtan uca denendi (masaüstü ve 375 px); Temel kilit kutusu görülmedi. Sözleşme backend `docs/CASH_REGISTERS_API_CONTRACT.md`. Yeni izinler `CashRegisters.Read`/`Manage`, `CashMovements.Create`/`Void`. Migration `AddCashRegisters` (mevcut nakit ödemeler Ana kasaya bağlanır): canlı sürüm bu şemayı kullanıyor (canlı DB'ye bakılmadı). Açık küçük işler: kasa raporunda "işlemi yapan" tahsilatta e-posta, harekette ad olarak görünüyor; ödeme detayında kasa görünmüyor. Sonraki dilimler: banka hesapları, günü kilitleme, kullanıcı başına kasa yetkisi. İlk dilim (2026-11-08, BE `cd99905c`, FE `48afaf08`): Rapor Merkezi > Gün sonu > "Kasa kontrolü": tek gün ve tek klinik için açılış ve sayılan nakit, günün nakit neti (kasa özetinin nakit satırı), olması gereken ve fark; fark varsa açıklama zorunlu. Kayıt kimin, ne zaman kaydettiğiyle tutulur; düzeltme eski kaydı gerekçeyle iptal edip yenisini yazar; son 30 günün sayımları listelenir. Tarayıcıda görülmedi. Varsayımlar kullanıcı onayı bekliyor |
| **Bağımlılıklar** | TIER-001, FIN-002 |
| **Notlar** | Sözleşme backend `docs/CASH_COUNT_API_CONTRACT.md`. Paket yalnız Kurumsal (`PlanFeature.CashManagement`); sayım okuma her pakette, gün sonu raporu her pakette aynen kalır. Yeni izinler `CashCounts.Read` ve `CashCounts.Create` (Admin, Owner, ClinicAdmin, Sekreter), `CashCounts.Correct` (Admin, Owner, ClinicAdmin); mevcut özel roller elle almalı (deploy notu). Migration `AddCashCounts`: canlı sürüm bu şemayı kullanıyor (canlı DB'ye bakılmadı). Ödeme ve tahsilat akışı değişmedi. Sonraki dilimler: birden fazla kasa, ödemeyi kasaya bağlama ve kasa bazında gün sonu, kasalar arası aktarım, kasaya giren ve çıkan nakit kaydı, günü kilitleme. Paketler tablosuna satır eklenmedi |

### TIER-009 — API erişimi

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-009 |
| **Başlık** | API erişimi |
| **Kategori** | TIER |
| **Problem** | Kurumsal müşteri kendi sistemleriyle veri alışverişi yapamıyor |
| **Önerilen çözüm** | Paket: Kurumsal. Kiracıya özel anahtarla, belgeli ve sınırlı dış API |
| **Kullanıcı değeri** | Klinik kendi araçlarını Vetinity'ye bağlar |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | İlk dilim geliştirildi (2026-11-08): main'de BE `fe77e8e3`, FE `4f7889a1`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). Kiracıya özel salt okunur anahtar (yalnız SHA-256 özeti saklanır, bir kez gösterilir), Ayarlar > API erişimi (oluştur, listele, iptal; yalnız Admin/Owner), `GET /api/external/v1/clients|pets|appointments|vaccinations` (imleçli sayfa, `updatedSince`, en çok 200 kayıt, anahtar başına 60/dk). Panel tarayıcıda görülmedi. Varsayımlar kullanıcı onayı bekliyor |
| **Bağımlılıklar** | TIER-001 |
| **Notlar** | KVKK ve kiracı izolasyonu ([ADR-040](../decisions/ADR-040-kiraci-izolasyonu-global-filtre.md)) tasarımda ele alınır. Sözleşme backend `docs/EXTERNAL_API_CONTRACT.md`; verilen alanların tek yeri `ExternalReadFeatures.cs` ve sözleşme §5. Paket yalnız Kurumsal (`PlanFeature.ExternalApi`); paket düşünce anahtarlar silinmez, istekler 403. Yeni izin `ApiKeys.Manage`. Migration `AddApiKeysAndChangeTracking` (müşteri, hayvan, randevu, aşı tablolarına `ChangedAtUtc`): canlı sürüm bu şemayı kullanıyor (canlı DB'ye bakılmadı). Hukuki sorular `HUKUKI-ONAY-LISTESI` A11. Sonraki dilimler: yazma uçları, webhook, şube kısıtlı ve süreli anahtar, silinen kaydın bildirimi, okuma denetimi. Paketler tablosuna satır eklenmedi |

### TIER-010 — Size özel geliştirmeler

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-010 |
| **Başlık** | Size özel geliştirmeler |
| **Kategori** | TIER |
| **Problem** | Kurumsal müşteri iş akışına göre küçük düzenlemeler istiyor |
| **Önerilen çözüm** | Paket: Kurumsal. Vetinity içinde kalan ekran, rapor ve çıktı düzenlemeleri; uç istekler ve ürün dışı işler değil. Sitede bu sözle yazılı (dal `feat/web-007-paketler`) |
| **Kullanıcı değeri** | Kurumsal müşteri ürünü kendi işine göre kullanır |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Düşük |
| **Durum** | Talep alma ve sınırlamanın ilk dilimi geliştirildi (2026-11-08): main'de BE `cc430755`, FE `c6384adc`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). Kurumsal kiracı Ayarlar > Size özel geliştirmeler'den başlık, konu (ekran/rapor/çıktı), hedef, ne istendiği ve öncelikle talep açar. Durumlar: Alındı → İnceleniyor → Planlandı / Kapsam dışı → Tamamlandı; kapsam dışında gerekçe kliniğe görünür. Aynı anda en çok 3 açık talep. Durumu yalnız platform yöneticisi değiştirir (`/panel/custom-development-requests`); değişiklik denetim kaydına maskeli yazılır. Alt pakette "üst pakete geç" kutusu, liste açık kalır. Site metni main'de. Tarayıcıda görülmedi. Sınır, yetki (Admin/Owner) ve durum akışı çalışma varsayımı, kullanıcı onayı bekliyor |
| **Bağımlılıklar** | TIER-001, WEB-007 |
| **Notlar** | Kullanıcı kararı (2026-11-06): uç istekler değil, proje içinde kalan düzenlemeler |

### TIER-011 — Hekim mobil uygulaması

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-011 |
| **Başlık** | Hekim mobil uygulaması |
| **Kategori** | TIER |
| **Problem** | Çalışan panele telefondan girebiliyor ama mağazadan kurulan ayrı bir uygulaması yok |
| **Önerilen çözüm** | Paket: Profesyonel ve Kurumsal. Mağaza uygulaması; panelin telefondan kullanımı (MOBILE-004) bütün paketlerde kalır |
| **Kullanıcı değeri** | Hekim hızlı erişim ve bildirim alır |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Planlandı |
| **Bağımlılıklar** | TIER-001, MOBILE-004, AK-1b; mağaza hesapları |
| **Notlar** | Dış bağımlı |

### TIER-012 — İYS ve Tarbil araştırması

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-012 |
| **Başlık** | İYS ve Tarbil araştırması |
| **Kategori** | TIER |
| **Problem** | Bu iki resmî sistemin Vetinity için kapsamı ve zorunluluğu incelenmedi |
| **Önerilen çözüm** | Paket: kilitlenmemesi önerilir (yasal işler kilitlenmez ilkesine yakın). Önce neyi kapsadıkları ve erişim koşulları araştırılır, sonra entegrasyon kararı |
| **Kullanıcı değeri** | Toplu ileti ve resmî kayıt işleri programdan yönetilebilir |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Bilinmiyor |
| **Durum** | Araştırıldı (2026-11-08): [İYS ve Tarbil araştırması](../research/iys-ve-tarbil-arastirmasi-2026-11.md). Hukuki görüş alınmadı; yorumlar çalışma varsayımı. Hukuk soruları `HUKUKI-ONAY-LISTESI` C7 |
| **Bağımlılıklar** | TIER-003 (İYS); hukuki değerlendirme |
| **Notlar** | Paket kararı araştırmadan sonra kesinleşir. TIER-003 "uzun süredir gelmedi" kuralı bu araştırmaya bağlıdır: `OwnerNotificationChannelPolicy.MarketingSendingEnabled` kapalı. Açmadan önce İYS kaydı, ileti metnindeki ret ve kimlik yükümlülükleri ve onay kanalı (bugün yalnız portal bağı) netleşmeli. Araştırma özeti: İYS kaydı ve onay kliniğin yükümlülüğü, kayıt eşiği yok; Vetinity klinik adına onay alamaz, yalnız araç sağlar. Hatırlatmalar (randevu, aşı, kontrol, borç) tanıtım içermedikçe onaysız; "uzun süredir gelmedi" ticari. 250.000'den az adresi olan klinik İYS API'ye yalnız yetkili entegratör üzerinden erişir; Vetinity'nin entegratör olması önerilmez (Tebliğ RG 18.09.2024/32666), yol: klinik İYS'ye kaydolur, entegratörü yetkilendirir, Vetinity o entegratörün API'sini kullanır; geçici yol CSV. Onay ve ret 3 iş günü içinde İYS'ye yazılmalı, ret her iletide aynı kanaldan, kimlik ve nitelik ibaresi, kayıtlar 3 yıl. `MarketingSendingEnabled` genel sabit yerine klinik başına kapı olmalı (ürün kararı, ADR). "Tarbil" HBS'nin alan adı; e-Reçete ve ATS INT-008'de; PETVET kimliklendirme yardımcısı ayrı madde olabilir; resmî web servis bulunamadı. Paket: İYS altyapısı ve HBS yardımcıları kilitlenmemeli |

### TIER-013 — AI eklentisi: kredi, kota ve fon

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-013 |
| **Başlık** | AI eklentisi: kredi, kota ve fon |
| **Kategori** | TIER |
| **Problem** | AI maliyeti kullanım başına oluşuyor; pakete sınırsız gömülürse maliyet sınırsız kalır; Temel müşterisinin AI alma yolu yok |
| **Önerilen çözüm** | [ADR-044](../decisions/ADR-044-ai-eklentisi-kredi-ve-fon.md): her pakete eklenen aylık kredi; Hızlı AI 1, Üst düzey AI 20 kredi; satın alırken ya da sonradan fon; Profesyonel 500, Kurumsal 2.000 hediye kredi; kullanım ekranı, %80 ve bitiş uyarısı; bitince yalnız AI durur; maliyet sınırları; dolar bazlı hesap, TL satış |
| **Kullanıcı değeri** | Her klinik AI'yi ihtiyacı kadar alır, Vetinity için maliyet öngörülebilir kalır |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Canlıda (kısmen, 2026-11-22 kontrolü): Kota ve hediye kredi (klinik başına aylık: Temel 0, Profesyonel 500, Kurumsal 2.000; denemede 0), kullanım ve maliyet takibi, maliyet sınırları, platform yöneticisinin elle fon tanımlaması canlıda (2026-11-20 06:30, AI-007/008). Kliniğin kendisinin ek kredi satın alması (iyzico) yok. Paket hediyesi kalır (kullanıcı kararı 2026-11-22). Not: aşağıdaki 2026-11-14 kullanıcı başına kota sayıları (100/300/800) kodda uygulanmadı; geçerli olan klinik başına paket hediyesi. Önceki durum: Planlandı (tarife örnek, gerçek kullanımla kesinleşir). **2026-11-14 değişiklik (ADR-044):** AI her pakette kotalı dahil; kota kullanıcı başına (örnek Temel 100, Profesyonel 300, Kurumsal 800 kredi/ay), klinikte havuzlanır, kişi kendi payının en çok 2 katını harcar; aşımda ek kredi; dahil kota yalnız Hızlı AI (Haiku) |
| **Bağımlılıklar** | TIER-001, AI-007, AI-008, ücretli ödemenin canlıya açılması, tek seferlik ödeme |
| **Notlar** | Pilottan sonra (kullanıcı kararı 2026-10-30). Hukuk doğrulanmadı: dövizle fiyatlama, yurt dışı veri aktarımı, fon iadesi. Çalışmadan sitede yazılmaz. Kapsama alınanlar (2026-11-06, SaaS taraması): kalan kredi ve fon, özellik bazlı tüketim ekranı (hasta adı yok); harcama sırası tek cümle; teknik hatada kredi düşmez, liste açık ("beğenmedim" kapsam dışı); "kota bitince yalnız AI durur" her yerde aynı, Fon ekle bağlantısı; "otomatik para çekilmez". **Kullanıcı kararı 2026-11-28 (ADR-044 E1–E4):** AI'yi klinik yöneticisi açar (bilgilendirme kabulüyle); yalnız tek seferlik üç boy ek kredi paketi, aylık eklenti yok; havale talebi ve iyzico kart ödemesi birlikte; satın alınan kredi 12 ay, iadesiz, önce en erken süresi dolan. Kapsam ve dilimler: [ai-kredi-satis-kapsami](../ai/ai-kredi-satis-kapsami.md). Dilim 1: Yapay zekâ ayar sayfası ve klinik aç/kapa; Dilim 2: havale talebi ve 12 ay kuralı; Dilim 3: iyzico kart. **Dilim 1 geliştirildi (2026-11-28):** BE ve FE `feature/ai-klinik-ayari` dallarında, main'e birleşmedi; `GET/PUT /api/v1/clinics/{clinicId}/ai-settings` (sözleşme backend `docs/AI_HISTORY_SUMMARY_API_CONTRACT.md` §3a), panel Ayarlar > Yapay zekâ; migration `AddClinicAiAcknowledgement` yalnız yerel DB'de |

### TIER-014 — AI altyapısı ve ilk özellik denemesi

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-014 |
| **Başlık** | AI altyapısı ve ilk özellik denemesi |
| **Kategori** | TIER |
| **Problem** | Kredi modelinin gerçek maliyeti ve Haiku'nun klinik metinlerdeki kalitesi ölçülmedi |
| **Önerilen çözüm** | Backend'de sağlayıcıdan bağımsız AI katmanı, gerçek token ve maliyet kaydı; ilk özellik hasta geçmişi özeti (AI-002; son ziyaretler, aşılar, alerjiler, süren tedaviler, son lab, her bilgiden kayda bağlantı), yalnız taslak; az sayıda klinikle deneme, sonuca göre model seçimi ve tarife |
| **Kullanıcı değeri** | Fiyat ve kalite varsayımla değil gerçek veriyle belirlenir |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Canlıda (kısmen, 2026-11-22 kontrolü): Altyapı (sağlayıcıdan bağımsız katman, token ve maliyet kaydı) ve hasta geçmişi özeti (AI-002) canlıda (2026-11-20 06:30). Pilotta erken deneme Claude API anahtarını ve bakiyeyi bekliyor; gerçek AI isteği denenmedi. Önceki durum: Planlandı. **2026-11-14:** pilotta ödeme altyapısını beklemeden ücretsiz erken deneme kararı (ADR-044 D4): yalnız Haiku, hasta geçmişi özeti, pilot kliniğe özel açma ayarı, düşük aylık harcama sınırı. Ön koşul: kullanıcı Claude Console API hesabını açıp anahtarı sunucuya girer (D5) |
| **Bağımlılıklar** | ADR-008, ADR-044, AI-002, AI-008 |
| **Notlar** | İlk özellik kullanıcı kararı (2026-11-06). Sesli not (AI-005 + AI-001) sonraya kalır. Kırmızı bayrak taraması alınmaz (ADR-008 sınırı). Deneme klinikleri bilgilendirilir; kimlik bilgisi mümkün olduğunca gönderilmez. Her gerçek istek para tutar |

## SaaS taramasından gelen işler

> Kullanıcı kararı (2026-11-06): [araştırmadaki](../research/saas-ornekleri-2026-11.md) 29 fikrin hepsi alındı. Bazıları mevcut maddelere bağlandı, eşleme belgenin sonunda. Sıra henüz belirlenmedi. Zorluklar tahmindir. Çalışmayan özellik sitede yazılmaz (ADR-034 karar 6).

### TIER-015 — Veteriner bul

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-015 |
| **Başlık** | Veteriner bul |
| **Kategori** | TIER |
| **Problem** | Hayvan sahibi yakınındaki kliniği Vetinity üzerinden bulamıyor; klinik sayfasının yeni müşteri getiren bir kanalı yok |
| **Önerilen çözüm** | `vetinity.com/veteriner/{il}/{ilçe}` ve hizmet alt sayfaları; arama ve filtre; "Şu an açık"; katılım kliniğin seçimi, varsayılan kapalı; açık sıralama ölçütü ve "Nasıl sıralıyoruz" notu, sıra ödemeyle değişmez; sonuç yoksa yakın ilçe önerisi; boş ve az klinikli sayfalar dizine alınmaz |
| **Kullanıcı değeri** | Klinik yeni müşteri kazanır, hayvan sahibi yakın kliniği kolay bulur |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Yüksek |
| **Durum** | Geliştirildi (2026-11-08): main'de BE `cc5802a7`, FE `1fb0c3f8`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde); ADR-033 geçişi 2026-11-10'da tamamlandı. Klinik Ayarlar > Veteriner bul'dan listelenmeyi açıp kapatır (varsayılan kapalı), 12 hizmetlik sabit listeden seçer, isteğe bağlı konum girer. Sayfalar `vetinity.com/veteriner/{il}/{ilçe}/{hizmet}`, site uygulamasında sunucuda çizilir; 3'ten az klinikli ve filtreli sayfalar `noindex`, site haritası `/veteriner/sitemap.xml`. Sıralama: önce "şu an açık", sonra konum verildiyse mesafe, yoksa aynı ilçe ve il. Kart: ad, il/ilçe, adres, telefon, hizmetler, saatler, en yakın müsait saat, site ve randevu bağlantısı (`?kaynak=veteriner-bul`). Sonuç yoksa aynı ildeki diğer ilçeler. Sözleşme backend `docs/VET_FINDER_API_CONTRACT.md`. Migration `AddClinicVetFinderListings`: canlı sürüm bu şemayı kullanıyor (canlı DB'ye bakılmadı). Panel ayarı tarayıcıda görülmedi. Varsayımlar: site şartı yok, "yakın ilçe" aynı il, ziyaretçi konumu yaklaşık 1 km'ye yuvarlanır ve saklanmaz |
| **Bağımlılıklar** | TIER-002, ADR-033 (`www` geçişi; kullanıcı söyleyince), TIER-017 |
| **Notlar** | Fikir CodeBody "Uzman bul". Kararlar [ADR-047](../decisions/ADR-047-veteriner-bul.md) (kullanıcı, 2026-11-08): tüm paketlerde, yeni müşteri ücreti yok, sıralama yakınlık ve "şu an açık" (ödemeyle değişmez), katılım kliniğin seçimi ve varsayılan kapalı, ilk sürümde yorum ve puan yok, "en iyi" gibi söz yok. Yayın ADR-033 geçişiyle |

### TIER-016 — Randevu talebinde kaynak bilgisi

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-016 |
| **Başlık** | Randevu talebinde kaynak bilgisi |
| **Kategori** | TIER |
| **Problem** | Klinik, talebin nereden geldiğini ve vitrinin ne getirdiğini göremiyor |
| **Önerilen çözüm** | Talepte kaynak alanı (Veteriner bul, kendi sayfa, portal, telefon) ve kliniğe basit özet |
| **Kullanıcı değeri** | Klinik vitrinin getirisini rakamla görür |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Düşük |
| **Durum** | Geliştirildi (2026-11-08): main'de BE `cd5573d5`, FE `5c669bff`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). Talepte kaynak: Klinik bağlantısı, Kendi sitesi, Portal, Telefon / elle, Veteriner bul; eski talepler "Bilinmiyor". Kaynağı sunucu belirler (site `?kaynak=site` ekler, bilinmeyen değer klinik bağlantısı, portal talebi her zaman Portal); yalnız istatistik, kişisel veri değil. Panelde liste ve detayda rozet, Talepler sayfasında dönem için kaynak başına talep ve onaylanan sayısı. Telefon ve Veteriner bul değerleri tanımlı ama henüz üretilmiyor. Sözleşme backend `docs/ONLINE_APPOINTMENT_API_CONTRACT.md` §14. Migration `AddAppointmentRequestChannel`: canlı sürüm bu şemayı kullanıyor (canlı DB'ye bakılmadı). Panel tarayıcıda görülmedi |
| **Bağımlılıklar** | ADR-042, ADR-047 (Veteriner bul beklenmeden yapıldı) |
| **Notlar** | Müşteri eşleme yapılırsa KVKK aydınlatması gözden geçirilir |

### TIER-017 — Herkese açık en yakın müsait saat

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-017 |
| **Başlık** | Herkese açık en yakın müsait saat |
| **Kategori** | TIER |
| **Problem** | Klinik sayfasında yalnız Randevu düğmesi var; müşteri uygun saati görmeden talep bırakıyor |
| **Önerilen çözüm** | Kliniğin online randevuya açtığı boş saatler klinik sayfasında ve Veteriner bul kartında görünür; saat seçilip talep bırakılır, klinik onaylayınca kesinleşir |
| **Kullanıcı değeri** | Talep doğru saate gelir, ileri geri arama azalır |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (2026-11-08): main'de BE `be317e9a`, FE `5c643119`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). Herkese açık uç `GET /api/v1/public/sites/{slug}/next-available-slots` yalnız gün ve saat döner, hesap bağlantı formunun müsaitliğinden gelir ("Diğer / emin değilim": 30 dk, tüm hekimler). Saatler sitenin Randevu sayfasında görünür; seçilen saat portal talep formuna hazır gider (`?saat=`), seçilen nedene uymazsa form başka saat ister; talep klinik onaylayınca kesinleşir. Klinik gösterimi Ayarlar > Online randevu'dan kapatabilir (varsayılan açık, çalışma varsayımı). Migration `AddOnlineBookingShowNextAvailableSlots`: canlı sürüm bu şemayı kullanıyor (canlı DB'ye bakılmadı). Veteriner bul kartı TIER-015'e kaldı. Panel ayarı tarayıcıda görülmedi |
| **Bağımlılıklar** | ADR-042, APPT-008, TIER-002 |
| **Notlar** | "Kesin randevu" değil "talep" dili. Takvimle tutarlılık ve aynı anda seçim tasarımda ele alınır |

### TIER-018 — Bekleme listesi

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-018 |
| **Başlık** | Bekleme listesi |
| **Kategori** | TIER |
| **Problem** | İptal olan saat boş kalıyor, erken gelmek isteyen müşteriye elle aranıyor |
| **Önerilen çözüm** | Üst paket adayı. Müşteri listeye yazılır; saat boşalınca sıradakine otomatik teklif gider, kabul edilirse randevu oluşur |
| **Kullanıcı değeri** | Boş saat dolar, kliniğin geliri korunur |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (2026-11-09): main'de BE `5df46457`, FE `6ca903fd`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). Paket Profesyonel ve Kurumsal (kullanıcı kararı 2026-11-09). Personel panelden hasta sahibini ve hayvanı listeye ekler (istenen hekim, tür, tarih aralığı, gün ve saat tercihi, not); sıra eklenme zamanı, klinik kaydırabilir ya da kapatabilir. Randevu iptal edilince sıradaki uygun kayda e-postayla tek kullanımlık teklif gider (TIER-019 bağlantı tablosu; açmak durum değiştirmez). Teklif 2 saat ya da randevudan 1 saat öncesine kadar geçerli; süre dolunca ya da retle sıradakine geçilir; aynı saat için tek açık teklif. Kabulde randevu oluşur; saat dolduysa "saat doldu" denir. İşlem iletisidir, hatırlatma tercihine uyar. Bugün ve iptal ekranında "uygun X kişi var", kayıt geçmişi, kabul bildirimi, denetim kaydı. Otomatik teklif Randevu varsayılanlarından kapatılabilir (varsayılan açık). Sözleşme backend `docs/WAITLIST_API_CONTRACT.md`. Migration `AddWaitlist`: canlı sürüm bu şemayı kullanıyor (canlı DB'ye bakılmadı). Varsayımlar: sahip kendini ekleyemez, süreler, 3 günlük otomatik pencere. Panel ve portal tarayıcıda görülmedi |
| **Bağımlılıklar** | TIER-001, TIER-019 |
| **Notlar** | Fikir Jane App. Mesaj işlem iletisi olarak ayrılır (TIER-012); hasta sahibinin tercihine uyar |

### TIER-019 — Hatırlatmada onayla / iptal et

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-019 |
| **Başlık** | Hatırlatmada onayla / iptal et |
| **Kategori** | TIER |
| **Problem** | Müşteri gelemeyeceğini bildirmek için aramak zorunda; klinik son anda boş saatle kalıyor |
| **Önerilen çözüm** | Randevu hatırlatmasında güvenli, tek kullanımlık "onayla" ve "iptal et" bağlantısı; sonuç Bugün ekranına ve randevuya düşer |
| **Kullanıcı değeri** | Gelmeme azalır, boşalan saat erken görülür |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (2026-11-08): main'de BE `ca7b24cd`, FE `a9bb8432`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). Hatırlatma e-postasında tek kullanımlık "onayla / iptal et" bağlantısı; portalda kimliksiz `/randevu-yanit` sayfası, açmak durumu değiştirmez, eylem POST ile. Onay durumu değiştirmez, Bugün ve randevu detayında "Sahip onayladı" rozeti. İptal mevcut geçişle, neden "sahip e-postadan iptal etti", klinik bildirim merkezine düşer. Klinik iptal bağlantısını "Randevu varsayılanları"ndan kapatabilir (varsayılan açık). Token yalnız SHA-256 özetli, randevuya bağlı, randevu saatinde dolar; geçersiz bağlantıda sebep ayırt edilmez. Sözleşme backend `docs/APPOINTMENT_OWNER_LINK_API_CONTRACT.md`. Migration `AddAppointmentOwnerLinks`: canlı sürüm bu şemayı kullanıyor (canlı DB'ye bakılmadı). Panel tarayıcıda görülmedi. Yeniden zamanlanan randevuda eski bağlantı geçersiz olur, yeni saat için bir hatırlatma yeni bağlantılarla gider (düzeltme 2026-11-09, BE `8be30f0f`) |
| **Bağımlılıklar** | APPT-013, APPT-014 |
| **Notlar** | Bağlantı giriş istemez; yetki ve süre sınırı tasarımda ele alınır |

### TIER-020 — Hatırlatmada takvime ekle

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-020 |
| **Başlık** | Hatırlatmada takvime ekle |
| **Kategori** | TIER |
| **Problem** | Müşteri randevuyu kendi takviminde görmediği için unutabiliyor |
| **Önerilen çözüm** | Onay ve hatırlatma iletisine Google Takvim bağlantısı ve .ics dosyası |
| **Kullanıcı değeri** | Randevu unutulma ihtimali azalır |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Düşük |
| **Durum** | Geliştirildi (2026-11-08): main'de BE `a54d53aa`, FE `ff235664`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). Randevu hatırlatma e-postasına ve online talebin onay e-postasına Google Takvim ve .ics bağlantısı; portalda `/randevu-yanit` ve Randevularım'da "Takvime ekle" düğmeleri. Kayıtta yalnız klinik adı, adresi, telefonu, hayvan adı ve saat; teşhis, not, hekim yok. Saatler UTC, 1 saat önce uyarı. .ics bağlantısı TIER-019 bağlantı tablosunda ayrı, eylem yapamayan takvim tokeniyle; iptal ve yeniden zamanlamada geçersiz. Sözleşme backend `docs/APPOINTMENT_OWNER_LINK_API_CONTRACT.md` §8. Migration `AddAppointmentOwnerLinkPurpose`: canlı sürüm bu şemayı kullanıyor (canlı DB'ye bakılmadı). Üretimde `App:BaseUrl` gerekli. Randevularım ekranı ve gerçek takvim uygulamasına içe aktarma görülmedi. Yeniden zamanlanan randevuya yeni saat için hatırlatma gider (2026-11-09) |
| **Bağımlılıklar** | APPT-013 |
| **Notlar** | APPT-032'nin ilk dilimi; takvim aboneliği orada kalır |

### TIER-021 — Rakip programdan veri aktarımı ve kurulum görüşmesi

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-021 |
| **Başlık** | Rakip programdan veri aktarımı ve kurulum görüşmesi |
| **Kategori** | TIER |
| **Problem** | Eski programdaki veri, geçişin en büyük engeli olabilir |
| **Önerilen çözüm** | Mevcut içe aktarma üzerine yaygın rakip dosyalarına hazır eşleme, kapsamı açık geçiş desteği ve kurulum görüşmesi |
| **Kullanıcı değeri** | Klinik verisini kaybetmeden daha kolay geçer |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Orta |
| **Durum** | Geliştirildi (2026-11-09): main'de BE `f242b3da`, FE `dd4f5a63`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). İçe aktarmada "Hangi programdan geliyorsunuz?" (Kolayvet, E-vet, Genel Excel/CSV); seçime göre hazır sütun eşlemesi ("Hazır" etiketi), kullanıcı düzeltir; profiller backend'de tek yerde (`ImportSourceProfiles`), seçilen profil partide saklanır. Panelde "Geçiş desteği" talebi (program, yaklaşık kayıt sayısı, uygun gün ve saat aralıkları, not); her pakette açılır, Kurumsal'da ücretsiz, diğerlerinde "ücretli, fiyat size bildirilecek" (`PlanFeature.FreeMigrationSupport`, kodda tutar yok); kurulum görüşmesi 1 saat; kapsam müşteri, hasta, aşı geçmişi. Talep TIER-010 kaydının yeni konusu, platform talepler sayfasında "Geçiş desteği" filtresiyle. Sözleşme backend `docs/IMPORT_API_CONTRACT.md` §4.5, §7.15 ve `docs/CUSTOM_DEVELOPMENT_REQUESTS_API_CONTRACT.md` §11. Migration `AddDataMigrationSupport`: canlı sürüm bu şemayı kullanıyor (canlı DB'ye bakılmadı). Panel tarayıcıda görülmedi. **2026-11-25 kullanıcı kararı (ADR-035 eki):** geçiş desteği ve kurulum görüşmesi tüm paketlerde ücretsiz; kapsam içe aktarmanın aktardığı her şey (müşteri, hasta, aşı, klinik geçmiş, açık bakiye ve hesap hareketleri, gelecek randevular, ürün ve hizmet kartları). Dal `feature/gecis-destegi-herkese` (migration yok): BE `4070f605`, `77f5e34d`; FE `801578fc`; main'e birleşmedi, canlıda değil |
| **Bağımlılıklar** | ADR-019, TIER-010 |
| **Notlar** | Kullanıcı kararları (2026-11-09): önce Kolayvet ve E-vet, geçiş desteği Kurumsal'da ücretsiz, kurulum görüşmesi 1 saat. Eşlemelerin hiçbiri gerçek dosyayla doğrulanmadı: Kolayvet için kamuya açık sütun adı bulunamadı (profil eşlemesiz), E-vet eşlemeleri rakip incelemesindeki ekran sütunlarından, aşı için yok. Gerçek dosya gelince yalnız `ImportSourceProfiles` düzeltilip doğrulandı işaretlenir (pilot klinikten örnek dosya istenecek). KVKK: dosya e-postayla gönderilmez, klinik panele yükler, destek kliniğin izniyle ekran paylaşımında yardım eder; hukuk soruları `HUKUKI-ONAY-LISTESI` A12. Varsayımlar: aynı anda tek açık geçiş talebi, yalnız Admin/Owner açar |

### TIER-024 — Tam veri geçişi (klinik geçmiş, bakiye, hesap hareketleri, randevu, ürün)

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-024 |
| **Başlık** | Tam veri geçişi |
| **Kategori** | TIER |
| **Problem** | Büyük ve eski programdan geçen klinik muayene, bakiye ve randevu geçmişini bırakmaz; içe aktarma yalnız müşteri, hasta ve aşıyı alıyordu |
| **Önerilen çözüm** | İçe aktarmaya dört yeni tablo (klinik geçmiş, hesap hareketleri, gelecek randevular, ürün ve hizmet kartları) ve müşteride açık bakiye; finans, kasa, defter ve e-belge yalıtımı; yeni türler için geri alma kuralı |
| **Kullanıcı değeri** | Klinik geçmişini ve alacağını kaybetmeden geçer |
| **Öncelik** | P1 |
| **Tahmini zorluk** | Büyük |
| **Durum** | Geliştirildi ve canlıda (main'e birleşti; canlı yayın 2026-11-14). Karar [ADR-048](../decisions/ADR-048-tam-veri-gecisi.md); sözleşme backend `docs/IMPORT_API_CONTRACT.md` bölüm 12. **2026-11-14 pilot doğrulaması (E-vet):** sahibi değişen hayvan, aynı adlı hasta belirsizliği, zincirleme eleme, sahipsiz hasta, erken tamamlanmış görev ve ekran anlaşılırlığı bulguları; B1–B7 düzeltmeleri canlıda (2026-11-14 02:40 yayını, backend `d56a01c5`, panel `9420ca94`; örnek dosyada hatalı hasta 8→0, aşı 162→11, klinik geçmiş 72→19). Kalan küçük iş: aynı sahipte aynı adlı iki canlı hasta için kullanıcıya seçim ekranı, adı 2 harften kısa müşteriler. Pilot aktarma yeniden yapılacak ([bulgular](../research/evet-pilot-aktarma-bulgulari-2026-11-14.md)) |
| **Bağımlılıklar** | ADR-019, TIER-021, FIN-007 (açılış bakiyesi içe aktarmada çözülür) |
| **Notlar** | Alınmaz: belge/ek, stok miktarı, alacak (negatif) bakiye, geçmiş randevu, yapılandırılmış reçete/lab. Geçiş desteği talebinin kapsam metni yeni kapsama göre güncellendi (2026-11-25, TIER-021) |

### TIER-022 — İlk hafta rehberleri

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-022 |
| **Başlık** | İlk hafta rehberleri |
| **Kategori** | TIER |
| **Problem** | Yeni kullanıcı işini hangi sırayla öğreneceğini bilmiyor |
| **Önerilen çözüm** | Ön büro ve hekim için kısa, role göre "ilk hafta" adımları; yardım araması sonra |
| **Kullanıcı değeri** | Klinik programa daha hızlı alışır, destek yükü azalır |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Düşük |
| **Durum** | Geliştirildi (2026-11-09): main'de FE `fcb8f5f0`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). Bugün'de rolüne göre (ön büro, hekim, yönetici) 7 adımlık kapatılabilir kart; adımlar rol bazlı kullanıcı kılavuzundan, yalnız pakete bağlı olmayan ekranlara; adımın işi kaydedilince kendiliğinden, ya da elle işaretlenir; durum tarayıcıda kullanıcı başına; ilk görüldüğü günden 14 gün açılır, kullanıcı menüsünden yeniden açılır. Tarayıcıda yalnız yönetici görünümü denendi. Açık (küçük): kesin 14 gün için hesap özetine kullanıcının oluşturulma tarihi eklenebilir |
| **Bağımlılıklar** | — |
| **Notlar** | İçerik bakımı gerekir; AI ile arama TIER-014'ten sonra değerlendirilir |

### TIER-023 — Paketler sayfası okunurluğu

| Alan | Değer |
|---|---|
| **Kimlik** | TIER-023 |
| **Başlık** | Paketler sayfası okunurluğu |
| **Kategori** | TIER |
| **Problem** | 35 satırlık tablo uzun, kartlarda fark tek bakışta okunmuyor |
| **Önerilen çözüm** | Tabloda "Sadece farkları göster"; kartlarda "önceki paketin tümü, artı şunlar"; kartta kimin için olduğu; AI çalışınca AI satırında "Eklenti gerekir" etiketi |
| **Kullanıcı değeri** | Klinik doğru paketi daha hızlı seçer |
| **Öncelik** | P2 |
| **Tahmini zorluk** | Düşük |
| **Durum** | Geliştirildi (2026-11-09): main'de FE `e483b123`; **canlıda** (2026-11-14 git kontrolü: canlı sürümde). Tabloda "Sadece farkları göster" (varsayılan kapalı, 48 satırdan 14'e). Kartlar bir önceki paketin tümü artı farkı sayıyor ve "Kimin için" satırı var; maddeler `PRICING_FEATURE_ROWS`'tan. Satıra `badge` alanı (AI çalışınca "Eklenti gerekir"). Destek satırı kullanıcı kararını bekliyor |
| **Bağımlılıklar** | WEB-007 |
| **Notlar** | Metin `PRICING_FEATURE_ROWS` verisinden üretilir, kopyalanmaz |

## REF — Klinik başvuru bilgisi

### REF-001 — İlaç rehberi ve lab değer işareti

| Alan | Değer |
|---|---|
| **Kimlik** | REF-001 |
| **Başlık** | İlaç rehberi ve lab değer işareti |
| **Kategori** | REF |
| **Problem** | Hekim reçete yazarken ürünün etken maddesini, hedef türünü ve onaylı ürün bilgisini başka bir siteden arıyor; lab sonucu serbest metin olduğu için düşük/yüksek değerler ve önceki sonuçlarla değişim görünmüyor. E-vet'te ayrı İlaç Rehberi ve DataVet Lab ekranları var (kullanıcı, 2026-11-12: "bizim bunları da yapmamız lazım") |
| **Önerilen çözüm** | Dilim 1: global, salt okunur ruhsatlı ürün kataloğu (Bakanlık HBS ruhsatlı veteriner ilaçları; yalnız olgu alanları; Ürün Özellikleri Özeti'ne bağlantı, metin kopyalanmaz) ve etken madde, ürün, ruhsat sahibine göre arama. Dilim 2: ürün kartında isteğe bağlı katalog bağı; reçete ve uygulamada etken madde ve engellemeyen hedef tür notu; etken maddeye göre stoktaki ürünler. Dilim 3: lab sonucunda isteğe bağlı yapılandırılmış satırlar (parametre, değer, birim, sonuçla gelen referans aralığı), hesaplanan düşük/normal/yüksek işareti ve aynı parametrenin eğilimi. Olası tanı listesi ve ilaç etkileşimi **kapsam dışı** |
| **Kullanıcı değeri** | Reçete ve stokta doğru ürün bilgisi iş akışının içinde; lab sonuçları okunur ve karşılaştırılabilir; cihaz entegrasyonu ve AI lab özeti için yapılandırılmış veri |
| **Öncelik** | P2 (öneri) |
| **Tahmini zorluk** | Orta (Dilim 1–2), Orta (Dilim 3) |
| **Durum** | Dilim 2–3 yayında (2026-11-22): lab değer satırları, düşük/normal/yüksek işareti, önceki değer ve eğilim; ilaç rehberi modeli, arama ekranı, ürün bağı ve reçetede hedef tür notu. Katalog boş; toplu veri Bakanlık izniyle. ([ADR-049](../decisions/ADR-049-ilac-rehberi-ve-klinik-basvuru.md) kabul edildi, 2026-11-16; tanı desteği AI-105 ile, kural tabanlı ekran yok). Dilim 1'in verisi Bakanlık iznine bağlı: talebi kullanıcı gönderir, izin gelmeden toplu alım yok; model ve ekran işi paralel başlayabilir. Roadmap'e alınmadı |
| **Bağımlılıklar** | ADR-049; Dilim 3 için INT-001 isteğe bağlı; AI-105 bu veriyi sonradan kullanır |
| **Notlar** | Kaynak HBS sorgusu 2026-11-15'te 1.749 kayıt; etken madde adları normalize değil, eşleme bizde. Rakip içeriği alınmaz; görünüm kopyalanmaz. Tanı, doz ve tedavi önermez; "olası teşhis", "%" ifadesi kullanılmaz (ADR-008, AI-105 ile tutarlı). Global referans aralığı tablosu sunulmaz (aralık laboratuvara özgü). Paket önerisi: her pakette. Nekropsi ve semptom "olası hastalık" ekranları için madde açılmadı → [e-vet.md](../competitors/e-vet.md#nekropsi-modül) |

## İlgili belgeler

- [Roadmap](../roadmap/roadmap.md)
- [Stratejik kararlar (ADR)](../decisions/ADR-001-self-service-trial-strategy.md)
- [UX navigasyon](../ux/navigation.md)
