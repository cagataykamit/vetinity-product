# Bakanlık başvurusu: ATS ve e-Reçete işlem prosedürü ve iş planı (2026-11-28)

**İç not (gönderilecek metne girmez).** Bakanlığın 27.11.2026 tarihli, E-48207892-622.01-27925850 sayılı CİMER yanıtına cevap olarak hazırlandı. Veteriner Sağlık Ürünleri Daire Başkanlığı iki başvuruya ([HBS ve e-belge görüşme paketi](hbs-e-belge-gorusme-paketi.md) bölüm 4 konusu, 16.11.2026; [ruhsatlı ürün listesi izin talebi](bakanlik-ilac-listesi-izin-talebi.md), 17.11.2026) tek ortak yanıt verdi ve "işlem prosedürü ve iş planı" istedi. Dayanak kararlar: [ADR-036](../decisions/ADR-036-hbs-ve-e-belge-entegrasyonu.md), [ADR-049](../decisions/ADR-049-ilac-rehberi-ve-klinik-basvuru.md). Gönderimden önce `[...]` ile işaretli alanlar doldurulur; bu iç not ve en alttaki "Gönderim notları" bölümü gönderilen metinden çıkarılır. Word sürümü aynı içerikten üretilir.

---

**T.C. TARIM VE ORMAN BAKANLIĞINA**
**(Veteriner Sağlık Ürünleri Daire Başkanlığı)**
**ANKARA**

**Konu:** Hayvan Bilgi Sistemi (ATS ve e-Reçete) ile veteriner klinik yazılımı arasında veri alışverişi için işlem prosedürü ve iş planı

**İlgi:** Bakanlığınızın 27.11.2026 tarihli ve E-48207892-622.01-27925850 sayılı yazısı (16.11.2026 tarihli ve [CİMER no 1] sayılı ile 17.11.2026 tarihli ve [CİMER no 2] sayılı CİMER başvurularımıza cevap).

İlgi yazınızda, veteriner hekimlerin aşılama ve tedavi kayıtlarını Aşı Takip Sistemi (ATS) ve E-Reçete sistemlerine yazılımımız üzerinden kaydetmesi ile ruhsatlı veteriner tıbbi ürün listelerine ve ürün özellikleri özetlerine yazılımdan erişilmesi taleplerimizin, işlem prosedürü ve iş planının belirlenerek Bakanlığınıza sunulması sonrasında değerlendirilebileceği bildirilmiştir.

Bu doğrultuda hazırladığımız işlem prosedürü ve iş planı ekte sunulmuştur. Prosedür, Bakanlığınızın belirleyeceği teknik yöntem ve güvenlik koşullarına uyarlanmaya açıktır. Uygun görülmesi halinde, teknik dokümanın ve test ortamı erişiminin tarafımıza sağlanması ile ilgili birimlerinizle bir teknik görüşme yapılması hususunda gereğini bilgilerinize arz ederim.

[Tarih]

[Ad Soyad]

**Ek:** İşlem Prosedürü ve İş Planı

---

# EK: İŞLEM PROSEDÜRÜ VE İŞ PLANI

## 1. Başvuru sahibi ve ürün

### 1.1 Başvuru sahibi

| Bilgi | Değer |
|---|---|
| Başvuru sahibi | [Ad Soyad], Vetinity yazılımının geliştiricisi (gerçek kişi) |
| Web | www.vetinity.com |
| İletişim | [Telefon], [E-posta] |

Vetinity için şahıs işletmesi kaydı yapılacaktır. Bakanlığınızca protokol, taahhütname ya da yazılım yetkilendirmesi öngörülmesi halinde, bu işlemler işletme kaydı tamamlandıktan sonra işletme adına yürütülecektir.

### 1.2 Ürün

Vetinity, veteriner klinikleri için geliştirilmiş, bulut tabanlı bir klinik yönetim yazılımıdır. Klinik paneli internet tarayıcısından kullanılır; hasta sahipleri için ayrı bir portal bulunur. Başlıca bölümleri:

- hasta ve hasta sahibi kaydı (tür, ırk, mikroçip numarası, sahip kimlik bilgisi),
- muayene, tanı ve tedavi kaydı,
- aşı kaydı ve aşı takvimi,
- reçete kaydı (ilaç, miktar, doz, birim, kullanım talimatı, parti/seri no),
- stok ve parti takibi (son kullanma tarihi dahil),
- kayıt defterleri ve raporlar,
- e-belge (e-Serbest Meslek Makbuzu, e-Arşiv, e-Fatura) entegratör üzerinden.

Yazılım yayındadır; klinik kurulumları sürmektedir. Kullanıcılar veteriner hekimler ve klinik personelidir. Her klinik verisi ayrı tutulur. Veri sorumlusu kliniktir; Vetinity, 6698 sayılı Kanun kapsamında veri işleyen sıfatıyla ve klinikle yaptığı veri işleme sözleşmesine göre çalışır.

### 1.3 Bugünkü durum ve ihtiyaç

Veteriner hekim aşı ve reçete kaydını önce klinik yazılımına, sonra Hayvan Bilgi Sistemi'ne (HBS) ayrıca girmektedir. Aynı bilginin iki kez yazılması zaman kaybına, yazım hatasına ve HBS kaydının gecikmesine yol açmaktadır.

Bakanlığınızın 2021–2025 Hayvan Sağlığı Sektör Politika Belgesi de firmaların kendi sistemlerinden İlaç Takip Sistemi ve Aşı Takip Sistemi'ne doğrudan veri aktarımını sağlayacak bir arayüz oluşturulmasını önermektedir. Başvurumuz bu öneriyle aynı yöndedir; önerilen prosedür, klinik yazılımları için de uygulanabilecek bir yöntemin ilk örneği olarak değerlendirilebilir.

