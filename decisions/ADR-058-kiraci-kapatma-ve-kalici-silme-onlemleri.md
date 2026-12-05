# ADR-058 — Kiracı (klinik hesabı) kapatma ve kalıcı silme önlemleri

## Durum

**Kabul edildi (2026-12-01).** Kullanıcı isteği: "Kiracı silme riskli, yanlışlıkla silersek her şey kaybolur, klinik sorun yaşar; buna önlem alalım." Koordinatör kapsamı verdi:
- Önce kapatma gelir, kalıcı silme kapatmadan en az 30 gün sonra yapılabilir.
- Silmeden hemen önce yedek zorunludur.
- Son 30 günde kullanım varsa silme reddedilir.
- Çift onay ve denetim izi gerekir.
- Yedekten geri dönüş yolu yazılır.

Bu belgede iki karar öneri olarak alındı ve raporda belirtildi:
- İkinci yönetici yoksa hangi bekleme süresinin uygulanacağı (K4).
- Silme işleminin panelden değil sunucudaki komutla yürütülmesi (K5).

İlgili belgeler:
- [ADR-040](ADR-040-kiraci-izolasyonu-global-filtre.md): sistem kapsamı.
- [ADR-041](ADR-041-portal-hesap-silme.md): portal hesabı.
- [ADR-054](ADR-054-musteri-hasta-yumusak-silme.md) ve [ADR-055](ADR-055-kvkk-musteri-anonimlestirme.md): müşteri düzeyinde silme ve anonimleştirme.
- [ADR-014](ADR-014-pilot-and-production-operations.md) K2: yedek.
- Backlog TRIAL-010: kiracı kapatma ve veri imha akışı.
- [Kullanım şartları](../legal/kullanim-sartlari.md) ve [veri işleme sözleşmesi](../legal/veri-isleme-sozlesmesi.md): 30 gün dışa aktarma, ardından 90 gün içinde silme.
- [İşletim kılavuzu](../operations/CANLI-ISLETIM-KILAVUZU.md) §9.

> Numara notu: koordinatör brifinde "ADR-057" yazıyordu. ADR-057 aynı gün otomatik WhatsApp işine verildi (`feature/whatsapp-cloud-api`), bu yüzden bu karar ADR-058 oldu.

## Bağlam

Mevcut durum (backend `origin/main` `8f280578`, salt okuma):

**Kapatma ve kalıcı silme**
- Platform yöneticisinin kiracıyı kapatacağı, yeniden açacağı ya da sileceği bir uç ve panel ekranı yok.
- `Tenant.IsActive` alanı ve `Tenant.Deactivate()` var ama hiçbir yer çağırmıyor.
- Platform menüsünde kiracı listesi yok (yalnız satış ortakları, deneme ölçümleri, çift ödemeler, yapay zekâ, klinik adresleri, özel geliştirme).

**Pasif kiracı bugün nerede engelleniyor** (`IsActive = false` olduğunda)
- Personel girişi `Tenants.TenantInactive` döner.
- Oturum yenileme ve klinik seçimi reddedilir.
- Yazma komutları reddedilir (randevu, muayene, ödeme vb.).
- Portal bu kiracının bağlarını göstermez (`OwnerPortalAccess`).
- Klinik sitesi 404 döner (ADR-045).
- Otomatik hatırlatma işçisi pasif kiracıyı atlar.

**Kalıcı silme aracı**
- Tek araç main dışındaki `feature/kiraci-kalici-silme` dalındaki DbMigrator `purge-tenant` komutudur:
  - Silme planını EF modelinden çıkarır.
  - Kapsam testiyle sınıflanmamış tablo kalmadığını doğrular.
  - Komut DB'yi tek işlemde siler, sonra dosyaları, sonra sorgu DB'yi.
  - `--confirm` ile kiracı adını birebir ister.
- 2026-11-23'te canlıda pilot kiracıyı silmek için kullanıldı. Yedeği operatör elle aldı. Bu araçta kapatma şartı, bekleme, etkinlik denetimi, ikinci onay ve zorunlu yedek yoktu.

**Diğer kurallar**
- Kullanım şartları ve veri işleme sözleşmesi: kapatma talebinden itibaren 30 gün dışa aktarma; ardından 90 gün içinde silme ya da anonimleştirme; yasal saklama gerektiren kayıtlar ayrı tutulur.
- Tam veri dışa aktarma (ZIP, tablo başına CSV) kliniğin yöneticisine açık. Kapalı kiracıda giriş olmadığı için klinik bunu kendisi alamaz (TRIAL-010).
- Gece yedeği: `/opt/vetinity/yedek.sh`. Komut ve sorgu DB tam yedek alınır, dosyalar `tar.gz` olur; sunucuda 14 gün, şifreli Drive'da 30 gün saklanır.
- Denetim kaydında (`AuditLogs`) kiracı sütunu yok. Silinen kullanıcıların kayıtları kiracıyla birlikte silinir; platform yöneticilerinin kayıtları kalır.

