# ADR-055 — KVKK silme talebi: müşteri ve hayvanlarının anonimleştirilmesi

## Durum

**Kabul edildi (2026-11-29).** Kullanıcı kararı (süreç denetimi B grubu, bulgu 54): "Müşteri ve hayvanları için anonimleştirme aracı yap: yasal saklama gereken klinik ve mali kayıtlar korunur, kişisel veri anonimleşir. Denetim izi tutulsun, onay iki adımlı olsun; talep tamamlanınca portal yanıtı gitsin." Alan ayrıntıları mevcut koddan ve saklama politikası taslağından türetildi. **Hukuki görüş alınmadı.** Aşağıda dayanağı kesin olmayan her madde **"araştırılmalı"** diye işaretlidir; hukuk farklı derse yalnız o satırın sütunu değişir, akış ve uç değişmez. İlgili: [ADR-054](ADR-054-musteri-hasta-yumusak-silme.md) K7 (yumuşak silme KVKK silmesi değildir), [ADR-041](ADR-041-portal-hesap-silme.md) (portal hesabı anonimleştirme deseni), [ADR-032](ADR-032-kvkk-riza-surum-kaydi-ve-veri-kopyasi.md) (veri kopyası), [ADR-039](ADR-039-birim-is-tek-commit.md) (tek işlem), backlog [PORTAL-007](../backlog/feature-backlog.md#portal-007--portal-kvkk-sürümlü-kabul-bildirim-tercihi-veri-talebi), süreç [operations/kvkk-talep-sureci.md](../operations/kvkk-talep-sureci.md), [saklama ve imha politikası](../legal/saklama-ve-imha-politikasi.md).

## Bağlam

- Portaldan gelen "Verilerimle ilgili talep" (`OwnerDataRequest`, tür `Erasure`) kliniğin gelen kutusuna düşüyor. Tamamlamak yalnız yanıt notu yazmak; talepten müşteri kartına bağlantı ve silme aracı yok (süreç denetimi bulgu 54). Süreç belgesi silmeyi "geliştirici + yedek + onayla elle" yapılacak bir iş olarak bırakmıştı.
- Müşteri kartındaki "Sil" yumuşak silmedir; kişisel veriyi silmez ve anonimleştirmez (ADR-054 K7). Silme penceresi "KVKK silme talebi için bu işlem kullanılmaz" diyor ama doğru aracı göstermiyor (bulgu 53).
- Saklama politikası taslağı: ödeme, makbuz, fatura ve ticari defter belgeleri 10 yıl (VUK m.253, TTK m.82); muayene, tedavi, aşı, reçete ve resmî defter süreleri "veteriner mevzuatı belirler" diye boş; "yasal saklama zorunluluğu bulunan veri silinmez; hasta kaydının tıbbi bütünlüğü nedeniyle silme yerine kısıtlama/anonimleştirme uygulanabilir" (bölüm 4).
- Mevcut kod (backend `fix/surec-denetimi` `b1463064`, salt okuma):
  - Müşteri adı geçmiş kayıtlara (ücret, ödeme, muayene, defterler, raporlar) kopya olarak değil, `ClientId` ile canlı birleştirmeyle bağlanıyor. Müşteri satırındaki ad değişince bütün geçmiş yüzeylerde yeni ad görünür.
  - Kişisel verinin kopyalandığı yerler: e-belge alıcısı (`EDocumentBuyer`: ad, kimlik/vergi no, adres, e-posta), portal daveti (`OwnerPortalInvite.Email`), online randevu talebi (`AppointmentRequest`: iletişim adı, e-posta, telefon, not, hayvan adı), hatırlatma gönderim günlüğü (`ReminderDispatchLog`: alıcı adı ve e-postası), Query DB okuma modelleri (ad, telefon, e-posta; `client.updated.v1` ile güncellenir), sistem e-posta kuyruğu (`OutboxMessages`, kiracı sütunu yok, silinmiyor), denetim kaydı (`AuditLogs`, kişisel metinler maskeli).
  - Portal hesabı (`OwnerAccount`) Vetinity'nindir ve kiracılar üstüdür; kendi silme akışı var (ADR-041).

## Kararlar

### K1 — Anonimleştirme ayrı, geri alınamaz bir müşteri işlemidir

- Kapsam her zaman **müşteri ve bütün hayvanlarıdır** (silinmiş hayvanlar dahil). Talep kişinin kendi verisi içindir; hayvan kayıtları o kişiye bağlıdır. Hayvana tek başına anonimleştirme yok.
- Kural tek yerde: `Client.Anonymize(...)` ve `Pet.Anonymize(...)`; uygulama katmanında tek komut `AnonymizeClientCommand` her şeyi **tek işlemde** (tek `SaveChanges`, ADR-039) yapar.
- Anonimleştirilen müşteri aynı anda yumuşak silinir (ADR-054 K1): günlük listelerden, aramadan ve hatırlatmalardan kalkar. Ek olarak `AnonymizedAtUtc` ve `AnonymizedByUserId` yazılır; bu iki alan kalıcı işlem izidir.
- **Geri yükleme yok:** anonimleştirilmiş müşteri ve hayvanında geri yükleme `409 Clients.Anonymized` / `Pets.Anonymized`. Gerekçe: geri döndürülebilen anonimleştirme anonimleştirme değildir.
- Yumuşak silme (ADR-054) değişmez; yanlış ya da mükerrer kart için kalır.

### K2 — Hangi alan silinir, hangisi anonimleşir, hangisi saklanır

"Silinir": değer boşaltılır. "Anonimleşir": alan zorunlu olduğu için sabit, kimliksiz bir değer yazılır. "Saklanır": değişmez.

**Müşteri (`Client`)**

| Alan | İşlem | Gerekçe / dayanak |
|---|---|---|
| Ad soyad | Anonimleşir: "Anonim müşteri" | Geçmiş kayıtlar ada canlı bağlı; boş ad listeleri bozar. Sabit metin kimseyi tanımlamaz |
| E-posta, telefon, normalize telefon, adres, notlar | Silinir | Saklama yükümlülüğü bilinmiyor; iletişim verisi ilişki bitince gereksiz |
| T.C. kimlik no, vergi no, vergi dairesi, ticari unvan, fatura il/ilçe/adres, kişi türü | Silinir | Kesilmiş belgelerdeki kopya ayrı saklanır (aşağıda e-belge). Karttaki değer yalnız yeni belge içindir |
| İletişim kanalı tercihi | Silinir (yok) | — |
| Hatırlatma istemiyor | `true` olur | Kayıt silinmiş olsa da hatırlatma kuralı ikinci bir güvence olarak kapanır |
| KVKK rıza durumu, tarihi, işaretleyen, metin sürümü ve özeti | Saklanır | İşlemenin hukuka uygunluğunun ispatı. **Araştırılmalı:** anonimleştirmeden sonra saklama gerekip gerekmediği (HUKUKI-ONAY-LISTESI A9) |
| Kimlik, kiracı, oluşturma ve silme zamanları | Saklanır | Kimliksiz teknik veri |

**Hayvan (`Pet`)**

| Alan | İşlem | Gerekçe / dayanak |
|---|---|---|
| Ad | Anonimleşir: "Anonim hasta" | Geçmiş kayıtlar ada canlı bağlı |
| Notlar, uyarı notu | Silinir | Serbest metin; sahibine dair bilgi içerebilir |
| Mikroçip, pasaport/küpe no, özel protokol no, HBS hayvan kimliği | Silinir | Ulusal kayıt üzerinden sahibine götürür. Resmî kayıt bakanlık sisteminde (HBS/PETVET) durur. **Araştırılmalı:** kuduz aşısı ve resmî defter kaydında kimlik numarasının klinikte de saklanma zorunluluğu (HUKUKI-ONAY-LISTESI B1, B5) |
| Tür, ırk, cinsiyet, doğum tarihi, renk/desen, kilo, kısırlaştırma, uyarı bayrakları, yaşam durumu, vefat tarihi | Saklanır | Hayvanın klinik verisi; sahip bilgisi olmadan kimseyi tanımlamaz |

**Klinik ve mali kayıtlar**

| Kayıt | İşlem | Gerekçe / dayanak |
|---|---|---|
| Muayene, tedavi, aşı, reçete, lab, görüntüleme ve ekli dosyalar, yatış, vital, bakım talimatı, uygulama, geliş, randevu, ek notlar | Saklanır; anonim müşteri ve hayvana bağlı kalır | Tıbbi bütünlük ve kesinleşmiş kaydın değişmezliği (ADR-013). **Araştırılmalı:** veteriner mevzuatındaki saklama süresi (saklama politikası "süre: mevzuat") |
| Serbest metin klinik alanlar (anamnez, bulgu, not…) | Saklanır, taranmaz | Klinik içeriktir; otomatik ayıklama güvenilir değil. Araç kullanıcıya "serbest metinlerde sahibin adı geçiyorsa ek notla düzeltin" der. **Araştırılmalı:** bunun yeterliliği |
| Resmî defterler (muayene, reçete, aşı, narkotik) | Saklanır; sahip adı "Anonim müşteri" görünür | Defterler müşteri kartından canlı okunur. **Araştırılmalı:** resmî defterde sahip kimliğinin saklanma zorunluluğu (B1). Zorunluysa anonimleştirmeden önce defter çıktısı alınır ya da talep o kısım için gerekçeyle reddedilir |
| Ücret, ödeme, kredi, satış, kasa hareketleri, gün sonu | Saklanır | Mali kayıt (VUK m.253, TTK m.82; saklama politikası 10 yıl). Tutarlar ve tarihler değişmez |
| E-belge ve alıcı bilgisi (ad, kimlik/vergi no, adres, e-posta) | Saklanır | Kesilmiş fatura/e-arşiv belgesi; içeriği değiştirilemez (VUK). **Araştırılmalı:** e-arşivdeki alıcı e-postasının saklama kapsamına girip girmediği |
| HBS bildirimleri | Saklanır | Bakanlığa gitmiş resmî kayıt |
| İçe aktarılan klinik ve hesap satırları | Saklanır | Klinik ve mali kayıt (yukarıdaki satırlarla aynı) |

**Kopyalar ve izler**

| Kayıt | İşlem | Gerekçe |
|---|---|---|
| Portal bağı (`OwnerAccountClientLink`) | Kapanır, yeni gerekçe `ClientAnonymized` | Kişi bu kliniğin kaydını artık portalda göremez. Bağ satırı ve aydınlatma onay zamanı saklanır (kliniğin ispatı, ADR-041 K4) |
| Portal hesabı (`OwnerAccount`) | Dokunulmaz | Vetinity'nin verisidir; başka kliniklere bağlı olabilir. Kişi hesabını kendisi silebilir (ADR-041) |
| Portal davetleri | E-posta anonimleşir ("anonim" yer tutucu), bekleyen davet iptal | Davet e-postası kişisel veridir; davet satırı kliniğin izi olarak kalır |
| KVKK talepleri (`OwnerDataRequest`) | Saklanır | Başvurunun ve yanıtının ispatı (KVKK m.13). **Araştırılmalı:** başvuru kaydının saklama süresi |
| Online randevu talepleri | Bekleyen talep gerekçeyle reddedilir; iletişim adı anonimleşir, e-posta yer tutucu olur; telefon, not ve hayvan adı silinir (tür ve ırk kimlik değildir, kalır) | Talep satırı randevu geçmişinin izi olarak kalır |
| Bekleme listesi | Açık kayıt kapanır ("Müşteri anonimleştirildi"), not silinir | — |
| Hatırlatma gönderim günlüğü | Alıcı adı ve e-postası anonimleşir | Gönderim sayısı ve tarihi raporlarda kalır |
| Query DB okuma modelleri | `client.updated.v1` / `pet.updated.v1` ile güncellenir | Mevcut olay yolu (ADR-054 K11) |
| Denetim kaydı (`AuditLogs`) | Saklanır | Güvenlik kaydı, 2 yıl (saklama politikası). Kişisel metinler zaten maskeli. **Araştırılmalı:** IP bilgisinin bu süre boyunca saklanması |
| Sistem e-posta kuyruğu (`OutboxMessages`, gönderilmiş e-postaların alıcı ve içeriği) | **Bu işte değişmez** | Tabloda kiracı sütunu yok; satırı güvenli biçimde bulmak yükte metin aramasıdır. Ayrı iş: gönderilmiş e-posta satırları için saklama süresi ve periyodik temizlik. **Araştırılmalı:** süre |
| Yedekler | Değişmez; süre dolunca kendiliğinden yok olur | ADR-014 K2 (30 gün), ADR-041 ÇV-7 |

### K3 — Ön koşullar: açık iş anonimleştirmeyi engeller

- Engeller ADR-054 K5 ile **aynı okuyucudan** gelir: açık hesap (borç, tahsis edilmemiş ödeme ya da kredi), aktif yatış, bugün açık geliş, gelecek planlı randevu. Hepsi tek yanıtta: `409 Clients.AnonymizeBlocked` + `reasons`.
- Açık hesap gerekçesi: alacağın takibi kliniğin meşru menfaatidir (KVKK m.5/2-e, hakkın tesisi ve korunması). **Araştırılmalı.** Klinik ya hesabı kapatır ya da talebin o kısmını gerekçesiyle reddeder.
- Peşin müşteri (doğrudan satış sistem kaydı) anonimleştirilemez: `400 Clients.WalkInReadOnly`.
- Silinmiş müşteri anonimleştirilebilir (engel yalnız açık iştir). Anonimleştirilmiş müşteriyi yeniden anonimleştirmek işlem yapmadan başarı döner.

### K4 — Onay iki adımlıdır

1. **Önizleme** (`GET /clients/{id}/anonymization-preview`): silinecek, anonimleşecek ve saklanacak kümeleri sayılarıyla gösterir (hayvan sayısı, klinik kayıt sayısı, mali kayıt sayısı, kapanacak portal bağı, e-belge), engelleri ve bağlı açık KVKK taleplerini listeler. Yazma yapmaz.
2. **Onay** (`POST /clients/{id}/anonymize`): gövdede kullanıcının elle yazdığı müşteri adı (`confirmationName`) sunucuda karttaki adla karşılaştırılır (Türkçe büyük/küçük harf ve boşluk duyarsız). Uymazsa `400 Clients.AnonymizeConfirmationMismatch`. Ayrıca satır sürümü (`rowVersion`) önizlemedeki kayıtla aynı olmalı; arada değişen kart `409 Clients.ConcurrencyConflict`.
- Gerekçe: tek tık, geri alınamayan bir işlem için yeterli değil; adı yazmak yanlış kartı seçmeyi engeller. İki kişi onayı (dört göz) kullanılmaz: küçük klinikte tek yönetici olabilir.

### K5 — KVKK talebiyle bağ ve portal yanıtı

- Panelde gelen kutusundaki talep, talebin müşteri kartına bağlantı verir. Müşteri kartında açık silme talebi varsa bant görünür ve anonimleştirme aracını açar.
- Onay gövdesi isteğe bağlı `dataRequestId` ve `responseNote` alır. Verilirse talep aynı işlemde `Completed` olur, yanıt notu yazılır ve mevcut talep yanıtı e-postası (PORTAL-007) hasta sahibinin **portal hesabı e-postasına** gider. Talep bu müşteriye ait ve açık olmalıdır (`PortalInbox.*` hataları aynen).
- Panel yanıt notunu hazır metinle doldurur; kullanıcı düzenler. Metin saklanan kayıtları ve gerekçesini söyler (saklama politikası bölüm 4: "yasal saklama zorunluluğu bulunan veri silinmez; ilgili kişiye gerekçesi bildirilir").
- Talep olmadan da anonimleştirme yapılabilir (yazılı başvuru, e-posta). Bu durumda süreç belgesindeki kayıt adımı klinikte kalır.

### K6 — Denetim izi

- Denetim eylemi `Client.Anonymize`, hedef `ClientId=…` (talepli işlemde `;DataRequestId=…`). Yükte onay adı (`ConfirmationName`) ve yanıt notu maskelenir; ad, e-posta, telefon denetime yazılmaz.
- Kalıcı iz müşteri satırındaki `AnonymizedAtUtc` ve `AnonymizedByUserId` ile bağlı talebin kaydıdır; denetim kaydının saklama süresi dolsa da işlem izlenebilir.
- Kayıt geçmişi (RECORD-002) müşteri ve hasta alanlarını izlemez; anonimleştirme orada iz bırakmaz ve eski değer saklamaz (doğrulandı: `RecordHistorySaveChangesInterceptor` izlenen türleri).

### K7 — Yetki: yeni `Clients.Anonymize`

- Varsayılan roller: işletme yöneticisi (`Admin`, `Owner`) ve klinik yöneticisi (`ClinicAdmin`). Hekim ve sekreter almaz; rol yönetiminden verilebilir.
- Gerekçe: veri sorumlusu adına yapılan, geri alınamayan işlem; `Clients.Delete` ile aynı yönetici düzeyi, ama ayrı izin: silme yetkisi verilen kişiye kalıcı veri imhası yetkisi kendiliğinden geçmemeli.
- Önizleme de aynı izinle.

### K8 — Silme penceresi doğru aracı gösterir

- Panel silme penceresi açılırken engelleri sunucudan önceden okur (`GET /clients/{id}/deletion-check`, ADR-054 K5 okuyucusu) ve borç tutarını, gelecek randevu sayısını ve en yakın randevu tarihini **silmeye basmadan önce** gösterir.
- "KVKK silme talebi için bu işlem kullanılmaz" cümlesi yetkisi olana anonimleştirme aracına bağlantı verir; yetkisi olmayana "Klinik yöneticinize iletin" der.

## Sonuçlar

- **Artı:**
  - Klinik silme talebini sistem içinde, geliştiriciye gitmeden ve tutarlı biçimde yerine getirir.
  - Geçmiş ve mali kayıtlar bozulmaz; adlar canlı bağlı olduğu için tek satırın değişmesi bütün yüzeylere yansır.
  - Talep, işlem ve yanıt tek işlemde; yarım kalmış anonimleştirme oluşmaz.
- **Eksi ve riskler:**
  - Geri alınamaz. Azaltma: iki adımlı onay, engeller, önizleme.
  - "Araştırılmalı" satırlarından biri hukuken farklı çıkarsa o alanın işlemi değişir (ör. mikroçip saklanır). Kural tek yerde (`Client.Anonymize`, `Pet.Anonymize`, komut) olduğu için değişiklik küçüktür.
  - Sistem e-posta kuyruğundaki eski e-postalar bu işte temizlenmez (K2).
  - Serbest metin klinik alanlar taranmaz.
  - Migration gerekir: müşteri ve hayvanda `AnonymizedAtUtc`, `AnonymizedByUserId`; bağ kapatma gerekçesi yeni değer (sayısal, şema değişmez). Yerel DB'de denenir; canlıya kullanıcı onayıyla.
- **Kapsam dışı:**
  - Erişim, düzeltme ve itiraz taleplerinin araçlandırılması (veri kopyası ADR-032'de var).
  - Sistem e-posta kuyruğu saklama süresi ve temizliği.
  - Kiracı (klinik hesabı) kapanışında toplu anonimleştirme.
  - Periyodik imha (saklama süresi dolan kayıtların taranması, politika bölüm 3).

## Uygulama sırası (önce backend)

1. **Sözleşme:** backend `docs/CLIENT_ANONYMIZATION_API_CONTRACT.md`; `CLIENT_PET_DELETION_API_CONTRACT.md` (silme ön kontrolü, `Clients.Anonymized`) ve `PORTAL_API_CONTRACT.md` (gelen kutusu müşteri bağlantısı, `ClientAnonymized` gerekçesi) güncellenir.
2. **Domain:** `Client.Anonymize`, `Pet.Anonymize`, bağ kapatma gerekçesi, geri yükleme reddi. Domain testleri.
3. **Kalıcılık:** yapılandırma ve migration (yerel DB).
4. **Uygulama:** önizleme sorgusu, onay komutu (engeller, ad karşılaştırması, kopyaların anonimleştirilmesi, talep kapatma ve e-posta, denetim), silme ön kontrolü sorgusu, izin ve rol bağları.
5. **Entegrasyon testleri:** alanlar beklenen biçimde; mali ve klinik kayıtlar duruyor; engeller; ad uyuşmazlığı; talep tamamlanıp e-posta kuyruğa giriyor; geri yükleme reddi; izin.
6. **Panel:** gelen kutusundan müşteri kartına bağlantı, kartta açık talep bandı, iki adımlı anonimleştirme penceresi, silme penceresinde ön kontrol ve araç bağlantısı.