Vetinity'de bugün şu hazırlık mevcuttur:

- Aşı ve reçete kaydı kapandığında, HBS'e girilecek bilgiler tek ekranda alan alan hazırlanır. Hekim HBS'e e-Devlet ile kendisi girer ve bilgileri oradan aktarır.
- HBS'ten dönen numaralar (e-Reçete numarası, aşı uygulama belgesi seri numarası, HBS hayvan kimlik numarası) yazılıma geri kaydedilir.
- HBS'e girilmemiş aşı ve reçeteler hekime iş listesi olarak gösterilir.
- Bu bilgilere her erişim denetim kaydına yazılır.

Vetinity bugün HBS ekranlarını tarayıcı eklentisi ya da benzeri bir yolla otomatik doldurmaz ve hekimin HBS kullanıcı bilgilerini saklamaz. Talebimiz, bu işin Bakanlığınızın yetkilendireceği resmî bir yöntemle yapılmasıdır.

## 2. Talep kapsamı

| # | İşlem | Yön | Açıklama |
|---|---|---|---|
| T1 | Aşı uygulama kaydı (ATS) | Vetinity → HBS | Hekimin uyguladığı aşının ATS'e ya da Bakanlığın bu kayıtlar için belirleyeceği sisteme (ör. VETBİS) kaydı; dönen kayıt/belge numarasının alınması |
| T2 | Aşı kaydı iptali ve düzeltmesi | Vetinity → HBS | Hatalı kaydın Bakanlığın belirlediği yöntemle iptali ya da düzeltilmesi |
| T3 | e-Reçete kaydı (tedavi) | Vetinity → HBS | Hekimin yazdığı reçetenin e-Reçete sistemine kaydı; e-Reçete numarasının alınması |
| T4 | e-Reçete iptali | Vetinity → HBS | Bakanlığın izin verdiği durumlarda reçete iptali |
| T5 | Hayvan ve sahip sorgusu | HBS → Vetinity | Kayıt öncesi, mikroçip numarası ya da sahip kimlik numarasıyla hayvanın HBS kaydının ve HBS hayvan kimlik numarasının sorgulanması; kaydı olmayan hayvan için Bakanlığın öngördüğü kayıt adımı |
| T6 | Kayıt durumu sorgusu | HBS → Vetinity | Gönderilen kaydın durumunun ve numarasının sorgulanması (mutabakat için) |
| T7 | Ruhsatlı veteriner tıbbi ürün listesi | HBS → Vetinity | Ruhsatlı veteriner ilaçları ve biyolojik ürünler listesindeki olgu alanlarının periyodik alınması (ürün adı, etkin maddeler, farmasötik şekil, uygulama şekli, hedef türler, ATCvet kodu, terapötik grup, ruhsat sahibi; varsa ürün kimliği ve ruhsat numarası) |
| T8 | Ürün özellikleri özeti (KÜB) | HBS → Vetinity | Ürün sayfasında KÜB belgesine Bakanlık adresinden erişim; belge metni yazılımda saklanmaz |

Kapsam dışı: hayvan kimliklendirme (mikroçip ve pasaport) kaydı, sahip değişikliği, ölüm ve kayıp bildirimi, hasta sahibine ait işlemler, Veteriner İlaç Takip Sistemi'ndeki satış ve stok bildirimleri. Bakanlığınız bunlardan biri için de yöntem öngörürse aynı prosedüre eklenebilir.

İlke olarak her kayıt, onu yapan veteriner hekimin adına ve onun açık onayıyla gönderilir. Vetinity hekim adına kendiliğinden kayıt oluşturmaz; aynı kaydı iki kez göndermez; HBS'ten alınan bilgiyi değiştirmez.

## 3. Taraflar ve sorumluluklar

| Taraf | Sorumluluk |
|---|---|
| Veteriner hekim | Kaydın klinik doğruluğu; gönderimi onaylamak; HBS kullanıcısı olarak Vetinity'ye yetki vermek ve gerektiğinde geri almak |
| Klinik (veri sorumlusu) | Hekim ve personel hesaplarını yönetmek; hasta sahibine aydınlatma yapmak; kendi kayıtlarının saklanması |
| Vetinity (veri işleyen) | Kaydı Bakanlığın istediği biçimde hazırlamak, doğrulamak, güvenli iletmek; sonucu kayda bağlamak; hata ve tekrarı yönetmek; erişim kaydı tutmak; güvenlik önlemlerini uygulamak |
| Bakanlık | Kimlik doğrulama ve yetkilendirme yöntemini, veri alanlarını ve iş kurallarını belirlemek; kaydı doğrulamak ve numaralandırmak; test ortamı ve teknik doküman sağlamak |

## 4. Kimlik doğrulama ve yetkilendirme

Her işlem iki katmanda doğrulanır: **yazılım** (Vetinity) ve **hekim**.

### 4.1 Yazılım düzeyi

- Bakanlığın Vetinity'ye vereceği istemci kimliği ve gizli anahtar ya da istemci sertifikası (karşılıklı TLS) ile bağlantı.
- Bakanlığın istemesi halinde bağlantılar yalnız Vetinity'nin bildireceği sabit sunucu IP adresinden yapılır.
- İstemci bilgileri yalnız sunucuda, şifreli olarak saklanır; günlük kayıtlarına ve yanıtlara yazılmaz.
- Test ortamı ve canlı ortam için ayrı kimlik bilgisi kullanılır.

### 4.2 Hekim düzeyi

Kayıt, oturum açan Vetinity kullanıcısıyla değil, HBS'te yetkili veteriner hekimin kimliğiyle ilişkilendirilir. Hekimin e-Devlet şifresi Vetinity'ye girilmez ve saklanmaz. Bakanlığınızın tercihine göre aşağıdaki yöntemlerden biri ya da birlikte kullanılabilir:

