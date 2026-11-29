# Kolayvet — Rakip Analizi

İnceleme: 2026-11-28. Kolayvet v4 uygulaması, Standart Paket (yıllık) hesabı, salt okunur. Kayıt eklenmedi, değiştirilmedi, silinmedi; dosya indirilmedi. Bu belgede kişisel veri yok. Hücre biçimleri, sayfanın kendi dışa aktarma fonksiyonundan yalnız biçim kalıbı olarak okundu (ör. `9999-99-99`). Paket içerikleri `kolayvet.com/fiyatlar` sayfasından (erişim 2026-11-28).

Karşılaştırma ve satış maddeleri: [KOLAYVET-KARSILASTIRMA-2026-11](../roadmap/KOLAYVET-KARSILASTIRMA-2026-11.md).

## Ürün özeti

Türkiye pazarında bulut tabanlı veteriner klinik yazılımı. Kendini "Türkiye'nin en büyük ve en gelişmiş veteriner klinik yönetim yazılımı" olarak tanıtıyor. Pet klinikleri yanında büyükbaş klinikleri, barınaklar, pet otelleri ve kuaförleri hedefliyor. Tanıtım sitesinde sahipler ve hekimler için çok sayıda ücretsiz araç var (doz ve CRI hesaplayıcı, yaş hesaplama, QR pati kimliği, büyükbaş rasyon ve gebelik hesaplayıcıları).

## Paketler (fiyat sayfası, yıllık, KDV dahil)

| Paket | Yıllık | Kullanıcı | Pakete ek gelenler |
|---|---|---|---|
| Standart | 5.990 TL (liste 8.000) | 3 | ürün ve hizmet, reçete ve muayene, akıllı aşı takibi, satış takibi, kasa, gelişmiş hatırlatıcılar, hazır çıktı şablonları, WhatsApp |
| Profesyonel | 11.900 TL (liste 15.000) | 5 | muhasebe takibi, ürün ve stok takibi, alışlar ve tedarikçiler, e-Dönüşüm ve e-Fatura, kritik stok ve SKT takibi, özel SMS başlığı, push bildirim, gelişmiş raporlama, canlı eğitim |
| S Plus | 25.990 TL (liste 35.000) | 10+ | hızlı satış ekranı, öncelikli destek, patron ekranı, yapay zeka botu, özel raporlar, onboarding, çoklu şube, öncelikli yenilikler |
| Premium | teklif | sınırsız | gelişmiş muayene ve doküman yönetimi, görev yönetimi, YZ teşhis yardımı, sıramatik, İK, 100+ rapor, profesyonel web sitesi |

Fiyat sayfasındaki tam listede "Yalnızca Bizde" işaretli 12 özellik var (Vetinity hedefi, TIER-001…012). Laboratuvar sonuçları, IDEXX, cihaz entegrasyonu, PACS/DICOM, API ve depo yönetimi üst paketlerde.

## Modül ve ekran haritası