## Kararlar

### K1 — İki ayrı aşama: kapatma geri alınabilir, kalıcı silme alınamaz

- **Hesabı kapat** (`close`) veriye dokunmaz, girişi durdurur. Geri dönüşü **Yeniden aç** (`reopen`) ile olur.
- **Kalıcı silme** yalnız kapalı ve koşulları sağlayan kiracıda, onaylı bir **silme talebiyle** yapılır (K3–K5).
- Tek adımda silme yolu kalmaz. `purge-tenant` komutu `--tenant` ile yalnız `--dry-run` çalışır; gerçek silme `--request` ister (K5).
- "Platform" kiracısı (`Tenant.PlatformTenantName`) ne kapatılır ne silinir.
- Kurallar tek yerdedir:
  - Durum geçişleri: `Tenant.Close` / `Tenant.Reopen` ve `TenantDeletionRequest`.
  - Süreler ve koşullar: `TenantDeletionPolicy`.
  - Uygulama komutları ve DbMigrator aynı politikayı çağırır.

### K2 — Hesabı kapat ve yeniden aç

**Kim:** yalnız platform yöneticisi (`Platform_Admin` politikası). Klinik kullanıcıları kendi hesabını kapatamaz; kapatma talebi destek kanalından gelir.

**Kapatmanın girdileri**
- Kiracı adı birebir yazılır. Karşılaştırmada baş/son boşluk ve NFC/NFD farkı sayılmaz.
- Neden zorunludur (10–500 karakter), ör. "Sözleşme feshi, 2026-12-01 e-postası".

**Kapatmanın etkileri**
- `IsActive = false`. Ayrıca `ClosedAtUtc`, `ClosedByUserId` ve `ClosedReason` yazılır.
- Bağlamda sayılan bütün engeller kendiliğinden devreye girer: giriş, yenileme, yazma, portal, site, hatırlatma.
- Kiracının açık personel oturumları (yenileme belirteçleri) iptal edilir. Elde kalan erişim belirteci en çok 30 dakika yaşar (SEC-002).
- Veri, dosyalar, abonelik ve ödeme kayıtları olduğu gibi kalır. Kapatma iade ya da fatura işlemi yapmaz; bunlar ayrı yürür.

**Kapalı kiracının veri hakkı**
- Sözleşmedeki 30 günlük dışa aktarma hakkı platform yöneticisi üzerinden kullanılır.
- Klinik isterse platform yöneticisi tam veri paketini DbMigrator `export-tenant` ile üretip iletir.
- Silmeden önce zorunlu yedekte de aynı paket oluşur (K6).

**Yeniden aç**
- Neden zorunludur. `IsActive = true` olur, kapanış alanları temizlenir.
- Açık bir silme talebi varsa (onay bekleyen ya da onaylı) aynı işlemde iptal edilir.
- 30 günlük sayaç sonraki kapanışta sıfırdan başlar.

Hatalar:
- Zaten kapalı kiracıyı kapatmak: `409 Tenants.AlreadyClosed`.
- Açık kiracıyı yeniden açmak: `409 Tenants.NotClosed`.
- Platform kiracısı: `409 Tenants.Protected`.
- Ad uyuşmazlığı: `400 Tenants.ConfirmationMismatch`.

### K3 — Kalıcı silme talebi

Talep `TenantDeletionRequest` kaydıdır. Açmak için bütün koşullar sağlanmalıdır; sağlanmayanların hepsi tek yanıtta döner (`409 Tenants.DeletionBlocked`, `extensions.blockers`):

| Koşul | Engel kodu |
|---|---|
| Kiracı kapalı | `NotClosed` |
| Kapanıştan bu yana en az **30 gün** geçti (sözleşmedeki dışa aktarma süresiyle aynı) | `ClosedTooRecently` |
| Son **30 günde** kiracıda etkinlik yok (aşağıda) | `RecentActivity` |
| Kiracının başka açık talebi yok | `RequestAlreadyOpen` |
| Platform kiracısı değil | `Protected` |

**Etkinlik**, kiracı üyesi personelin şu kayıtlarından en yenisidir (platform yöneticileri sayılmaz):
- Giriş: oturum belirtecinin oluşma ya da son kullanım anı (`RefreshTokens.CreatedAtUtc` / `LastUsedAtUtc`, kiracı sütunuyla).
- Kayıt: başarılı denetim kaydı (`AuditLogs.OccurredAtUtc`, kiracı üyesi kullanıcıyla).

