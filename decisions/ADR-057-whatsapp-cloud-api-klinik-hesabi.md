# ADR-057 — WhatsApp otomatik hatırlatma: kliniğin kendi Meta hesabı, Embedded Signup sonra

## Durum

**Kabul edildi (2026-12-01).** Kullanıcı kararı (2026-11-30, koordinatör aracılığıyla): NetGSM ya da başka aracı yok; Meta WhatsApp Cloud API
doğrudan, Meta fiyatıyla. Uzun vadede Vetinity Tech Provider olur ve klinik Embedded Signup ile bağlanır; bunun için Vetinity'nin şirket kaydı
gerekir, henüz yok. Şimdilik ödeme seçeneği A: klinik kendi Meta işletme hesabını açar, kendi kartıyla Meta'ya öder; Vetinity kliniğin verdiği
bilgilerle gönderir. K5 ve K9 koordinatör kararıyla onaylandı (2026-12-01); K7 ve K8 aynı gün değişti (bkz. Ek — 2026-12-01).

Uygulama: backend ve panel `feature/whatsapp-cloud-api` dalları; birleştirilmedi, yayında değil. Migration `AddWhatsAppCloudApi` (iki tablo +
`Clients` üzerinde dört izin sütunu).
Sözleşme: backend `docs/WHATSAPP_API_CONTRACT.md`. Kurulum: [operations/whatsapp-klinik-kurulumu.md](../operations/whatsapp-klinik-kurulumu.md).
Araştırma: koordinatör notu `whatsapp-otomatik-arastirma.md` (2026-11-23).

İlgili: [ADR-031](ADR-031-hasta-sahibi-portali-ve-mobil-uygulama.md) K7 / AK-6 (bildirim kanalları; "SMS yerine WhatsApp"),
[ADR-035](ADR-035-paketler-ve-fiyat.md) (paket), [ADR-036](ADR-036-hbs-ve-e-belge-entegrasyonu.md) (kliniğin kendi sağlayıcı hesabı deseni),
[ADR-046](ADR-046-ticari-ileti-gonderimi.md) (ticari ileti yalnız e-posta), [ADR-055](ADR-055-kvkk-musteri-anonimlestirme.md) (anonimleştirme).

## Bağlam

- Türkiye'de hasta sahibi iletişimi WhatsApp'ta. Rakiplerden BulutVet ve Vetiva otomatik WhatsApp hatırlatmasını her pakette sunuyor; Kolayvet
  SMS ve e-posta kullanıyor. Bugün Vetinity'de WhatsApp yalnız personelin açtığı `wa.me` bağlantısı (sistem göndermez).
- Resmî yol Cloud API: sistemin attığı her ileti Meta onaylı şablon olmalı. Türkiye utility fiyatı ileti başına yaklaşık $0,0009 (ikincil
  kaynak), 450 iletili bir klinik için ayda yaklaşık 20 TL.
- Meta "bir işletme, bir hesap" yaklaşımı izliyor: tek Vetinity numarasından birçok klinik adına göndermek politika riski taşır, yanıtlar da
  Vetinity'ye düşer. Her klinik kendi numarasından göndermelidir.
- Tech Provider ve Embedded Signup, Vetinity'nin Meta işletme doğrulamasını (vergi kaydı) ve App Review'u gerektirir; şimdilik yapılamaz.

## Kararlar

### K1 — Klinik kendi Meta hesabını bağlar (şimdi)

Klinik Meta'da işletme portföyünü, WhatsApp Business hesabını (WABA) ve numarasını kendisi açar, ödeme yöntemini kendisi ekler. Panelde
Ayarlar › WhatsApp'a Phone Number ID, WABA ID, **kalıcı erişim belirteci** (System User, süresiz; `whatsapp_business_messaging` ve
`whatsapp_business_management`) ve **uygulama gizli anahtarı** (App Secret, webhook imzası) girer. Vetinity belirteçle numarayı Meta'dan
okur; numara verilen hesapta değilse bağlanmaz. Belirteç ve gizli anahtar Data Protection ile şifreli saklanır, hiçbir yanıtta dönmez,
denetimde maskelenir; panelde yalnız son dört karakter görünür. Yetki: e-belge bağlantısı gibi `Clinics.Read` / `Clinics.Update`.

### K2 — Belirteç alma yolu tek arayüz arkasında; Embedded Signup sonra

Bağlantı belirtecin nereden geldiğini (`ClinicOwnedToken` | `EmbeddedSignup`) tutar; belirteç ve webhook gizli anahtarı yalnız
`IWhatsAppCredentialSource` üzerinden okunur. Vetinity Tech Provider olunca ikinci kaynak eklenir (iş belirteci, webhook imzası Vetinity
uygulamasının anahtarı) ve panelde "WhatsApp'ı bağla" düğmesi açılır. Gönderim, şablon, sınama ve webhook kodu değişmez.

### K3 — WhatsApp'tan yalnız randevu ve aşı hatırlatması

