# ADR-059 — Cihaz entegrasyonu: klinik köprüsü (Vetinity Köprü)

## Durum

**Kabul edildi (2026-12-04).** Kurucu kararı: pilot klinikteki üç cihaz (MNCHIP Pointcare biyokimya, Hasvet VH3 hemogram, Konica Minolta Regius Σ II CR okuyucu) kliniğe kurulan, bizim yazdığımız bir köprü programıyla Vetinity'ye bağlanır. Ücret kararı yok (K10). Ayrıntılar araştırma raporundan ve mevcut koddan türetildi. Uygulama: backend ve köprü `feature/cihaz-entegrasyonu` (backend deposu), panel `feature/cihaz-entegrasyonu` (panel deposu). Sözleşme backend `docs/DEVICE_INTEGRATION_API_CONTRACT.md`. İlgili: [ADR-007](ADR-007-imaging-module.md) (görüntüleme ve dosyalar), [ADR-035](ADR-035-paketler-ve-fiyat.md) (paketler), [ADR-040](ADR-040-kiraci-izolasyonu-global-filtre.md) (kiracı filtresi), ADR-056 (lab istemi). Backlog: [INT-001](../backlog/feature-backlog.md#int-001--laboratuvar-cihazı-entegrasyonu-araştırması), [INT-002](../backlog/feature-backlog.md#int-002--dijital-röntgen-entegrasyonu-araştırması), [IMG-006](../backlog/feature-backlog.md#img-006--dijital-röntgen-cihazı-entegrasyonu-araştırması), INT-009…INT-014.

## Bağlam

- Rakipler cihaz entegrasyonunu tanıtıyor; biri cihaz başına ek ücret alıyor. Yöntemlerini açıklamıyorlar.
- Bulut sunucu klinik ağındaki cihaza erişemez. Bağlantı ancak klinik içinden dışarı kurulabilir.
- Cihazlar (araştırma raporu, `cihaz-entegrasyonu-arastirma.md`; hiçbir mesaj örneği bulunamadı):
  - **Regius Σ II:** konsol (CS-7 ya da ImagePilot) DICOM Storage SCU olarak bir hedefe (AE Title, IP, port) gönderir. İş listesi (MWL) desteği sürüme bağlı, doğrulanmadı.
  - **Hasvet VH3:** HL7 (büyük olasılıkla v2.3.1, MLLP), ORU^R01 sonuç. Cihazın istemci mi sunucu mu olduğu bilinmiyor.
  - **MNCHIP Pointcare:** cihaz istemcidir; "TCP SOCKET" ya da "HTTP POST" ile hedef IP/porta gönderir. Mesaj biçimi bilinmiyor; belge firmadan istenecek.
- Mevcut kod: lab kaydı (`LabResult`; istem → sonuç, değer satırları, yorum bekleyen bayrağı), görüntüleme kaydı (`ImagingRecord`) ve dosya katmanı (`StoredFile`, yerel disk deposu, JPEG/PNG/WebP/PDF). Dış API'de kiracıya özel anahtar deseni (`ApiKey`, `vtk_` ön eki, yalnız SHA-256 özeti saklanır) var. Paket kapısı `PlanFeature` + `SubscriptionPlanCatalog`.

## Kararlar

### K1 — Mimari: klinikte bir Windows servisi, yalnız giden HTTPS

- **Vetinity Köprü**, klinikte cihazlarla aynı ağdaki bir Windows bilgisayarına kurulan .NET 10 Windows servisidir. Cihazları yerel ağda dinler (ya da cihaz sunucuysa ona bağlanır), aldığını yerel kuyruğa yazar ve Vetinity API'ye **giden HTTPS** ile yükler.
- Pilot klinikte köprü bilgisayarı 7/24 değil, yalnız klinik açıkken çalışır (2026-12-04).
  - Servis otomatik başlar; oturum açmak gerekmez.
  - Bilgisayar kapalıyken cihazın gönderdiği sonuç köprüye ulaşmaz. Regius görüntüyü sakladığı için sonradan yeniden gönderilir. Lab cihazlarında cihazın yeniden gönderme özelliği ya da elle giriş kullanılır.
  - Lab sonucunun tekrarı ham içeriğin özetiyle tanınır. Bu yüzden cihaz yeniden gönderirken mesajı değiştirirse sonuç iki kez görünebilir.
  - Panel köprüyü "Kapalı — son görülme" ile gösterir. Güç ve uyku önerileri kurulum notundadır.