| Yöntem | Nasıl çalışır | Değerlendirmemiz |
|---|---|---|
| **A. HBS üzerinden yazılım yetkilendirmesi** (önerimiz) | Hekim HBS'e e-Devlet ile girer, "Vetinity'ye yetki ver" adımıyla süreli ve geri alınabilir bir yetki verir. Vetinity bu yetkiye bağlı bir belirteçle yalnız o hekim adına, yalnız izin verilen işlemleri yapar. Hekim yetkiyi HBS'ten istediği an geri alır. | Hekim için tek seferlik adım; yetkiyi Bakanlık verir ve izler; Vetinity hekim şifresi görmez |
| **B. e-Devlet Kapısı kimlik doğrulaması** | Hekim yetkilendirme sırasında e-Devlet Kapısı'na yönlendirilir; kimliği orada doğrulanır, Vetinity'ye yalnız doğrulama sonucu döner. | Bakanlığın ve e-Devlet Kapısı'nın bu kullanıma izin vermesine bağlıdır |
| **C. Elektronik imza / mobil imza** | Her e-Reçete (ve istenirse her aşı kaydı) hekimin nitelikli elektronik sertifikası ya da mobil imzasıyla, hekimin kendi cihazında imzalanır; Vetinity imzalı kaydı iletir. | En güçlü kanıt; hekimin e-imza ya da mobil imza sahibi olmasını gerektirir |

Hangi yöntem seçilirse seçilsin:

- Gönderim yalnız **veteriner hekim** rolündeki kullanıcıya açıktır. Klinik personeli kaydı hazırlayabilir, gönderemez.
- Hekim, gönderimden önce gönderilecek alanların özetini görür ve onaylar.
- Hekimin Vetinity hesabı, İl Müdürlüğü kaydıyla HBS kullanıcısı olan hekim kimliğiyle (T.C. kimlik numarası, oda kayıt numarası) bir kez eşleştirilir; başka bir hekimin adına gönderim yapılamaz.
- Hekimin klinikle ilişkisi sona erdiğinde ya da hesabı kapatıldığında yetki belirteci Vetinity'de hemen silinir.
- Vetinity hekim hesaplarında iki adımlı doğrulamayı (parola ve tek kullanımlık kod) entegrasyon canlıya alınmadan zorunlu kılar.

## 5. Veri akışı ve işlem prosedürü

### 5.1 Genel akış

| Adım | İşlem | Sonuç |
|---|---|---|
| 1 | Hekim aşı ya da reçete kaydını Vetinity'de oluşturur | Kayıt "Hazır değil" ya da "Gönderime hazır" olur |
| 2 | Vetinity ön doğrulama yapar: zorunlu alanlar, biçim, ruhsatlı ürün, tarihler | Eksik varsa hekime gösterilir, gönderim yapılmaz |
| 3 | Hekim gönderilecek alanların özetini görür ve "HBS'e gönder" onayını verir | Kayıt gönderim kuyruğuna girer |
| 4 | Vetinity kaydı benzersiz işlem numarasıyla Bakanlık servisine iletir | Bakanlık yanıtı beklenir |
| 5a | Bakanlık kaydı kabul eder | HBS numarası kayda yazılır, hekime gösterilir |
| 5b | Geçici hata (bağlantı, zaman aşımı, bakım) | Sınırlı sayıda, artan aralıkla yeniden denenir |
| 5c | Bakanlık kaydı reddeder | Gerekçe hekime anlaşılır biçimde gösterilir, kayıt iş listesine düşer |

### 5.2 Aşı kaydı (ATS) adım adım

1. Hekim hastanın aşısını Vetinity'de "uygulandı" olarak kaydeder. Kayıtta bulunan bilgiler: aşı (ürün ve hastalık), parti/seri numarası, son kullanma tarihi, doz, uygulama tarihi, uygulayan hekim; hayvanın türü, ırkı, cinsiyeti, doğum tarihi, mikroçip numarası, varsa HBS hayvan kimlik numarası; sahibin adı soyadı, T.C. kimlik numarası (kurumsal sahipte vergi numarası) ve telefonu.
2. Vetinity, HBS'te hayvanın kaydını mikroçip numarası ya da sahip kimliğiyle sorgular (T5). Kaydı yoksa Bakanlığın öngördüğü kayıt adımı hekime gösterilir.
3. Vetinity ön doğrulama yapar: zorunlu alanlar dolu mu; mikroçip numarası 15 hane mi; T.C. kimlik numarası geçerli mi; aşı ürünü ruhsatlı biyolojik ürün listesinde mi; son kullanma tarihi uygulama tarihinden sonra mı; uygulama tarihi gelecekte mi. Hata varsa gönderim yapılmaz, eksik alan hekime gösterilir.
4. Hekim gönderilecek alanların özetini görür ve onaylar.
5. Vetinity kaydı benzersiz işlem numarasıyla (kendi kayıt kimliği) Bakanlık servisine iletir.
6. Bakanlık kaydı doğrular, ATS kayıt ya da belge numarasını döner. Vetinity numarayı aşı kaydına, gönderen hekimi ve zamanı denetim kaydına yazar.
7. Kayıt "HBS'e kaydedildi" olarak işaretlenir ve iş listesinden düşer.

### 5.3 e-Reçete kaydı adım adım