Sistem kanalı `OwnerNotificationChannel.WhatsApp` yalnız `AppointmentReminder` ve `VaccinationReminder` için açık; kural tek yer
`OwnerNotificationChannelPolicy`. Giriş kodu, davet bağlantısı, ticari ileti (ADR-046), borç, kontrol ve "uzun süredir gelmedi" WhatsApp'tan
gitmez. Personelin `wa.me` bağlantısı aynen kalır.

### K4 — Şablon: asgari veri, utility

İki Vetinity şablonu, Türkçe, kategori Utility. Parametreler: hayvan adı, tarih (randevuda saatle), klinik adı, klinik telefonu. Teşhis, aşı
ya da ilaç adı, tutar ve tanıtım yazılmaz (Meta sağlık ve ilaç kısıtları; tanıtım şablonu marketing'e geçirir ve fiyatı 12 katına çıkarır).
Metin ve parametre sırası tek yerde (`WhatsAppTemplateCatalog`). Panel eksik şablonu Meta'ya onaya gönderebilir; klinik metni kopyalayıp
WhatsApp Manager'da elle de oluşturabilir. Şablon adları ve dil ayardan değiştirilebilir. Hasta sahibi yanıt yazarsa yanıt kliniğin Meta
hesabına düşer; şablon "değişiklik için bizi arayın" der ve kliniğin telefonunu verir (K8).

### K5 — Zaman ortak, kanal ayrı anahtar

Hatırlatma zamanı kiracının mevcut hatırlatma ayarıdır (randevudan N saat, aşıdan N gün önce; açık/kapalı da oradadır). Aday kuralı e-postayla
ortaktır (`ReminderCandidates`): hatırlatma istemeyen müşteri, vefat eden hayvan ve serbest bırakılmamış içe aktarma hariç. E-posta kanalı ve
WhatsApp gönderimi ayrı anahtarlardır; ikisi açıksa ikisi de gider, klinik yalnız WhatsApp isterse e-postayı kapatır. Gerekçe: Türkiye'de
WhatsApp'ın güncel şartlarını kabul etmemiş alıcıya ileti teslim edilmeyebiliyor; "teslim olmazsa e-posta" bekleme mantığı karmaşık ve gecikmeli.
E-postası olmayan müşteriye artık WhatsApp'tan hatırlatma gider.

### K6 — Gönderim güvenliği ve hata dili

Her hatırlatma için tek ileti kaydı (tekrar engeli, yeniden zamanlanan randevuya yeni ileti). Geçersiz numara atlanır ve nedeniyle görünür.
İstekten önce "gönderiliyor" kaydedilir; takılırsa yeniden gönderilmez (Cloud API'de tekrar anahtarı yok, çift ileti yerine kayıp tercih
edildi). Geçici hata ve hız sınırı beklemeyle en çok 5 kez denenir. Yetki kaybı bağlantıyı "yeniden bağlanmalı"ya, ödeme / hesap kilidi /
numara kaydı gibi hesap sorunları gönderimi durdurur. Meta'nın 24 saatlik farklı alıcı sınırı sunucuda sayılır; sınır dolunca ileti ertelenir.
Teslim durumları (gönderildi, teslim, okundu, başarısız) imzalı webhook ile gelir. Meta hata kodlarının Türkçe karşılığı tek yerde
(`WhatsAppErrorCatalog`); kullanıcının düzelteceği Meta reddi panelde nedeniyle görünür.

### K7 — Meta opt-in: kliniğin beyanı (ajan önerisi; **2026-12-01 Ek ile değişti**, müşteri başına izin)

Meta, kişinin işletmenin adıyla WhatsApp'tan ileti almayı onaylamış olmasını ister; onay kanalı serbesttir (yüz yüze, kâğıt, form). Gönderimi
açan yönetici şu beyanı onaylar: "Hasta sahiplerimizden, kliniğimizin adıyla WhatsApp'tan randevu ve aşı hatırlatması alma onayı alıyoruz.
Hatırlatma istemeyen müşterinin kartında 'Hatırlatma istemiyor' işaretlenir." Kim, ne zaman ve hangi metin sürümüyle onayladığı tutulur;
metin değişince yeniden istenir (ticari ileti kapısındaki İYS beyanı deseni, ADR-046). Müşteri kartında ayrı WhatsApp izni **yok**: mevcut
"Hatırlatma istemiyor" her kanalda geçerlidir. Gerekçe: mevcut müşterilerin tek tek işaretlenmesi pilotu durdurur; hatırlatma ticari ileti
değildir, İYS onayı gerekmez.

### K8 — Gelen iletiler işlenmez (**2026-12-01 Ek ile genişledi**: sayılır, "İPTAL" / "DUR" izni kapatır)

Panelde gelen kutusu yok (AK-7 v2'ye ertelenmişti). Webhook'tan gelen iletiler yazılmaz, yalnız webhook'un çalıştığı kaydedilir. Cloud API'ye
taşınan numara telefondaki WhatsApp uygulamasında kullanılamaz; kurulum rehberi hatırlatmalar için **ayrı numara** önerir. Coexistence
(uygulama ve API'nin aynı numarada birlikte çalışması) Embedded Signup ile gelir.

### K9 — Paket (2026-12-01 koordinatör kararıyla onaylandı)

Tüm paketlerde açık. Gerekçe: ileti ücretini klinik Meta'ya kendisi öder, Vetinity'ye maliyet yok; rakipler "her pakette" diyor. ADR-035'teki
INT-004 notu ("Profesyonel ve Kurumsal; sağlayıcı anlaşması gerekir") aracılı model içindi. Koordinatör farklı karar verirse paket kapısı
`PlanFeature` ile eklenir.

## Ek — 2026-12-01 koordinatör kararları

Koordinatör (kullanıcı adına) 2026-12-01'de K5 ve K9'u onayladı, K7 ve K8'i şöyle değiştirdi:

**E1 — Kanal (K5 onayı).** E-posta ve WhatsApp ayrı anahtar; ikisi açıksa ikisi gider; "teslim olmazsa öteki" mantığı yok.

**E2 — Müşteri başına WhatsApp izni (K7'nin yerine).** Kliniğin genel beyanı yeterli değildir. Her müşteride "WhatsApp'tan hatırlatma
izni" tutulur: açık/kapalı, son değişikliğin zamanı, değiştiren personel ve kaynağı (personel / toplu beyan / portal / yanıt). Gönderim
yalnız izinli müşteriye gider; "Hatırlatma istemiyor" her kanalda önce gelir. Bağlantıdaki klinik beyanı kaldırıldı.
- Yeni müşteri formunda ve hızlı kayıtta kutu; **mevcut müşteriler kapalı başlar**.
- Müşteri listesinde toplu işaretleme: klinik "Bu müşterilerden WhatsApp ile hatırlatma izni aldığımızı beyan ederiz." beyanını onaylar;
  kim, ne zaman ve kaç müşteri denetim kaydına yazılır. "Hatırlatma istemiyor" müşteri atlanır.
- Tercih ettiği kanal WhatsApp olan müşteri filtreyle ve sıralamayla önce gelir, ama **izni otomatik açılmaz**.
- Hasta sahibi portal tercihlerinden izni açıp kapatır (kaynak portal).
- Gerekçe: Meta opt-in kanıtı kişi başına daha savunulabilir; pilotu durduran "tek tek işaretleme" toplu beyanla çözülür.

**E3 — Gelen iletiler (K8'in genişlemesi).** Gelen kutusu yok; klinik telefonu şablonda kalır. Webhook'tan gelen iletiler saklanmaz,
yalnız **sayılır** (bağlantıda sayaç ve son zaman). İletinin **tamamı** "İPTAL" ya da "DUR" ise (büyük/küçük harf ve Türkçe İ/ı fark etmez,
noktalama ve emoji yok sayılır) o numarayla kayıtlı müşterilerin WhatsApp izni kapanır (kaynak "yanıt") ve denetime yazılır. Şablonlar
"Değişiklik için kliniği arayın: {telefon}" ve son satırda "Almak istemiyorsanız İPTAL yazın." taşır. Gelen ileti işleme bir arayüz
arkasındadır; gelen kutusu ya da ileti saklama gelecekte yeni bir adım olarak eklenir.
- Uygulama ayrıntısı (ajan): kararda "içerirse" deniyordu; uygulamada iletinin tamamı aranır. Gerekçe: "Randevuyu iptal edin" gibi bir
  randevu isteği izni kapatmamalı. Koordinatör "içerirse" isterse kural tek yerde (`WhatsAppStopWords`) değişir.

**E4 — Paket (K9 onayı).** Tüm paketlerde açık.

## Sonuçlar

- Klinik bir kez Meta kurulumu yapar (rehber panelde ve `operations/whatsapp-klinik-kurulumu.md`'de). Vetinity masraf yapmaz.
- Hasta sahibi iletiyi kliniğin numarasından, kliniğin görünen adıyla alır; teslim ve okunma panelde görünür.
- KVKK: Meta altyapısı yurt dışında (m.9). Aydınlatma metni ve alt işleyen listesine WhatsApp (Meta Platforms) eklenmeli; Meta'nın KVKK
  standart sözleşme durumu **araştırılmalı** (araştırma notu §5.1). Anonimleştirmede iletilerin numarası ve parametreleri silinir; tam veri
  kopyasına numarasız `whatsapp_iletileri.csv` girer.
- Gerçek Meta hesabıyla uçtan uca deneme yapılmadı; Meta test numarasıyla kullanıcı belirteci kendisi girince yapılacak.

## Açık

1. ~~K5, K7, K9 ajan önerisi~~ — 2026-12-01 Ek ile karara bağlandı. Şablon metni değişti; Meta'ya eski metinle gönderilmiş şablon
   varsa yeniden onaya gider (yayında klinik yok).
2. Aydınlatma metni, gizlilik politikası ve veri işleme sözleşmesine WhatsApp ve yurt dışı aktarım cümlesi (ayrı iş).
3. `feature/whatsapp-hatirlatma-listesi` (tek tık `wa.me` listesi) ile birleşince listede "otomatik gönderildi" durumu gösterilecek.
4. Graph API sürümü (`v23.0`) Meta kaldırdıkça yükseltilmeli.
5. Embedded Signup (K2) Vetinity'nin şirket kaydı ve Meta doğrulamasından sonra.