Panel bu son etkinlik anını kiracı ayrıntısında gösterir.

**Talebin girdileri**
- Kiracı adı yeniden yazılır.
- Neden zorunludur.

**Talepte saklananlar** (yazılınca değişmez)
- İsteyenin kimliği ve o anki görünen adı.
- Talep anı.
- Kiracı adının kopyası.
- Kapanış anının kopyası.

### K4 — Çift onay: ikinci platform yöneticisi, yoksa 7 günlük bekleme

Talep **onay bekliyor** (`PendingApproval`) durumunda açılır. Onaylayan kiracı adını yeniden yazar. Onay iki yoldan biriyle verilir:

1. **İkinci yönetici** (`SecondAdmin`): onaylayan, talep edenden farklı bir platform yöneticisidir. Önerilen ve varsayılan yol budur.
2. **Tek yönetici, bekleme sonrası** (`SoleAdminAfterWait`): sistemde etkin tek bir platform yöneticisi varsa, talep eden kendi talebini ancak talepten **7 gün sonra** onaylayabilir.
   - İkinci bir platform yöneticisi varken bu yol kapalıdır (`409 Tenants.DeletionSecondApproverRequired`).
   - Süre dolmadıysa `409 Tenants.DeletionApprovalTooEarly` döner ve en erken onay anı bildirilir.

Neden bu öneri:
- Bugün platformda tek yönetici (kurucu) var; zorunlu ikinci kişi işi kilitler.
- Bekleme, "yanlışlıkla" ve "aceleyle" riskini ikinci kişi kadar olmasa da giderir: karar en az iki ayrı günde, adı iki kez yazarak verilir. Toplamda kapanıştan en az 37 gün geçer.
- İkinci yönetici eklendiği gün kural kendiliğinden sıkılaşır; ayar ya da kod değişmez.

Diğer onay kuralları:
- **Onay 30 gün geçerlidir.** Bu sürede silme yapılmazsa talep yürütülemez (`ApprovalExpired`); yeniden talep açılır. Unutulmuş eski bir onayla aylar sonra silme yapılamaz.
- Talep, onaydan önce ya da sonra, tamamlanmadıkça her platform yöneticisi tarafından **iptal** edilebilir (neden zorunlu). Kiracıyı yeniden açmak da talebi iptal eder.

### K5 — Yürütme sunucuda, onaylı talep numarasıyla

Kalıcı silme panelden tetiklenmez. Sunucuda DbMigrator ile yürütülür:

```
purge-tenant --request <talep kimliği> --confirm "<kiracı adı>" --by <platform yöneticisi e-postası>
```

Nedenler:
- Yedek alma (K6) SQL Server yedek yetkisi ister; bu yetki API girişine verilmez.
- İşlem uzun sürer; API'nin durdurulması önerilir.
- Sunucu erişimi ayrı bir güvence katmanıdır: panel hesabı ele geçse bile silme yapılamaz.

Komutun sırası:
1. Talep ve kiracı okunur. K3 ve K4'ün bütün koşulları **yeniden** denetlenir (aynı politika):
   - Talep onaylı ve onayı süresi içinde.
   - Kiracı hâlâ kapalı ve kapanış anı talepteki kopyayla aynı.
   - Kapanıştan 30 gün geçmiş.
   - Son 30 günde etkinlik yok.
   - `--confirm` kiracı adıyla birebir aynı.
   - `--by` etkin bir platform yöneticisi.
2. Zorunlu yedek alınır ve doğrulanır (K6). Herhangi bir adım başarısızsa **hiçbir şey silinmez**.
3. Yedek klasörü ve anı talebe yazılır; dosya ayrıntısı `yedek.json`'dadır.
4. Silme yapılır (`TenantPurger`, eski daldaki motor).
5. Talep `Completed` olur. Talebe yürüten kişi, an ve toplam satır sayısı yazılır. Denetim kaydı yazılır.

Silme yarıda kalırsa (komut DB işlendi, dosya ya da sorgu DB adımı hata verdi), komut aynı talep numarasıyla yeniden çalıştırılır.

`--tenant <id> --dry-run` yalnız sayım yapar; hiçbir koşul ya da onay istemez, hiçbir şey yazmaz.

### K6 — Silmeden hemen önce zorunlu yedek

Yedek her silmede o an alınır. Gece yedeğine güvenilmez.