1. Hekim muayene ya da tedavi kaydında reçeteyi yazar. Her kalem ruhsatlı ürün listesindeki bir ürüne bağlanır (T7); kalemde miktar, birim, doz, kullanım talimatı ve süresi, varsa parti/seri numarası bulunur. Reçete tanı ya da muayene kaydına bağlıdır.
2. Hayvan ve sahip için 5.2'nin 2. adımı uygulanır.
3. Vetinity ön doğrulama yapar: her kalem ruhsatlı bir ürüne bağlı mı; ürün listeden çıkmış mı; miktar ve birim dolu mu; hayvanın türü ürünün ruhsatlı hedef türleri arasında değilse hekime bilgi notu gösterilir (engellemez, karar hekime aittir).
4. Hekim reçete özetini görür ve onaylar. Bakanlık elektronik imza isterse imza bu adımda hekimin cihazında atılır (4.2, yöntem C).
5. Vetinity reçeteyi benzersiz işlem numarasıyla iletir.
6. Bakanlık reçeteyi doğrular, e-Reçete numarasını ve hayvan sahibinin ilacı almak için kullanacağı reçete şifresini döner. Numara ve şifre reçeteye yazılır, reçete çıktısında hayvan sahibine verilir.
7. Kayıt "HBS'e kaydedildi" olarak işaretlenir.

### 5.4 Ruhsatlı ürün listesi ve ürün özellikleri özeti

1. Vetinity listeyi Bakanlığın belirleyeceği sıklıkta (önerimiz: günde bir kez, gece saatlerinde) servis ya da toplu dosya ile alır.
2. Yalnız olgu alanları alınır; bilgiler değiştirilmeden, kaynağı ("T.C. Tarım ve Orman Bakanlığı, HBS") ve son güncelleme tarihiyle gösterilir.
3. Listeden çıkan ürün silinmez, "ruhsat listesinde artık yok" diye işaretlenir; böylece geçmiş reçeteler bozulmaz, yeni reçetede bu ürün seçilirken uyarı çıkar.
4. Ürün özellikleri özeti belgesinin metni kopyalanmaz ve saklanmaz; hekim belgeyi Bakanlığın adresinden açar.
5. Liste yalnız Vetinity kullanan klinikler için gösterilir; ayrıca satılmaz, üçüncü kişilere veri olarak verilmez.
6. Yazılım tanı, doz ya da tedavi önermez; klinik karar hekime aittir.

### 5.5 Veri alanları eşleşmesi (özet)

Aşağıdaki alanlar Vetinity'de bugün yapılandırılmış olarak tutulmaktadır. Bakanlığın teknik dokümanındaki alan adları ve kod listeleriyle (tür, ırk, cinsiyet, birim, uygulama yolu) eşleme test ortamında yapılır.

| Bilgi | Vetinity'de | Not |
|---|---|---|
| Hayvan: tür, ırk, cinsiyet, doğum tarihi, renk | Var | Bakanlık kod listesine eşlenecek |
| Mikroçip numarası | Var | 15 hane biçim denetimi |
| HBS hayvan kimlik numarası | Var | HBS'ten alınır, kayda yazılır |
| Sahip: ad soyad, T.C. kimlik no / vergi no, telefon, adres | Var | Kimlik numarası ekranda maskeli gösterilir; tam değeri yalnız yetkili kullanıcı görür |
| Aşı: ürün, hastalık, parti/seri no, son kullanma tarihi, doz, tarih | Var | Ürün, ruhsatlı biyolojik ürün listesine bağlanacak |
| Reçete kalemi: ürün, miktar, birim, doz, talimat, parti/seri no | Var | Ürün, ruhsatlı ilaç listesine bağlanacak |
| Hekim: ad soyad, T.C. kimlik no, diploma / oda sicil no | Kısmen | Hekim kimliği yetkilendirme adımında eşleştirilecek |
| HBS numaraları (e-Reçete no ve şifresi, ATS belge no) | Var | Bugün elle giriliyor; entegrasyonda servisten gelecek |

## 6. Hata, tekrar ve tutarlılık yönetimi

### 6.1 Kayıt durumları

Her aşı ve reçete kaydının HBS durumu tek bir durum makinesiyle izlenir:

| Durum | Anlamı | Sonraki adım |
|---|---|---|
| Hazır değil | Zorunlu alan eksik | Hekim tamamlar |
| Gönderime hazır | Doğrulamadan geçti, hekim onayı bekliyor | Hekim onaylar |
| Gönderiliyor | Kuyrukta ya da Bakanlık yanıtı bekleniyor | Otomatik |
| Kaydedildi | Bakanlık numarası alındı | — |
| Hata (geçici) | Bağlantı, zaman aşımı, servis bakımı | Otomatik yeniden deneme |
| Reddedildi | Bakanlık doğrulaması geçmedi | Hekime gerekçe gösterilir; düzeltilip yeniden gönderilir |
| İptal istendi / İptal edildi | Hatalı kayıt Bakanlıkta iptal edildi | Gerekirse doğru kayıt yeniden gönderilir |
| Gerekmiyor | Hekim bu kaydın HBS'e girilmesinin gerekmediğini gerekçesiyle işaretledi | — |

### 6.2 Tekrar gönderimin önlenmesi

- Her kayıt Vetinity'deki değişmeyen kayıt kimliğiyle (UUID) gönderilir. Bakanlık servisi bu kimliği işlem anahtarı olarak kabul ederse aynı kimlikle gelen ikinci istek yeni kayıt açmaz, ilk kaydın numarasını döner.
- Servis bu özelliği sunmuyorsa Vetinity yeniden denemeden önce kayıt durumu sorgusunu (T6) yapar; kayıt Bakanlıkta oluşmuşsa yeniden göndermez, numarayı alır.
- Bir aşı ya da reçete için aynı anda yalnız bir gönderim yürür (veritabanı kısıtı).
- Geçici hatada yeniden deneme sınırlı sayıda ve artan aralıklarla yapılır (önerimiz: 1, 5, 15, 60 dakika, ardından 6 saatte bir, en çok 24 saat). Süre dolarsa kayıt hekimin iş listesine düşer.
- Bakanlık servis bakımı ya da hız sınırı bildirirse gönderimler bekletilir; Bakanlığın belirleyeceği istek sınırının altında kalınır.

