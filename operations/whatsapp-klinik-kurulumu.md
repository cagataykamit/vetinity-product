# WhatsApp otomatik hatırlatma — klinik kurulumu (ekran paylaşarak)

Sürüm 2 · 2026-12-01 (müşteri başına izin, "İPTAL" yanıtı) · Karar: [ADR-057](../decisions/ADR-057-whatsapp-cloud-api-klinik-hesabi.md) · Sözleşme: backend `docs/WHATSAPP_API_CONTRACT.md`.

Koordinatör ya da kullanıcı, klinik yöneticisiyle ekran paylaşarak yapar. Süre: yaklaşık 45 dakika, şablon onayı için birkaç dakika ile bir gün
ek bekleme. Klinik ödemeyi Meta'ya kendi kartıyla yapar; Vetinity'ye ek ücret yok. Belirteç, gizli anahtar ve parola sohbete, e-postaya ya da
nota yazılmaz; klinik yöneticisi kendisi kopyalayıp panele yapıştırır.

## 0. Önce konuşulacaklar

- **Hangi numara?** Cloud API'ye bağlanan numara telefondaki WhatsApp ya da WhatsApp Business uygulamasında **artık kullanılamaz**. Hasta
  sahiplerinin bugün yazdığı numara korunmak isteniyorsa hatırlatmalar için **ayrı numara** (ikinci hat ya da SMS / sesli arama alabilen sabit
  hat) seçilir. Numara daha önce WhatsApp'ta kullanıldıysa önce oradaki hesap silinmelidir.
- **Görünen ad:** kliniğin adı (Meta onaylar; tabela adıyla uyumlu olmalı).
- **Kart:** Meta'ya ileti ücretini ödeyecek kart (dolar cinsinden; Türkiye'de utility iletisi yaklaşık $0,0009).
- **Hasta sahibi izni:** hatırlatma yalnız **WhatsApp izni işaretli** müşteriye gider. Klinik kayıtta hasta sahibine sorar ve formdaki
  "WhatsApp'tan hatırlatma izni var" kutusunu işaretler. Mevcut müşteriler izinsiz başlar: izin alınanlar Müşteriler › **WhatsApp izni**
  ekranında seçilip "Bu müşterilerden WhatsApp ile hatırlatma izni aldığımızı beyan ederiz." onaylanarak toplu işaretlenir (kim, ne zaman, kaç
  müşteri kayda geçer). Hasta sahibi portaldan açıp kapatabilir; iletiye "İPTAL" ya da "DUR" yazarsa izni kendiliğinden kapanır.
- **Klinik telefonu:** iletide kliniğin telefonu yazar; Ayarlar › Klinikler'de telefon tanımlı olmalıdır.

## 1. Meta işletme hesabı

1. business.facebook.com › Hesap oluştur. İşletme adı ve bilgiler **kliniğin** (vergi kaydı kliniğin).
2. İşletme doğrulaması bu aşamada zorunlu değildir (günlük sınır 250 farklı kişiyle başlar; tek klinik için yeterli). Sınır artışı istenirse
   Meta'nın işletme doğrulaması yapılır.

## 2. Meta uygulaması, WhatsApp hesabı ve numara

1. developers.facebook.com › Uygulamalarım › Uygulama oluştur › tür **İşletme** › işletme portföyü olarak 1. adımdaki hesap.
2. Uygulamaya **WhatsApp** ürününü ekleyin; WhatsApp Business hesabı (WABA) oluşturulur ya da seçilir.
3. WhatsApp › API kurulumu › **Telefon numarası ekle**: görünen ad, kategori (ör. Hayvan bakımı), numara; SMS ya da sesli aramayla gelen kodla
   doğrulayın. Görünen ad onaya gider.
4. Aynı ekrandaki **Phone Number ID** ve **WhatsApp Business Account ID** sonraki adımda kullanılır (gizli değildir).

## 3. Ödeme yöntemi

WhatsApp Manager (business.facebook.com/wa/manage) › Hesap ayarları › **Ödeme yöntemi** › kart ekleyin. Kart yoksa ileti gönderilmez;
panelde "Meta ödeme sorunu" uyarısı çıkar.

## 4. Kalıcı erişim belirteci

1. İşletme ayarları › Kullanıcılar › **Sistem kullanıcıları** › Ekle › rol **Yönetici**.
2. Sistem kullanıcısı › **Varlık ata**: uygulama (tam kontrol) ve WhatsApp hesabı (tam kontrol).
3. **Belirteç oluştur** › uygulamayı seçin › süre **Hiçbir zaman** › izinler: `whatsapp_business_messaging`, `whatsapp_business_management`.
4. Belirteci klinik yöneticisi kopyalar; bir kez gösterilir. Sohbete yazılmaz.