- Klinik modeminde port açılmaz; bulut kliniğe bağlanmaz.
- Köprü cihaz başına şu dinleyicileri sunar (yapılandırma dosyasıyla açılır):
  - **DICOM C-STORE SCP** ve C-ECHO (Regius ve ileride başka CR/DR/US).
  - **HL7 v2 MLLP**: dinleyici (cihaz bağlanır) ve istemci (cihaz sunucuysa köprü bağlanır). Her mesaja ACK döner.
  - **Ham TCP soketi** ve **yerel HTTP POST alıcısı** (MNCHIP). Biçim bilinmediği için ham yakalanır, ayrıştırılmadan yüklenir.
- Köprü ilk sürümde tek yönlüdür: yalnız sonuç alır. Cihaza iş listesi gönderilmez (K12).

### K2 — Köprünün yeri: backend deposunda ayrı çözüm

- Köprü backend deposunda `bridge/` klasöründe, kendi çözüm dosyasıyla (`bridge/VetinityBridge.sln`) durur: servis, benzetici ve testler. Sunucu çözümüne (`Veteriner.sln`) girmez; sunucu derlemesi ve CI'si etkilenmez.
- Gerekçe: köprü ile sunucu aynı sözleşmeyi konuşur. Aynı depoda dururlarsa sözleşme değişikliği tek dalda, birlikte gözden geçirilir. Ayrı depo ilk sürümde gereksiz yük getirir.
- Köprü sunucu kodunu (Domain/Application) kullanmaz; yalnız sözleşmedeki JSON alanlarını bilir.

### K3 — Güvenlik: köprü başına döndürülebilir anahtar