| Ana menü | Ekranlar |
|---|---|
| Genel Bakış | müşteri/hasta/satış grafikleri; bugünkü aşılar, randevular, son tahsilat/satış, destek talepleri; hızlı müşteri, hasta, aşı, randevu, satış, tahsilat |
| Randevular | Randevu Takvimi, Aşı Takvimi (takvim görünümü), Son Randevular, Gelişmiş Raporlar |
| Müşteriler | Müşteri Listesi (Tümü / Borçlu / Yeni / Pasif / Arşivlenmiş / Tarbil kaydı olmayan / İYS kaydı olmayan), Telefon Rehberi, Dökümanlar, Dış Müşteriler, Yeni Müşteri. Entegrasyonlar menüsü: toplu SMS, İYS, toplu uygulama şifresi, Dışa Aktar, İçe Aktar, Petvet/Türkvet/Tanımsız hasta eşitleme (beta) |
| Hastalar | Hasta Listesi, Muayeneler, Reçeteler, Konaklama, Laboratuvar (Standart'ta kilitli), Tohumlama |
| Aşı Takvimi | Tüm / Bugünkü / Yaklaşan / Geçen / Yapılmamış / Yapılmış aşılar, ATS & ITS Takip, Aşı Listesi (tür, gün, yenileme, ürün, ücret), takvim görünümü |
| Satışlar | satış geçmişi, Barkodlu Satış, Yeni Satış, tahsilat/ödeme ekle |
| Ürünler | Ürün Listesi, Hizmetler, Kategoriler, Markalar, Tedarikçiler (kilitli), Vet-zon Pazaryeri bağlantısı |
| Muhasebe | Kasa (birden çok kasa hesabı), Tahsilatlar, Ödemeler (tedarikçiye), Borç Listesi, e-Dönüşüm, Kasa Raporu |
| Raporlar | ~90 rapor; Standart'ta çoğu kilitli |
| Ayarlar | işletme, özelleştirme, fatura, randevu ayarları; müşteri mobil uygulaması (izinler, kampanyalar, banner, sosyal medya görselleri, indirme linki); kullanıcılar, personeller, yetkiler; SMS ve WhatsApp; çıktı şablonları; müşteri ve klinik hatırlatıcıları; tanımlamalar; entegrasyonlar (e-Fatura, Tarbil, İYS, web sitesi, yazarkasa POS); işlem kayıtları, depo, verileri sıfırla, güncelleme geçmişi. "Şube Yönetimi (çok yakında)" |

Hasta kartı sekmeleri: aşı takvimi, randevular, muayeneler, reçeteler, konaklama, dökümanlar ve belgeler, kilo takibi, tohumlamalar. Müşteri kartı: hastalar, alacaklar ve satışlar, tahsilatlar, hesap ekstresi.

## Veri modeli (form alanlarından)

- **Müşteri:** ad soyad, cep ve ikincil telefon, TC, e-posta, doğum tarihi, şehir/ilçe/mahalle, adres, özel notlar, kritik notlar, kanal bazlı iletişim izni (SMS, bildirim, WhatsApp, e-posta), İYS durumu, Tarbil kaydı, grup, edinme kanalı, meslek, protokol no, kayıt tarihi, uygulama şifresi, bakiye.
- **Hasta:** müşteri, tür (Kedi, Köpek, Kuş, Sürüngen, Kemirgen, Egzotik, Diğer), ırk (zorunlu), ad, doğum tarihi (zorunlu), cinsiyet, Tarbil servisi (Petvet mikroçip / Tanımsız hayvan) ve sistem no, mikroçip no/tarih/bölge, karne no, renk, kilo, saldırgan mı, kısır mı ve tarihi, huy, ayırt edici özellik, protokol no, kan grubu, mama, notlar, kritik notlar.
- **Muayene:** müşteri, hasta, semptomlar ve teşhisler (çoklu seçim), vücut ısısı, nabız, solunum, ağırlık, şikâyet + hikâye, tedavi açıklaması, ara tutar, indirim, KDV, toplam, tarih, durum (devam ediyor, iptal, gözlem, tamamlandı), personel.
- **Aşı kaydı:** müşteri, hasta, aşı (tanımlı liste), aşı tarihi, durum (ileri tarihli / yapılmış), not, uygulayan hekim, yapılma tarihi, sonraki aşı tarihi ve aşısı, seri no, kullanılan ürün, ücret.
- **Reçete:** sınıf (tavsiye / muayene / tedavi), tarih, stoktan düşülsün mü, müşteri, tür, hastalar, hastalık türleri.
- **Ürün:** tür (ürün, aşı, ilaç, sperma, mama ve takviye, aksesuar), ad, barkod, satış fiyatı, KDV ve dahil/hariç, birim, stok takibi, stok, alış fiyatı, SKT, tedarikçi, kategori, marka, paket içeriği, kritik stok, Tarbil seri no ve servisi (ATS/ITS), seri no.
- **Satış:** tarih, personel, müşteri (müşterisiz olabilir), hasta, fatura no, tutarlar, iç ve müşteriye görünen not.
- **Kasa:** tahsilat (müşteri, tutar, yöntem: nakit, havale/EFT, kredi kartı, banka kartı, çek-senet, diğer; tarih, not); tedarikçiye ödeme; kasa hesapları ve hareketleri; borç listesi.
- **Konaklama:** pansiyon veya hospitalizasyon, oda, giriş/çıkış, tedavi, uygulamalar, mama, ilaç, alerji, malzeme, not, tutar.
- **Tohumlama:** suni/doğal, boğa, tohum tarihi, hatırlatma, sonuç, gebelik, tahmini doğum, kuruya alma.

## Dışa aktarma

Tam yedek yok. Liste ekranlarındaki "Dışa Aktar" ekrandaki tabloyu `.xlsx` olarak indirir. Yalnız ekrandaki sayfa iner; tümü için sayfa altındaki satır sayısından "Tümünü listele" seçilmeli. Başlık satırı ilk satırdır. Dışa Aktar her ekranda başka menüde: Müşteri Listesi'nde Entegrasyonlar, Hasta Listesi ve Aşı Takvimi'nde Hızlı İşlemler, Hasta Listesi (Detaylı) raporunda Filtrele yanındaki Dışa Aktar > Excel Dosyası.

| Ekran | Biçim | Sütunlar | Not |
|---|---|---|---|
| Müşteri Listesi | Excel, CSV | Müşteri NO, Müşteri Adı, Cep Telefonu, Kalan bakiye, TC Kimlik No | telefon hücresinde numara iki kez bitişik; bakiye nokta ondalıklı |
| Hasta Listesi | Excel | Müşteri NO, Müşteri Adı, Hasta NO, Hasta Adı, Türü, Cinsiyet, Irkı, Aşı Takvimi, Mikroçip | doğum tarihi, renk, kısırlık, kilo, not yok |
| Aşı Takvimi > Tüm Aşılar | Excel | Müşteri NO, Müşteri Adı, Müşteri Telefon, TC, Hasta NO, Hasta Adı, Hasta Tür, Aşı, Aşı Tarihi, Yapılma durumu, Yapılma Tarihi, Seri No, Lokasyon | Aşı Tarihi Türkçe ay adıyla (`28 Kasım 2026`); durum Yapıldı/Yapılmadı; Yapılma Tarihi `yyyy-aa-gg`; uygulayan hekim yok |
| Muayeneler | Excel | Muayene NO, Tarih, Müşteri No, Müşteri Adı, Hasta No, Hasta Adı, Durum, Şikayet + Teşhis | tedavi, vitaller, hekim yok; değer biçimi görülmedi |
| Reçeteler | Excel | NO, Müşteri / Hasta, Reçete bilgileri | birleşik metin |
| Tohumlama | Excel | Müşteri, Hasta, Durum, Kalan bakiye, Tür, Tarih | |
| Ürün Listesi | Excel | Durum, Stok, Ürün NO, Ürün, Barkod, Seri numarası, Satış fiyatı, Alış fiyatı | kategori, KDV, birim yok |
| Satışlar | Excel | İşlem No, Tarih, Müşteri, Açıklama, Toplam, Tahsilat, Durum | müşteri numarası yok |
| Kasa / Kasa Hareketleri | Excel, PDF | Tarih, Müşteri, Kategori, Tutar, Ödeme Yöntemi | |
| Bakiyesi Olan Müşteriler, Yeni Müşteri Listesi, Hasta Listesi (Detaylı) | Excel, PDF | rapor sütunları | |
| Dışa aktarması olmayan | — | randevular, tahsilatlar listesi, hizmetler, konaklama, dökümanlar, kilo takibi, lab | |

İçe aktarma: müşteri, hasta, muayene, aşı takvimi, ürün ve hizmet için ekran başına `.xls` şablonu. Şablonlar dışa aktarmadan çok daha zengin (ör. hasta şablonunda doğum tarihi, renk, kısırlık, mikroçip bölgesi var). Yani içe alırken zengin, dışarı verirken dar.

## Güçlü yönler

- Ön masa hızı: ana sayfadan tek tıkla müşteri, hasta, aşı, randevu, satış, tahsilat.
- Aşı listesinden (gün ve yenileme kuralı) otomatik aşı takvimi.
- Mesajlaşma: SMS, WhatsApp, toplu gönderim, otomatik hatırlatıcılar, İYS.
- Devlet sistemleri: Tarbil, Petvet/Türkvet eşitleme, ATS/ITS takibi.
- Geniş hedef kitle: büyükbaş (tohumlama), pet otel (konaklama), barınak.
- Pazarlama içeriği: sahip ve hekim için ücretsiz web araçları.

## Zayıf yönler

- Tam veri dışa aktarma yok; liste dışa aktarmaları dar ve sayfa sayfa.
- Standart pakette stok/SKT, e-fatura, gelişmiş raporlama, tedarikçi ve lab yok; raporların çoğu kilitli.
- Muayene kaydı serbest metin ve seçim listesi; kesinleştirme, ek not ya da kayıt defteri akışı menüde görülmedi.

## Vetinity için çıkarımlar

- Kolayvet'ten geçiş, ekran ekran dışa aktarma ile yapılır; geçiş planı ve rehber ayrı (geçiş dalı açılınca `IMPORT_API_CONTRACT.md`).
- Eksikler ve satış maddeleri: [KOLAYVET-KARSILASTIRMA-2026-11](../roadmap/KOLAYVET-KARSILASTIRMA-2026-11.md).