## 5. Panelde bağlama

1. Vetinity › Ayarlar › İletişim › **WhatsApp** (yetki: klinik ayarı, `Clinics.Update`).
2. **WhatsApp hesabı** kartına: Phone Number ID, WABA ID, kalıcı belirteç ve uygulama gizli anahtarı (developers.facebook.com › uygulama ›
   Uygulama ayarları › Temel › **Uygulama gizli anahtarı** › Göster). **Bağla ve sına.**
3. Kart "Bağlı" olmalı; numara, görünen ad, kalite ve günlük sınır görünür. Hata çıkarsa Türkçe neden yazar (yanlış belirteç, numara başka hesapta…).

## 6. Teslim bildirimleri (webhook)

1. Paneldeki **Geri arama adresi** ve **Doğrulama belirteci**ni kopyalayın.
2. developers.facebook.com › uygulama › WhatsApp › **Yapılandırma** › Webhook › Düzenle: iki değeri yapıştırın › **Doğrula ve kaydet**.
3. Webhook alanları › **messages** › Abone ol.
4. Panelde webhook satırı "Meta adresi doğruladı" olmalı. İlk deneme iletisinden sonra "Son bildirim …" görünür.

## 7. Şablonlar

1. Panel › Otomatik hatırlatma › Şablonlar › **Eksik şablonları Meta'ya gönder**. İki şablon "Meta onayı bekliyor" olur.
2. Elle oluşturmak gerekirse: WhatsApp Manager › İleti şablonları › Şablon oluştur › kategori **Yardımcı program** (Utility) › dil **Türkçe** ›
   ad ve gövde paneldeki gibi (Metni kopyala; örnek değerler panelde). Değişken sırası değiştirilmez.
3. Onay genellikle dakikalar içinde gelir; "Reddedildi" olursa ret nedeni panelde görünür. Metne tanıtım, kampanya ya da ilaç adı eklenmez.

## 8. Deneme ve açma

1. Panel › Deneme iletisi: klinik yöneticisinin kendi numarası, "Meta'nın örnek iletisi". İleti telefona gelmeli; geçmişte "Teslim edildi" /
   "Okundu" görünmeli.
2. Şablonlar onaylanınca "Randevu hatırlatması (örnek değerlerle)" da denenir.
3. **WhatsApp'tan otomatik hatırlatma gönder** açılır, **Kaydet**. Kartta "N müşteride WhatsApp izni var" yazar; sıfırsa **İzinleri işaretle**
   bağlantısıyla toplu işaretleme ekranına geçilir (önce tercihi WhatsApp olanlar listelenir).
4. Ayarlar › Hatırlatmalar: randevu ve aşı hatırlatması açık mı, kaç saat / gün önce? E-posta da gitsin mi (kanal ayrı anahtardır)?

## 9. Sonrası

- Gönderim geçmişi panelde (Ayarlar › WhatsApp). "Gönderilemedi" satırlarında Türkçe neden yazar (alıcı WhatsApp kullanmıyor, şablon onaysız…);
  izni sonradan kapanan müşterinin bekleyen iletisi "atlandı" olur.
- Hasta sahibinin yanıtları kliniğin Meta hesabına düşer; panelde yalnız sayısı görünür (gelen kutusu yok). Yanıtlar WhatsApp Manager'dan ya
  da kliniğin işletme uygulamasından okunur.
- Kart "Otomatik gönderim durdu" derse nedeni okunur (ödeme, hesap kilidi, belirteç). Sorun giderilince **Bağlantıyı sına**; belirteç yenilenmişse
  **Belirteci değiştir**.
- Numara kalitesi "Düşük"e inerse (engelleme, şikâyet) Meta gönderimi sınırlar; şablon metni ve hatırlatma sıklığı gözden geçirilir.

## Meta test numarasıyla deneme (Vetinity içi)

Meta her yeni uygulamaya ücretsiz bir **test numarası** verir (WhatsApp › API kurulumu). Test numarası yalnız izinli listeye eklenen en çok beş
alıcıya ileti gönderir; izinli listede olmayan numara için panel "Alıcı test numarasının izinli listesinde değil" der. Geçici belirteç 24 saatte
dolar; kalıcı belirteç 4. adımdaki gibi alınır. Belirteci kullanıcı yerel ortamda kendisi girer (user-secrets ya da panel); sohbete yapıştırılmaz.
