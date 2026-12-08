# Muhasebe eşik analizi: Kolayvet "Muhasebe" menüsüne göre eksiklerimiz

Tarih: 2026-12-03. Durum: öneri, kullanıcı görmedi.

**Kaynaklar:**
- Kolayvet: kullanıcının ekran görüntüsündeki Muhasebe menüsü (2026-12-03) ve [competitors/kolayvet.md](../competitors/kolayvet.md).
- Vetinity: backend `main-be` ve frontend `main-fe` ana dalı. Kanıt dosyaları tabloda.
- Önceki belge: [KOLAYVET-KARSILASTIRMA-2026-11.md](KOLAYVET-KARSILASTIRMA-2026-11.md). Oradaki maddeler (E8 tedarikçi, E12 yazarkasa POS) burada tekrar yazılmadı; yalnız atıf var.

---

## 1. Kolayvet menüsü ve bizdeki karşılığı

| Kolayvet öğesi | Bizde | Karşılık ve kanıt |
|---|---|---|
| Kasa | Var | Para › Kasa sekmesi: bakiye, para girişi/çıkışı, kasalar arası aktarım. Çoklu kasa (Profesyonel ve üstü). `CashRegister.cs`, `CashMovement.cs`, `CashMovementsController.cs`, `features/cash-registers` |
| Tahsilatlar | Var (adı farklı) | Para › **Ödemeler** sekmesi aslında müşteriden alınan tahsilatlar. Ücrete bağlanır, fazlası krediye döner. `Payment.cs`, `PaymentAllocation.cs`, `features/payments/pages/payments-list-page` |
| Ödemeler (kliniğin yaptığı ödeme, gider) | Kısmen | Yalnız **nakit** kasa çıkışı ve gelir/gider türü (`CashMovementKind.Out`, `CashMovementCategory`: Bankaya yatırma, Masraf, Bozuk para, Diğer). Kartla, havaleyle ya da vadeli yapılan gider girilemez; tedarikçi ve belge no yok |
| Tahsilat Ekle | Var | `features/payments/pages/payment-new-page`, `PaymentsController` |
| Ödeme Ekle | Kısmen | Kasa sekmesinde "para çıkışı" ile aynı sınır: yalnız nakit, yalnız kasadan |
| Borç Listesi | Var | Raporlar › Borç raporu. `ReportsController outstanding-balances` (CSV, Excel, PDF) |
| e-Dönüşüm | Var | Para › e-Belgeler: e-Fatura, e-Arşiv, e-SMM; her pakette. `Domain/EDocuments`, `features/e-documents` |
| Kasa Raporu | Var | Raporlar › Kasa hareketleri ve Gün sonu (kasa sayımı, açılış, fark). `CashRegistersController report`, `EndOfDayReportsController cash-summary`, `CashCount.cs` |
| Gelişmiş Raporlar | Kısmen | İşletme performansı: ciro, tahsilat, hekim/tür/kalem kırılımı, dönem karşılaştırması. **Gider yok**, bu yüzden gelir-gider ya da kâr görülmez. `PerformanceSummaryDtos.cs`, `PerformanceBreakdowns.cs` |

**Özet:** Gelir tarafı (ücret, tahsilat, borç, e-belge, kasa) Kolayvet'le eşit ya da daha iyi. Eksik olan **gider tarafı**: kliniğin yaptığı ödemeler, bunların raporu ve nakit dışı hesaplar.

---

## 2. Günlük muhasebe işinde eksikler