### 6.3 İptal ve düzeltme

- Bakanlıkta kaydedilmiş bir kayıt Vetinity'de sessizce değiştirilmez. Klinik içerik değişirse (ör. yanlış parti numarası) hekim düzeltmeyi açıkça başlatır.
- Düzeltme Bakanlığın öngördüğü yöntemle yapılır: düzeltme servisi varsa düzeltme kaydı; yoksa gerekçeli iptal ve doğru kaydın yeniden gönderimi. İptal gerekçesi zorunludur.
- Vetinity'de iptal edilen aşı ya da reçete silinmez; iptal eden, zaman ve gerekçe saklanır. Bakanlıkta kaydı olan bir kaydın Vetinity'de iptali, Bakanlık iptali yapılmadan tamamlanmaz.
- Kesinleşmiş muayeneye bağlı kayıtların klinik içeriği kilitlidir; düzeltme ayrı, izlenebilir bir işlemle yapılır.

### 6.4 Mutabakat

- Vetinity her gün "Gönderiliyor" ya da "Hata" durumunda kalan kayıtları durum sorgusuyla (T6) Bakanlık kaydıyla karşılaştırır.
- Bakanlık hekim bazında dönemsel kayıt listesi sunarsa, Vetinity aylık olarak kendi kayıtlarıyla karşılaştırır; farklar hekime ve gerekirse Bakanlığa bildirilir.
- Hekimin aynı aşıyı ya da reçeteyi HBS'e doğrudan da girmesi durumunda (ör. kesinti sırasında) hekim HBS numarasını Vetinity'ye elle yazar; kayıt "Kaydedildi" olur ve yeniden gönderilmez. Bugünkü elle geri kayıt özelliği bu yedek yol olarak korunur.

### 6.5 Kesinti

- Bakanlık servisine ulaşılamazsa klinik çalışması durmaz; kayıtlar kuyrukta bekler ve servis açılınca gönderilir.
- Kesinti, mevzuattaki kayıt süresini aşma riski taşıyorsa hekime uyarı gösterilir; hekim kaydı HBS'e doğrudan girebilir.
- Vetinity tarafındaki kesintiler ve olaylar kayıt altına alınır; Bakanlık verisini etkileyen bir olay Bakanlığa bildirilir (bkz. 7.6).

## 7. Bilgi güvenliği ve kişisel verilerin korunması

### 7.1 İletim ve saklama

- Tüm bağlantılar TLS 1.2 ve üzeri ile şifrelidir; yazılımın internet yüzünde HSTS ve güvenlik başlıkları uygulanır.
- Bakanlık istemci bilgileri ve hekim yetki belirteçleri sunucuda şifreli saklanır (ASP.NET Data Protection); uygulama yanıtlarında dönmez, günlüklere yazılmaz.
- Veritabanı yedekleri her gece alınır, bütünlüğü doğrulanır, sunucu dışındaki kopya şifrelenmiş olarak tutulur.

### 7.2 Erişim denetimi

- Rol bazlı yetki: HBS'e gönderim yalnız veteriner hekim rolüne, yönetim ayarları yalnız klinik yöneticisine açıktır.
- Her klinik verisi ayrıdır; bir kliniğin kullanıcısı başka kliniğin verisine erişemez. Bu ayrım veri erişim katmanında zorunlu süzgeçle uygulanır ve otomatik testlerle denetlenir.
- Vetinity platform yöneticisi klinik verisine kendiliğinden erişemez; destek erişimi yalnız kliniğin daveti ile ve klinik tarafından geri alınabilir şekilde verilir.
- Yetkisi değişen kullanıcının açık oturumu yeni yetkiye göre yenilenir.

### 7.3 Erişim ve işlem kaydı

- HBS'e her gönderim, iptal, sorgu ve hazır veri ekranının her açılışı denetim kaydına yazılır: kullanıcı, hekim, klinik, kayıt, zaman, işlem, Bakanlık yanıt kodu ve dönen numara.
- Denetim kayıtları kullanıcılar tarafından değiştirilemez ve silinemez.
- Kişisel kimlik numaraları denetim kaydına açık yazılmaz.
- Bakanlığın talebi halinde belirli bir hekim ya da kayda ilişkin işlem kayıtları Bakanlığa sunulur.

### 7.4 Veri yerelliği

- Vetinity'nin uygulama ve veritabanı sunucuları Türkiye'dedir. Bakanlık sistemlerine gönderilen ve oradan alınan veriler bu sunucularda işlenir ve saklanır.
- Entegrasyon canlıya alınmadan önce sunucu dışı yedek kopyası da yurt içindeki bir depolama hizmetine taşınır.
- Bakanlıktan alınan veriler yurt dışına aktarılmaz.

### 7.5 Kişisel verilerin korunması (6698 sayılı Kanun)

- Klinik veri sorumlusu, Vetinity veri işleyendir; aralarındaki veri işleme sözleşmesi Vetinity'nin yalnız kliniğin talimatıyla ve hizmet amacıyla veri işlemesini öngörür.
- Hasta sahibine yapılan aydınlatmada, aşı ve reçete bilgisinin mevzuat gereği Bakanlık sistemlerine iletildiği belirtilir.
- Yalnız işlem için gerekli alanlar gönderilir; Bakanlıktan yalnız işlem için gerekli bilgi sorgulanır (en az veri ilkesi).
- HBS'ten alınan hayvan ve sahip bilgisi yalnız ilgili kayıt için kullanılır; toplu sorgu, profil oluşturma ya da pazarlama amacıyla kullanılmaz.
- Kimlik numaraları ekranda maskeli gösterilir; tam değer yalnız yetkili kullanıcıya gösterilir ve her gösterim kayda alınır.