- Köprü panelden (Ayarlar → Cihazlar ve köprü) bir **kliniğe** kaydedilir. Kayıtta bir kez **köprü anahtarı** gösterilir. Biçim dış API anahtarıyla aynıdır, ön eki farklıdır: `vtb_` + 8 karakter + `_` + 43 karakter. Sunucuda yalnız SHA-256 özeti ve ön ek saklanır.
- **Döndürme:** yeni anahtar üretilir, eskisi hemen geçersiz olur. Köprüye yeni anahtar girilene kadar köprü kuyrukta biriktirir, veri kaybolmaz.
- **İptal:** geri alınmaz; köprü kaydı silinmez, durumu "İptal edildi" olur. Yeni köprü için yeni kayıt açılır.
- Anahtar yalnız köprü uçlarında, `X-Bridge-Key` başlığıyla geçer. Panel oturumu (JWT) köprü uçlarında, köprü anahtarı panel uçlarında geçmez. Kiracı ve klinik yalnız anahtardan belirlenir.
- Köprü bilgisayarında anahtar Windows DPAPI (makine kapsamı) ile şifreli saklanır; yapılandırma dosyasına düz metin yazılmaz.
- Yalnız TLS 1.2+ HTTPS. Köprü sunucu sertifikasını normal Windows güven zinciriyle doğrular.
- Yerel dinleyiciler Windows güvenlik duvarında yalnız yerel alt ağa açılır (kurulum betiği).
- Boyut sınırları: laboratuvar mesajı (ham) 1 MB, DICOM dosyası 50 MB (sunucunun ve nginx'in mevcut dosya tavanı; CR görüntüsü tipik olarak 10–30 MB).
- Yetki (panel): `DeviceBridges.Manage` (köprü ekle, anahtar döndür, iptal; yönetici), `DeviceResults.Manage` (eşleşmeyen sonuçlar kutusu: görme, hastaya bağlama, yok sayma; yönetici ve hekim). Cihaz numarası almak lab kaydı oluşturma iznine (`LabResults.Create`) bağlıdır; sonuç okumak mevcut `LabResults.Read` / `Imaging.Read` izinleriyledir.

### K4 — Hasta eşleştirme: Vetinity'nin verdiği cihaz numarası

- Personel cihaza hasta/numune numarası olarak **Vetinity cihaz numarasını** yazar ya da okutur. Numara 6 hanelidir: 5 haneli sıra + Luhn denetim hanesi (ör. `100008`). Kiracıda benzersizdir. Yalnız rakam: her cihazın numara alanı rakam kabul eder.
- İki tür numara aynı sıradan verilir:
  - **Hasta numarası:** hastaya bir kez verilir, kalıcıdır. Hasta kartında görünür.
  - **İstem numarası:** sonuçsuz lab istemine (`LabResult`, durum İstendi) verilir. Sonuç bu istemi doldurur.
- Numara istenince verilir (hasta kartında "Cihaz numarası", lab isteminde "Cihaz numarası al"). Mevcut hastalara toplu numara verilmez.
- Köprü mesajdaki aday alanları gönderir; sunucu sırayla dener. Denetim hanesi tutmayan ya da kayıtlı olmayan değer atlanır. İlk eşleşen kazanır:
  - HL7: PID-3, PID-2, PID-4, OBR-3, OBR-2, SPM-2.
  - DICOM: AccessionNumber (0008,0050), PatientID (0010,0020), OtherPatientIDs (0010,1000).
- **Ad, doğum tarihi ya da sahip adıyla tahmini eşleştirme yapılmaz.** Gerekçe: yanlış hastaya sonuç yazmak, eşleşmeyen kutusuna düşmekten çok daha zararlıdır. Denetim hanesi, cihazın kendi verdiği sıra numarasının (1, 2, 3…) yanlışlıkla bir hastaya eşleşmesini de önler.
- Eşleşmeyen her sonuç **Eşleşmeyen sonuçlar** kutusuna düşer; panelden hastaya elle bağlanır ya da yok sayılır (K7).

### K5 — Lab sonucu

- Her cihaz mesajı (HL7'de her OBR grubu) bir lab kaydı olur.
  - İstem numarasıyla eşleştiyse ve istem hâlâ sonuçsuzsa o istem sonuçlanır (test adı istemdeki kalır).
  - Diğer durumlarda hastaya yeni, sonuçlanmış bir lab kaydı açılır. Test adı köprü yapılandırmasındaki cihaz test adıdır (ör. "Hemogram"); yoksa mesajdaki ad.
- Sayısal OBX değerleri değer satırı olur: parametre, değer, birim, referans aralığı (mevcut değer satırı kuralları, en çok 60 satır). Sayısal olmayan değerler sonuç metnine yazılır. Histogram görüntüleri ilk sürümde alınmaz.
- Hekim yorumu boş gelir; kayıt "yorum bekleyen" listesine düşer (mevcut kural).
- **Ham mesaj her zaman saklanır** (dosya deposu). Ayrıştırıcı sonradan düzeltilirse ham veriden yeniden işlenebilir.
- Köprü ham mesajı ve ayrıştırılmış sonucu birlikte gönderir. MNCHIP için ayrıştırıcı yoktur: yalnız ham veri gider, kayıt kutuda "Biçim çözülemedi" olarak durur ve hastaya bağlanamaz. Belge gelince ayrıştırıcı yazılır, bekleyen kayıtlar yeniden işlenir.
- Kayıtları oluşturan kullanıcı: elle bağlamada bağlayan kişi; otomatik eşleşmede köprüyü kaydeden kullanıcı. Kaynak cihaz ve köprü cihaz sonucu kaydında ayrıca tutulur, panelde "Cihazdan" olarak görünür.

### K6 — Görüntü: orijinal DICOM saklanır, panelde önizleme

- Sunucu DICOM dosyasını kendisi okur (SOP Instance UID, Study UID, tarih, tür, aday numaralar). Orijinal dosya dosya deposunda saklanır ve kayıttan indirilebilir.
- Sunucu sıkıştırılmamış pikselden **önizleme PNG'si** üretir: en uzun kenar 1600 px, 8 bit gri, pencere/seviye dosyadaki değerden (yoksa en küçük/en büyük değer). Önizleme mevcut görüntüleme kaydına dosya olarak eklenir; mevcut "Sahibiyle paylaş" akışı aynen çalışır.
- Köprünün DICOM alıcısı yalnız sıkıştırılmamış aktarım sözdizimlerini kabul eder (Implicit/Explicit VR Little Endian). Her DICOM göndericisi bunları desteklemek zorundadır. Böylece sunucuda yerel kod çözücü gerekmez. Sıkıştırılmış dosya yine de gelirse orijinal saklanır, önizleme "üretilemedi" olarak işaretlenir.
- Tür eşlemesi: CR, DX, DR, RF → Röntgen; US → Ultrason; CT → BT; MR → MR; diğerleri → Diğer.
- Aynı çalışmanın (Study Instance UID) görüntüleri tek görüntüleme kaydında toplanır. Kayıt başına dosya sınırı (20) dolarsa aynı çalışma için yeni kayıt açılır.

### K7 — Eşleşmeyen sonuçlar kutusu

- Panelde kliniğin eşleşmeyen sonuçları listelenir: cihaz, geliş zamanı, cihazdaki numara ve ad, özet (değer satırları ya da önizleme).
- **Hastaya bağla:** hasta seçilir; lab sonucu yeni kayıt olur, görüntü yeni (ya da aynı çalışmaya ait mevcut) görüntüleme kaydına eklenir.
- **Yok say:** isteğe bağlı notla kutudan kalkar; "Yok sayılanlar" filtresinde görünür. Kayıt silinmez.
- Bağlanmış sonuç başka hastaya taşınmaz. Yanlış bağlamada oluşan lab/görüntüleme kaydı mevcut gerekçeli iptal akışıyla iptal edilir.

### K8 — Köprü durumu

- Köprü dakikada bir durum bildirir: sürüm, bilgisayar adı, kuyruktaki öğe sayısı, son hata, dinleyiciler (cihaz adı, protokol, port, son alınan zaman, son hata).
- Panelde köprü "Çevrimiçi" (son görülme 3 dakikadan yeni) ya da "Bağlantı yok" görünür; kuyruk ve son hata gösterilir.
- Bildirim (e-posta/uyarı) ilk sürümde yok.

### K9 — Çevrimdışı kuyruk ve tekrar gönderim

- Köprü aldığı her öğeyi önce yerel diske yazar (`%ProgramData%\Vetinity\Kopru\kuyruk`), sonra cihaza onay (ACK) verir. İnternet yoksa öğeler birikir, artan aralıklarla (en çok 15 dakika) tekrar denenir.
- Yükleme idempotenttir: laboratuvar mesajında ham içeriğin SHA-256 özeti, DICOM'da SOP Instance UID. Aynı öğe ikinci kez gelirse sunucu ilk kaydı döner, yeni kayıt açmaz.
- Gönderilen öğeler 7 gün yerelde tutulur (yerel yedek), sonra silinir. Gönderilemeyen öğe kendiliğinden silinmez.
- Kalıcı hata (400, ör. dosya bozuk) alan öğe "hatalı" klasörüne taşınır ve durum bildiriminde görünür; kuyruğu tıkamaz.

### K10 — Paket ve ücret

- Yeni paket özelliği `DeviceIntegration`. Pilot boyunca **tüm paketlerde açık**. Ücret kararı verilmedi; ileride yalnız `SubscriptionPlanCatalog` satırı değişir. (ADR-035'teki "cihaz entegrasyonu Kurumsal" notu bu karara kadar askıdadır.)
- Pakette yoksa: yeni köprü kaydı ve köprü yüklemeleri 403 döner, köprü kuyrukta biriktirir. Mevcut sonuçlar okunur, köprü listesi ve iptal açık kalır.

### K11 — Kurulum ve dağıtım

- Kurulum paketi **imzasız** zip: tek dosyalık servis programı, kurulum ve kaldırma betikleri (PowerShell), örnek yapılandırma. Kod imzalama sertifikası masrafı ertelendi; Windows SmartScreen uyarısı beklenir.
- Kurulum betiği servisi kurar (otomatik başlar, hata olursa yeniden başlar), anahtarı DPAPI ile saklar, güvenlik duvarı kurallarını yerel alt ağa açar.
- Otomatik güncelleme yok; yeni sürüm aynı betikle kurulur.

### K12 — Kütüphaneler

- **fo-dicom** (MS-PL): köprüde C-STORE SCP, sunucuda DICOM okuma. Yalnız çekirdek paket; yerel kod çözücü paketi kullanılmaz (K6).
- **HL7:** yalın MLLP çerçevesi ve küçük bir HL7 v2 ayrıştırıcı bizim kodumuz. nHapi (MPL-2.0) kullanılmaz: tek mesaj türü (ORU^R01) için ağır, cihazların HL7 uyumu zaten gevşek.
- **Microsoft.Extensions.Hosting.WindowsServices** (MIT): Windows servisi.
- Önizleme PNG'si kendi kodumuzla (System.IO.Compression) yazılır; görüntü kütüphanesi eklenmez.
- Yerel kuyruk dosya tabanlıdır; SQLite gibi yerel bağımlılık yok.

### K13 — Sonraya kalanlar

- **MWL (iş listesi):** Vetinity istemlerini röntgen konsoluna iş listesi olarak sunmak. Konsolun MWL desteği doğrulanınca.
- **Görüntü depolama kotası:** DICOM orijinalleri büyük. Kota ve ücret ayrı karar.
- **Tam DICOM görüntüleyici** (ölçüm, pencere ayarı, çoklu kare).
- **MNCHIP ayrıştırıcı:** firma belgesi gelince. Bekleyen ham kayıtlar yeniden işlenir.
- **Çift yönlü lab:** cihaza iş listesi/hasta bilgisi gönderme (VH3 "bi-directional LIS" doğrulanınca).
- ASTM E1381/E1394 ve seri port, histogram görüntüleri, köprü otomatik güncelleme, kod imzalama, köprü bağlantısı kopunca bildirim.

## Sonuçlar

- Klinik, cihaza Vetinity numarasını girdiği sürece sonuçlar elle yazılmadan hasta kartına düşer. Numara girilmezse sonuç kaybolmaz, kutuya düşer.
- Kliniğe bir Windows servisi kurmak ve cihazların LIS/DICOM hedef ayarını yapmak gerekir. Bu ayar çoğu cihazda servis (firma) erişimi ister.
- Gerçek mesaj biçimleri klinikte ve firmalardan doğrulanana kadar köprü benzeticiyle test edilir. Hasvet ayrıştırıcısı varsayılan HL7 v2.3.1 ORU^R01 içindir; gerçek mesajla ayar gerekebilir.
- Yeni tablolar: `DeviceBridges`, `DeviceResults`, `DeviceMatchCodes` (migration `AddDeviceIntegration`).

## Açık sorular (kurucu, klinikte)

Araştırma raporu bölüm 6'daki kontroller. Özellikle: VH3'ün istemci/sunucu rolü ve HL7 sürümü; MNCHIP mesaj belgesi; Regius konsolunun türü (CS-7/ImagePilot) ve DICOM hedef ayarına kimin erişebildiği; VH3 ve MNCHIP'in kayıtlı sonuçları sonradan yeniden gönderip gönderemediği (köprü bilgisayarı kapalıyken gelenler için).

Pilot klinikteki cihaz fotoğraflarından öğrenilenler (2026-12-04):

**MNCHIP Pointcare V3** (Tianjin MNCHIP):
- Arkada RJ45 ağ girişi var.
- LIS ekranında "TCP SOCKET / HTTP POST" seçimi, Target IP ve Target Port alanları ile bir "Bağlan" düğmesi var. Yani **cihaz istemcidir**: köprünün ham TCP dinleyicisine (5100) bağlanır ve bağlantıyı açık tutar. Köprü bu kullanımı destekliyor ve test ediyor.
- Mesaj biçimi hâlâ bilinmiyor. İlk gerçek sonuç köprüde ham saklanacak; ayrıştırıcı ona göre yazılacak (INT-012).

**Hasvet VH3** (üretici URIT Medical; yazılım V8.68.220520, kitaplık Vet V8.50):
- Arkada RJ45, iki seri port (DB9) ve USB var.
- LIS/iletişim ekranı henüz görülmedi; istemci/sunucu rolü ve HL7 sürümü hâlâ açık.
- Numune kimliği 8 haneli ve kendiliğinden artıyor ("Sonraki Kimlik: 00000223"). Bu yüzden:
  - Eşleştirme baştaki sıfırları atar.
  - Girilen numaranın bir fazlası hiçbir zaman geçerli numara sayılmaz; tüm aralık test edildi.

**Ağ:** cihazlar 192.168.1.x ağında. Köprü bilgisayarına sabit IP verilmesi kurulum notuna eklendi, çünkü bilgisayar her gün kapanıp açılıyor.