| # | Eksik | Bugün bizde | Öneri | Öncelik |
|---|---|---|---|---|
| M1 | **Gider kaydı** | Gider yalnız nakit kasa çıkışı; tutar, tür ve açıklama. Kira, elektrik, maaş gibi bankadan ödenen gider girilemiyor | Ayrı "Gider" kaydı: tarih, tür, tutar, ödeme yöntemi (nakit, kart, havale), açıklama, belge no, isteğe bağlı belge eki. Nakitse kasa hareketi de yazılır. Mevcut gelir/gider türleri kullanılır, yeni tür listesi açılmaz | P1 |
| M2 | **Gelir-gider raporu** | Tahsilat ve ciro raporlanıyor, gider raporlanmıyor | Dönem raporu: tahsilat − gider = net; türe göre gider dağılımı; önceki dönemle karşılaştırma. İşletme performansına bir bölüm olarak eklenir. M1'e bağlı | P1 |
| M3 | **Banka ve POS hesapları** | Kart ve havale tahsilatı hiçbir hesaba yazılmıyor (`Payment.CashRegisterId` yalnız nakitte dolu). Bankadaki para izlenmiyor | Kasa listesine "banka hesabı" ve "POS hesabı" türü. Kart/havale tahsilatı ve gideri ilgili hesaba yazılır, bankaya yatırma kasalar arası aktarım olur. Kolayvet'te kasa hesapları bu işi görüyor | P2 |
| M4 | **Müşteri hesap ekstresi** | Müşteri kartında ücretler ve ödemeler ayrı ayrı; tarih sıralı borç/alacak dökümü ve yürüyen bakiye yok. Eski programdan aktarılan hareketler yalnız bilgi paneli | Müşteri kartında "Hesap ekstresi": tarih aralığı, ücret, tahsilat, kredi, iade, yürüyen bakiye; PDF ve WhatsApp/e-posta ile gönderim. Kolayvet müşteri kartında var | P2 |
| M5 | **Tedarikçi cari** | E8'de kayıtlı (P2) | E8'e ek: M1'deki gider kaydı tedarikçi seçebilmeli; mal kabul tutarı tedarikçiye borç yazar, gider ödemesi borcu kapatır. E8 ile birlikte yapılır | P2 (E8 ile) |
| M6 | **Muhasebeciye dönem dökümü** | e-belge listesi ve raporlar ayrı ayrı dışa aktarılıyor | Ay sonu tek paket: e-belgeler, tahsilatlar (yönteme göre), giderler, kasa hareketleri; Excel. Mali müşavire gönderilir | P2 |
| M7 | **Borca vade ve hatırlatma** | Borç raporu var; borcun vadesi ve hatırlatması yok | Ücrete ya da müşteri bakiyesine vade tarihi; vadesi geçen borç listesi ve hatırlatma (mevcut hatırlatma altyapısıyla). Büyük ameliyat ve yatış borcunda işe yarar | P2 |
| M8 | **Tahsilat yöntemleri** | Nakit, kart, havale (`PaymentMethod`) | Yönteme "Diğer" eklemek ucuz. Kredi kartı / banka kartı ayrımı M3 ile anlam kazanır | P3 |
| M9 | **Taksitli ödeme planı** | Yok. Kart taksiti bankada yapılır, bizi ilgilendirmez | Müşteri borcunu klinik içi taksitlere bölmek. Talep görülürse; M7 çoğu ihtiyacı karşılar | P3 |
| M10 | **Çek / senet** | Yok | Kolayvet'te yöntem olarak var. Klinikte nadir; talep görülürse yöntem + vade olarak | P3 |
| M11 | **Tekrarlayan gider** | Yok | Kira, abonelik gibi aylık gideri şablondan tek tıkla girmek. M1'den sonra | P3 |
| M12 | **Tam kâr-zarar** | Yok | Ürün maliyeti (`StockMovement.UnitCost`, `Product.PurchasePrice` var), amortisman, vergi. Resmî defter mali müşavirin işi; biz yönetim raporu verelim, M2 yeterli. Satılan malın maliyetiyle brüt kâr ileride | P3 |

**Var olanlar (eksik sanılmasın):**
- Kasa devri: gün sonu sayımında önceki günün sayımı ve kasanın defter bakiyesi gösteriliyor (`CashCountFeatures.cs` `CashCountPreviousDto`).
- Kasalar arası aktarım ve bankaya yatırma (nakit çıkışı olarak) var.
- Müşteri kredisi, mahsup ve iade var (`ClientCredit*`).
- Yazarkasa POS entegrasyonu E12'de (P3).

---

## 3. Menü adı ve gruplama önerisi

**Ad:** "Para" yerine **"Muhasebe"**. Klinik personeli bu bölümü bu adla arıyor; rakiplerde de bu ad kullanılıyor. Görünüm ve sıra bizim kalır.

Not: "Muhasebe" resmî defter (yevmiye, mizan) beklentisi doğurabilir. Bunu karşılamıyoruz ve karşılamamalıyız; mali müşavire döküm (M6) bu beklentiyi kapatır.

**Bölüm başlığı:** "Para ve stok" → "Muhasebe ve stok".

**Önerilen sekmeler (sıra günlük kullanıma göre):**

| Sıra | Sekme | Bugünkü karşılığı | Değişiklik |
|---|---|---|---|
| 1 | Kasa | Kasa | Başa alınır: günün ilk ve son işi |
| 2 | Tahsilatlar | Ödemeler | **Ad değişir.** "Ödemeler" kliniğin yaptığı ödeme gibi okunuyor; gider sekmesi gelince karışır |
| 3 | Giderler | yok | **Yeni** (M1). Gelene kadar sekme açılmaz |
| 4 | Ücretler | Ücretler | Aynı |
| 5 | Ücret bekleyenler | Ücret bekleyenler | Aynı |
| 6 | Satışlar | Satışlar | Aynı |
| 7 | e-Belgeler | e-Belgeler | Aynı |

Borç raporu, kasa hareketleri ve gün sonu Raporlar'da kalır (ADR-003, tek Raporlar girişi). Gelir-gider raporu (M2) da Raporlar › Para kartları arasına girer.

**Sıra önerisi:** önce yalnız ad değişikliği ("Muhasebe", "Tahsilatlar", sekme sırası). Kod küçük, karar kullanıcıda. Sonra M1 + M2 birlikte, ardından M3 ve M4.

---

## Açık karar (koordinatöre)

1. Menü adı "Muhasebe" ve "Ödemeler" → "Tahsilatlar" yeniden adlandırması. URL'ler (`/panel/payments`) değişmez; yalnız görünen ad.
2. M1 gider kaydının paket kısıtı: kasa Profesyonel'de; gider kaydı her pakette mi olmalı? Öneri: her pakette (Temel'deki klinik de gider girer), çoklu kasa ve banka hesabı (M3) Profesyonel'de kalsın.