### 7.6 Saklama ve imha

- Aşı ve reçete kayıtları ile HBS numaraları, kliniğin saklama ve imha politikasına ve mevzuattaki sürelere göre saklanır.
- Gönderim günlükleri ve Bakanlık yanıtları en az 5 yıl saklanır; Bakanlık farklı bir süre belirlerse o süre uygulanır.
- Hekim yetki belirteçleri, yetki geri alındığında ya da süresi dolduğunda silinir.
- Ruhsatlı ürün listesinde geçmiş kayıtların bozulmaması için listeden çıkan ürünler işaretlenerek saklanır.

### 7.7 Olay yönetimi

- Bakanlık verisini ya da hekim yetkilendirmesini etkileyen bir güvenlik olayında ilgili yetkiler derhal askıya alınır.
- Olay Bakanlığa ve kişisel veri ihlali söz konusuysa mevzuattaki süre içinde Kişisel Verileri Koruma Kurulu'na ve ilgili kliniğe bildirilir.
- Bakanlığın talep edeceği güvenlik standartlarına (ör. Bilgi ve İletişim Güvenliği Rehberi) uyum ve sızma testi gibi değerlendirmeler canlı geçiş öncesinde, Bakanlığın belirleyeceği kapsamda yapılır.

## 8. Test ortamı ve pilot uygulama

### 8.1 Bakanlıktan talep ettiklerimiz

1. Teknik doküman: servis tanımları, veri alanları, kod listeleri, hata kodları, iş kuralları (zorunlu alanlar, kayıt süreleri, iptal ve düzeltme kuralları).
2. Test ortamı erişimi ve test kimlik bilgileri; test için kullanılabilecek örnek hayvan ve hekim kayıtları.
3. Hekim yetkilendirme yönteminin (4.2) belirlenmesi.
4. Gerekli ise protokol ya da taahhütname metni.
5. Teknik sorular için iletişim kişisi ya da kanalı.

### 8.2 Test aşaması

- Geliştirme yalnız test ortamında, gerçek kişi verisi kullanılmadan yapılır.
- Test senaryoları: başarılı kayıt; eksik alan; geçersiz mikroçip ve kimlik numarası; kaydı olmayan hayvan; ruhsat listesinden çıkmış ürün; aynı kaydın iki kez gönderimi; zaman aşımı sonrası yeniden deneme; iptal ve düzeltme; yetkisi geri alınmış hekim; servis kesintisi.
- Sonuçlar Bakanlığa test raporu olarak sunulur; canlı ortama geçiş Bakanlığın onayıyla yapılır.

### 8.3 Pilot uygulama önerisi

- **Kapsam:** Bir klinik ve bu klinikte çalışan 1–2 veteriner hekim. Pilot kliniğin adı ve ili Bakanlığın onayından sonra bildirilecektir.
- **Sıra:** her işlem türü Bakanlık kabul testini geçtiği hafta pilota alınır: önce ruhsatlı ürün listesi ve ürün özellikleri özeti, sonra aşı kaydı (ATS), en son e-Reçete. Pilotlar birbirini beklemez.
- **Süre:** her işlem türü için en az 2 hafta.
- **Denetim:** Pilot süresince hekim, Vetinity'den gönderilen kayıtları HBS ekranından da kontrol eder; farklar günlük olarak kayda alınır.
- **Başarı ölçütleri:** gönderilen her kaydın HBS'te karşılığının bulunması (mutabakat farkı sıfır); çift kayıt olmaması; hatalı gönderimin hekime anlaşılır biçimde bildirilmesi; hekimin HBS'e ayrıca veri girme süresinin azalması.
- **Raporlama:** Pilot sonunda Bakanlığa kayıt sayıları, hata türleri, çözüm süreleri ve hekim geri bildirimini içeren rapor sunulur. Genel kullanıma geçiş Bakanlığın onayına bağlıdır.

## 9. İş planı ve zaman çizelgesi

Süreler, Bakanlığın teknik dokümanı ve test ortamı erişimini sağladığı tarihten (**T0**) itibaren tahmindir. İşler paralel yürütülür; toplam süre **yaklaşık 2 aydır (8 hafta)**. Vetinity'de aşı, reçete ve ürün verisi bugün yapılandırılmış olarak tutulduğundan ve HBS'e gönderilecek verinin hazırlığı mevcut olduğundan, işin büyük kısmı servis bağlantısıdır. Bakanlık incelemesi ve onay süreleri Bakanlığın takvimine bağlıdır; plan Bakanlığın belirleyeceği yöntem ve kurallara göre güncellenir.

| Aşama | İş | Süre (tahmini) | Çıktı |
|---|---|---|---|
| 0 | Teknik görüşme; yöntem, veri alanları ve güvenlik koşullarının netleşmesi; gerekiyorsa protokol | T0'dan önce | Toplantı tutanağı, protokol |
| 1 | Ruhsatlı ürün listesi ve KÜB erişimi (T7, T8): veri alımı, ürün eşleme, gösterim | T0 + 0–1. hafta | Test ortamında çalışan liste |
| 2 | Hekim yetkilendirmesi (4.2), hayvan sorgusu (T5) | T0 + 1–3. hafta | Yetkilendirme akışı, test raporu |
| 3 | Aşı kaydı (T1, T2, T6): gönderim, iptal, mutabakat | T0 + 1–4. hafta | Test raporu |
| 4 | e-Reçete (T3, T4): gönderim, iptal, gerekirse elektronik imza | T0 + 3–6. hafta | Test raporu |
| 5 | Güvenlik değerlendirmesi ve Bakanlık kabul testi (her işlem hazır olduğu hafta) | T0 + 2–6. hafta | Kabul onayı |
| 6 | Pilot klinik: liste 2. haftadan, aşı 5. haftadan, e-Reçete 7. haftadan itibaren | T0 + 2–8. hafta | Pilot raporu (8. hafta) |
| 7 | Genel kullanım: diğer kliniklere aşamalı açılış | Bakanlık onayından sonra | Dönemsel kullanım raporu |