Yedek klasörü yapılandırmayla verilir:
- `TenantPurge:BackupDirectory`: komutun yazdığı dosyalar.
- `TenantPurge:SqlBackupDirectory`: SQL Server'ın gördüğü yol; verilmezse SQL Server'ın varsayılan yedek klasörü (`InstanceDefaultBackupPath`).

Her silme kendi alt klasörünü alır: `<kök>/<kiracı>/<yyyyMMdd-HHmmss-fff>/`. Yedek yarıda kalırsa bu klasör silinir.

| Parça | Nasıl | Doğrulama |
|---|---|---|
| Tam veri paketi (`veri.zip`) | Panelde kliniğe verilen tam veri dışa aktarmayla aynı paket (`DataExportPackageWriter`) | Dosya açılıp okunur; SHA-256 |
| Komut DB (`komut.bak`) ve sorgu DB (`sorgu.bak`) | `BACKUP DATABASE … WITH COPY_ONLY, CHECKSUM, INIT`. `COPY_ONLY` gece yedeği zincirini bozmaz | `RESTORE VERIFYONLY … WITH CHECKSUM` |
| Kiracı dosyaları (`dosyalar.zip`) | `FileStorage:RootPath/<kiracı>` dizini | Dosya sayısı eşleşir; SHA-256 |
| `yedek.json` | Yukarıdakilerin yolları; ZIP dosyalarının boyutu ve SHA-256 değeri (`.bak` dosyası SQL Server'ın klasöründedir, doğrulaması VERIFYONLY ile); talep ve kiracı kimliği | — |

Diğer yedek kuralları:
- **DB yedeği bütün veritabanını kapsar** (yalnız o kiracıyı değil). Bu bilinçli bir seçimdir: kiracının satırlarını ilişkileriyle eksiksiz geri getirmenin güvenilir tek yolu budur (K8).
- `RESTORE VERIFYONLY`, SQL Server'da `CREATE DATABASE` yetkisi ister. Komut, bakım girişiyle çalıştırılır (işletim kılavuzu §9.6). Doğrulama yapılamıyorsa silme yapılmaz.
- **Saklama:** silme yedeği **30 gün** saklanır (Drive kopyasıyla aynı süre), sonra kılavuzdaki adımla imha edilir. Bu süre içinde klinik verisini isterse `veri.zip` iletilir. Yedek klasörü sunucuda yalnız `root` / `mssql` okur.

### K7 — Her adım denetim kaydına yazılır; silme izi kalıcıdır

Denetim kayıtları:
- Kapatma: `Tenants.Close`.
- Yeniden açma: `Tenants.Reopen`.
- Talep: `Tenants.Deletion.Request`.
- Onay: `Tenants.Deletion.Approve`.
- İptal: `Tenants.Deletion.Cancel`.

Her kayıt kim, ne zaman ve hangi kiracı bilgisini taşır; neden yükte durur (`IAuditableRequest`). Komut yedek ve silme için `Tenants.Deletion.Execute` kaydını yazar; aktör `--by` kullanıcısıdır.

**Silme izi kiracıyla birlikte silinmez:**
- `TenantDeletionRequest` kiracıya ait tablo değildir. Kiracıyı `TargetTenantId` ile, yabancı anahtarsız gösterir ve kiracı adının kopyasını taşır.
- Silme planının kapsam testi bu tabloyu "korunur" olarak sınıflar.
- Böylece "Kim istedi, kim onayladı, kim yürüttü, ne zaman, neden, yedek nerede" sorusunun yanıtı kiracı yokken de durur.
- Platform yöneticilerinin denetim kayıtları zaten silinmez.

### K8 — Geri dönüş yolu

- **Kapalıyken:** Yeniden aç (K2). Veri kaybı yoktur.
- **Talep açık ya da onaylıyken:** talebi iptal et ya da yeniden aç.
- **Silindikten hemen sonra, API başlatılmadan:** silme API durdurulmuşken yapıldığı için DB yedeği silmenin hemen öncesindeki tam durumdur; canlı DB bu yedekle değiştirilir, veri kaybı olmaz (kılavuz §9.6 Yol A).
- **Silindikten sonra (30 gün içinde):** zorunlu yedekten geri yükleme. Adımlar işletim kılavuzu §9.6'dadır:
  1. DB yedeği canlıya **değil**, ayrı bir ada açılır.
  2. Kiracının satırları, silme planının tablo sırasının tersiyle (önce ebeveyn) canlıya kopyalanır.
  3. Dosyalar geri açılır.
  4. Kiracı yeniden açılır.
- Canlı veritabanını yedekle **değiştirmek** (bütün DB geri yükleme) yalnız silmeden hemen sonra ve başka kiracı yazmadan mümkündür. Normalde kullanılmaz, çünkü diğer kiracıların o andan sonraki verisini siler.
- **Tek komutla kiracı geri yükleme** (`restore-tenant`, aynı plandan) önerilen bir sonraki iştir. Bu ADR'de kodlanmaz; kılavuzdaki elle yol bunun yerini tutar.

### K9 — Panel: Platform menüsünde "Klinik hesapları"

Platform yöneticisine yeni bir sayfa eklenir. Başka rollerde menüde görünmez; yol `platformAdminGuard` ile korunur.

**Liste**
- Kiracı adı, durum (Açık / Kapalı / Silme onay bekliyor / Silme onaylandı), oluşturulma ve kapanış tarihi.
- Ad ile arama.

**Ayrıntı** (yan panel değil, sayfa)
- Durum, kapanış nedeni ve kimin kapattığı.
- Son etkinlik.
- Silme koşulları listesi: her biri sağlandı / sağlanmadı, en erken tarihiyle.
- Açık talep ve geçmiş talepler.

**Eylemler**
- Hesabı kapat ve Kalıcı silme talebi: kiracı adı yazılmadan düğme açılmaz.
- Yeniden aç, Onayla, İptal et.
- Onaylı talepte sunucu komutu kopyalanabilir biçimde gösterilir.

**Silinen hesaplar**
- Tamamlanan talepler (silme izi) ayrı bir bölümde listelenir.

Metinler sade ve olumlu dildedir. "Kalıcı silme geri alınamaz" uyarısı silme talebi ve onay pencerelerinde açıkça yazılır.

## Sonuçlar

**Artılar**
- Yanlışlıkla silme için en az dört engel var:
  - Kapatma ile 30 gün bekleme.
  - Etkinlik denetimi.
  - İkinci kişi ya da 7 gün.
  - Sunucu erişimi.
- Her silmeden önce doğrulanmış yedek alınır; ayrıca kliniğe verilebilecek veri paketi oluşur.
- Kapatma artık bir düğmeyle ve geri alınabilir biçimde yapılır. Bugüne kadar bunun için DB'ye elle dokunmak gerekiyordu.
- Silme izi kalıcıdır.

**Eksiler ve riskler**
- Silme yedeği bütün DB'yi içerir; 30 gün boyunca diğer kiracıların da kopyası durur. Azaltma: gece yedekleriyle aynı koruma ve süre.
- Yedekten tek kiracı geri yükleme elle ve dikkatli yapılır (K8); provası yerelde yapılmalıdır.
- Tek yöneticili dönemde ikinci kişi güvencesi yoktur; yerini 7 günlük bekleme tutar.
- Migration gerekir:
  - `Tenants` tablosuna kapanış alanları.
  - Yeni `TenantDeletionRequests` tablosu.
  
  Yerel ayrı DB'de denenir; canlıya kullanıcı onayıyla uygulanır.
- `feature/kiraci-kalici-silme` dalı bu işe alınır (main'e bu dalla birlikte girer).

**Kapsam dışı**
- Kapalı kiracının kendi girişiyle salt okunur dışa aktarması. Platform yöneticisi paketi üretip iletir.
- Kiracı kapanışında toplu anonimleştirme (ADR-055 kapsam dışı).
- Kapatmada abonelik iadesi ya da fatura.
- `restore-tenant` komutu (K8).
- Saklama süresi dolan silme yedeklerinin otomatik imhası (elle, kılavuz).

## Uygulama sırası (önce backend)

1. **Sözleşme:** backend `docs/TENANT_CLOSURE_AND_DELETION_API_CONTRACT.md`.
2. **Eski dal:** `feature/kiraci-kalici-silme` (purge motoru) bu dala alınır; kapsam testi güncel modelle geçer.
3. **Domain:** `Tenant.Close` / `Reopen`, `TenantDeletionRequest`, `TenantDeletionPolicy`. Domain testleri.
4. **Kalıcılık:** yapılandırma ve migration (ayrı yerel DB). Silme planında yeni tablo "korunur".
5. **Uygulama ve API:** liste, ayrıntı, kapat, yeniden aç, talep, onay, iptal, silinen hesaplar; denetim kayıtları.
6. **DbMigrator:** `purge-tenant --request`, zorunlu yedek, `export-tenant`; `--tenant` yalnız `--dry-run`.
7. **Testler:** domain, uygulama, ilgili entegrasyon testleri, mimari testler.
8. **Panel:** Klinik hesapları liste ve ayrıntı sayfası, pencereler.
9. **Belgeler:** işletim kılavuzu §9.6 (silme ve geri yükleme), backlog TRIAL-010 durumu.