Genel kullanıma geçtikten sonra:

- Bakanlık sistemlerindeki değişiklikler Bakanlığın bildireceği geçiş süresi içinde yazılıma yansıtılır.
- Hekim yetkileri, hata oranları ve mutabakat sonuçları sürekli izlenir; Bakanlığın talep edeceği dönemlerde rapor sunulur.
- Bakanlık bir güvenlik ya da kullanım sorunu bildirirse ilgili işlem derhal durdurulabilir.

## 10. Taahhütler

Vetinity olarak:

1. Bakanlık sistemlerine yalnız Bakanlığın belirlediği yöntemle erişeceğimizi; HBS ekranlarını tarayıcı eklentisi ya da benzeri yollarla otomatikleştirmeyeceğimizi,
2. Hekimin e-Devlet şifresini ve kişisel kimlik doğrulama bilgilerini almayacağımızı ve saklamayacağımızı,
3. Her kaydı yalnız ilgili hekimin onayıyla ve onun adına göndereceğimizi,
4. Bakanlıktan alınan verileri yalnız bu başvuruda belirtilen amaçla kullanacağımızı, değiştirmeyeceğimizi, satmayacağımızı ve üçüncü kişilere vermeyeceğimizi,
5. Bakanlığın belirleyeceği güvenlik koşullarına, istek sınırlarına ve denetimlere uyacağımızı,
6. Bakanlık verisini etkileyen her olayı gecikmeden bildireceğimizi

beyan ederiz.

[Tarih] · [Ad Soyad]

---

## Gönderim notları (iç not, gönderilen metne girmez)

### Doldurulacak alanlar

| Alan | Kim doldurur | Not |
|---|---|---|
| Muhatap birim | Dolduruldu | Veteriner Sağlık Ürünleri Daire Başkanlığı: iki başvuruya da yanıtı veren birim (CİMER yanıt başlığı, kullanıcı ekran görüntüsü 2026-11-28). Üst genel müdürlüğü yanıtta görünmediği için yazılmadı |
| CİMER başvuru numaraları | Çıktıda | İki başvuruya (16.11.2026 HBS web servisi ve ilaç listesi; 17.11.2026 ruhsatlı ürün listesi) 27.11.2026 tarihinde tek ortak yanıt geldi; İlgi ikisini de anar. Numaralar depoya yazılmaz, Word/PDF üretilirken doldurulur |
| Ad soyad, telefon, e-posta (ön yazı, 1.1, taahhüt) | Kullanıcı | Başvuru gerçek kişi olarak yapılır (2026-11-28: işletme henüz kurulmadı, vergi no yok). T.C. kimlik no ve adres CİMER formunda zaten istendiği için metne yazılmaz. İşletme kurulunca 1.1'e unvan ve vergi bilgisi eklenebilir |
| Tarih | Çıktıda | Word/PDF üretilirken gönderim günü yazılır (ilk sürüm 28.11.2026) |

### Dosyada verilen ve kullanıcı onayı gereken taahhütler

Bunlar ürün kararıdır. **Kullanıcı 2026-11-28'de dördünü de onayladı ("Kalsın").** Hepsi entegrasyon canlıya alınmadan yapılacak işlerdir; Bakanlık olumlu yanıt verince backlog'a açılır.

- **İki adımlı doğrulama (4.2):** Vetinity'de bugün yok. Entegrasyon canlıya alınmadan hekim hesaplarında zorunlu yapılacağı yazıldı.
- **Yurt içi yedek (7.4):** Bugün sunucu dışı yedek Google Drive'da şifreli tutuluyor ([CANLI-ISLETIM-KILAVUZU](CANLI-ISLETIM-KILAVUZU.md) bölüm 9). Bakanlık verisi için yurt içi depolamaya geçileceği yazıldı; maliyet doğurabilir.
- **Sızma testi (7.7):** Bakanlık isterse yaptırılacağı yazıldı; bağımsız firma maliyeti doğurur.
- **Gönderim yalnız hekim rolü (4.2):** HBS yardımcısında bugün geri kayıt `Prescriptions.Update` / `Vaccinations.Update` izniyle yapılıyor; entegrasyonda ayrı bir "HBS'e gönder" izni gerekir.

### Web araştırması (2026-11-28)

İşaretler: [O] okundu, [A] yalnız arama sonucunda görüldü.

| Bulgu | Kaynak | Durum |
|---|---|---|
| HBS (`hbs.tarbil.gov.tr`) HAYGEM e-hizmetlerinde listeleniyor; kurum dışı giriş yalnız e-Devlet | [HAYGEM e-hizmetler](https://www.tarimorman.gov.tr/HAYGEM/Menu/48/E-Hizmetler), HBS giriş sayfası | [O] |
| TÜRKVET ve KKKS 2016'da HAYBİS çatısında birleşti: Hayvan Kayıt Sistemi (TÜRKVET) ve Veteriner Bilgi Sistemi | [GKGM duyurusu](https://www.tarimorman.gov.tr/GKGM/Duyuru/205/Hayvan-Kayit-Sistemleri-_turkvet-Ve-Kkks_-Tek-Bir-Sistemde-Birlestirildi) | [O] |
| 2021–2025 Hayvan Sağlığı Sektör Politika Belgesi: firmaların kendi sistemlerinden İTS ve ATS'ye doğrudan aktarım arayüzü oluşturulmalı (yani 2021'de yoktu) | [Politika belgesi PDF](https://www.tarimorman.gov.tr/TAGEM/Belgeler/yayin/HAYVAN%20SA%C4%9ELI%C4%9EI%20SEKT%C3%96R%20POL%C4%B0T%C4%B0KA%20BELGES%C4%B0_2021-2025.pdf) | [O]; başvuruda 1.3'te kullanıldı |
| Veteriner İlaç Takip Sistemi Bakanlığın kendi sistemi (TİTCK İTS değil), 01.03.2018'den beri e-Reçete ile entegre; perakende `vetilac.tarbil.gov.tr` | Politika belgesi; e-Reçete ve İTS talimatı (GKGM, KEO kopyası) | [O] |
| Hekim HBS kullanıcılığı İl Müdürlüğü'ne başvuruyla; serbest hekimden oda kayıt belgesi | Talimat (KEO kopyası) | [O]; talimat 2017/18 sürümü |
| Onaylanan e-Reçete benzersiz şifre alır, sahip ilacı bu şifreyle alır | Talimat | [O] |
| Tebliğ 2026/2 (RG 18.04.2026/33228) 2024/11'i kaldırdı; kedi/köpek aşıları VETBİS tamamlanana kadar "ATS veya diğer sistemler" üzerinden | [alomaliye kopyası](https://www.alomaliye.com/2026/04/18/veteriner-biyolojik-urunler-ve-hayvan-tanimlama-ucretleri-tebligi/) | [O], Resmî Gazete'den teyit edilmedi; başvuruda T1 "ATS ya da Bakanlığın belirleyeceği sistem (ör. VETBİS)" yazıldı |
| Kimliklendirme Yönetmeliği md. 9/5: bilgi değişiklikleri (aşı dahil) en geç 15 günde kaydedilir; md. 16/1-ç aşı adı, firma, parti no, tarihler veri tabanında | Lexpera birleştirilmiş metin | [O] |
| Bilgi ve İletişim Güvenliği Rehberi kuruma hizmet veren üçüncü tarafı doğrudan değil, kurumun tedarik şartlarıyla dolaylı bağlar | Siber Güvenlik Başkanlığı SSS dokümanı | [O] |
| Özel sektöre açık web servis, entegratör yetkisi ya da veri paylaşım başvuru süreci | — | Bulunamadı |
| Ruhsatlı ürün listesinin makine okunur sürümü (Excel, CSV, açık veri) | SearchProduct sayfası, açık veri portalı | Bulunamadı |
| HBS'i Bilgi Teknolojileri Genel Müdürlüğü'nün işlettiği | BTGM raporu (404) | [A] |

### Doğrulanmayanlar

- Bakanlığın üçüncü taraf yazılımlara açık web servisi, işlem anahtarı (idempotency) desteği, durum sorgusu ve hekim bazında yetkilendirme ekranı olup olmadığı bilinmiyor. Dosya bunları "Bakanlığın sunması halinde" diliyle yazdı.
- e-Reçete'de imza yöntemi doğrulanmadı: e-imza ya da SMS onayı gerektiğine dair resmî kaynak bulunamadı. Bugünkü giriş e-Devlet ile.
- Kedi/köpek aşısının ATS'e girilme süresi doğrulanmadı ("10 gün" çiftlik hayvanı genelgesinden); dosya süre yazmadı.
- Ruhsatlı ürün listesinde ürün kimliği ve ruhsat numarası alanı görünmüyor (ADR-049 D2); "varsa" diye yazıldı.
- Kolayvet ve FugeVet'in HBS bağlantısı tarayıcı eklentisi; resmî olduğuna dair kaynak yok. Dosyada rakip adı geçmiyor.

### Kanal

Bakanlığın yanıtı "Bakanlığımıza başvuru yapılması" diyor. Önerilen yol, önceki iki başvuru gibi **CİMER** (e-Devlet ile giriş). e-Devlet girişi kimliği doğruladığı için ıslak ya da elektronik imza gerekmez; metinde imza alanı yoktur.

1. CİMER'e e-Devlet ile girilir, yeni başvuru açılır, kurum olarak Tarım ve Orman Bakanlığı seçilir.
2. Ön yazının metni (Konu ve İlgi dahil) başvuru metni kutusuna yapıştırılır.
3. **CİMER ek olarak yalnız görüntü kabul ediyor (png, jpg, jpeg, tiff, tif; kullanıcı, 2026-11-28).** PDF'in 11 sayfası ayrı PNG olarak (A4, yaklaşık 200 dpi, sayfa başı 230–490 KB) yüklenir; kutudaki metin "ekte 11 sayfa görüntü" der ve PDF/Word sürümünün e-postayla iletilebileceğini ekler. Dosya sayısı ya da boyut sınırı çıkarsa sayfalar birleştirilir ya da JPG'ye çevrilir. Kullanıcı tek dosya istedi (2026-11-28): 11 sayfa alt alta tek JPG (1240 px genişlik, yaklaşık 2,9 MB; tarayıcıda açılır) ve çok sayfalı TIFF (yaklaşık 4,5 MB) üretildi; önerilen JPG. Düz metin sürümü görünüm yüzünden tercih edilmedi.
4. Başvuru numarası bu belgeye yazılmaz, kullanıcıda kalır.

İkinci yol: yanıtı gönderen birime e-posta ya da dilekçe. Gönderimi kullanıcı yapar.

### Gönderim kaydı

| Tarih | Kanal | Durum |
|---|---|---|
| 2026-11-28 | CİMER (e-Devlet, başvuru tipi İstek) | **Gönderildi** (kullanıcı). Metin kutusunda kısa ön yazı; ekte 11 sayfa JPG (Sayfa-01 ön yazı, 02–11 ek; toplam yaklaşık 2,4 MB, CİMER sınırı 3.072 KB). Başvuru numarası kullanıcıda, bu belgeye yazılmadı. Yanıt bekleniyor |
