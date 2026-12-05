# ADR-037 — Satış ortağı ve indirim kodu

## Durum

**Kabul edildi (2026-10-22, kullanıcı: "tamam 12 ay sürsün, yıllık satışta da 1 kerelik"; diğer maddelerde koordinatör önerisi).** Bağlam: [ADR-035](ADR-035-paketler-ve-fiyat.md) (yıllık indirim kalktı; indirim yalnız satış ortağı kodu ile). Satış ortakları kendi kodlarını müşteriye verir; müşteri kodla indirim alır, ortak komisyon kazanır; platform yöneticisi her ortağın satışını görür.

## Karar

1. **Varlıklar:** *Satış ortağı* (ad, e-posta, telefon, aktif/pasif; kişisel veri asgari). *İndirim kodu* (kod, ortak, müşteriye **indirim yüzdesi**, ortağa **komisyon yüzdesi**, geçerlilik başlangıç/bitiş, isteğe bağlı kullanım limiti, aktif/pasif). Bir ortağın birden çok kodu olabilir. *Kod kullanımı* (kod, kiracı/klinik, tarih, paket, her tahsilat için indirim ve komisyon tutarı, durum).
2. **Yüzdeler kod başına ayarlanır** (varsayılan yok, platform yöneticisi her kodda girer; öneri varsayılan %10 indirim, %20 komisyon).
3. **İndirim süresi = ilk 12 ay.** Aylık faturalandırmada ilk 12 tahsilat, **yıllık ödemede tek tahsilat** indirimli olur. 12 ay dolunca fiyat normale döner.
4. **Komisyon süresi = ilk 12 ay, tahsilat bazlı.** Komisyon **yalnız gerçek tahsilat olduğunda** (deneme süresinde değil) ve net tutar (KDV hariç, indirim sonrası) üzerinden işlenir; aylık ödemede ilk 12 tahsilat, **yıllık ödemede tek seferlik** (yıllık tek tahsilat 12 ayı kapsar). Tahsilat iade/iptal edilirse ilgili komisyon geri alınır.
5. **Tek kod / kötüye kullanım:** bir kiracı yalnız bir kod kullanır (kayıtta ya da ilk abonelik öncesi); ortak kendi kliniği için kendi kodunu kullanamaz; süresi dolan, pasif, limiti dolan kod reddedilir; doğrulama ucu anonim ve hız sınırlı, numaralandırmaya karşı "geçersiz kod" tek tip yanıt verir.
6. **Giriş yolları:** kayıt/abonelik sayfasında "Ortak kodu" alanı ve hazır bağlantı `vetinity.com/r/KOD` (kod kayıt akışına taşınır; zorunlu olmayan çerez KULLANILMAZ, URL parametresi ve oturum belleği yeterli).
7. **Görünürlük:** ilk sürümde yalnız **platform yöneticisi** (Vetinity'nin kendi yönetimi) ortak listesini, ortak başına kullanım/ücretli müşteri sayısı/ciro/hak edilen-ödenen komisyonu ve kullanım satırlarını görür; klinikler ortakları ve diğer klinikleri göremez. Ortağın kendi satışlarını görmesi sonraki sürüm (yalnız sayı/tutar, klinik kimliği olmadan).
8. **Komisyon ödemesi** sistem dışıdır; yönetici kaydı "ödendi" işaretler (tarih, not). Hukuki/vergisel niteliği (ortak serbest meslek/şirket, fatura) hukuki/mali görüş konusu, kod bunu çözmez.

## Sonuçlar

- Backend: ortak/kod/kullanım tabloları (migration), platform yöneticisi uçları, anonim kod doğrulama, abonelik/ödeme akışına indirim ve komisyon hesabı (mevcut faturalandırma sağlayıcı soyutlamasıyla), rapor uçları.
- Frontend: kayıt/abonelik akışında kod alanı ve `/r/:kod` yönlendirmesi, platform yöneticisine "Satış ortakları" yönetim ekranı ve raporu.
- Açık: faturalandırma altyapısının (iyzico) indirimli tutarı çekebilmesi ve tahsilat olayını bildirmesi koddan doğrulanacak; yıllık ödeme seçeneği OLACAK ve **kendi indirimi vardır** (kullanıcı, 2026-10-22, "B mantıklı"): yıllık fiyat = 10 ay fiyatı ("2 ay hediye"; Temel ₺9.990, Profesyonel ₺19.900, KDV hariç), tek tahsilat. **Kod indirimi yıllık indirimin ÜZERİNE uygulanır (üst üste biner)**; örn. yıllık + %10 kod ≈ toplam %25 indirim. Komisyon tabanı tüm indirimler sonrası net tutardır (KDV hariç); komisyon tek seferliktir. Sitede yıllık seçenek, faturalandırma altyapısı yıllık dönemi destekleyince eklenir (keşif bulgusuna bağlı; ADR-035'te yıllık satırı geri eklendi).

## Uygulama notu (2026-10-22, dal `feat/satis-ortagi-indirim-kodu`, main'e alınmadı)

Ayrıntı ve uç sözleşmesi: backend `docs/SALES_PARTNER_DISCOUNT_API_CONTRACT.md` (§0 keşif). Migration `AddSalesPartnerDiscountCodes` yazıldı, **uygulanmadı**.

**Keşif bulguları (koddan):**

- **iyzico:** Checkout Form ile **tek seferlik** kart çekimi var (kart saklanmaz, tekrarlayan/otomatik yenileme yok). Ödeme sonucu imzası doğrulanan webhook ile gelir (`PaymentSucceeded`); callback yalnız yönlendirme. İndirimli tutar sağlayıcıya geçilebiliyor (tutar checkout'ta hesaplanıp gönderiliyor) → Sonuçlar'daki "indirimli tutarı çekebilmesi ve tahsilat olayını bildirmesi" açığı: **evet, iki koşul da sağlanıyor**.
- **Dönem:** yalnız **aylık** (aktivasyon + 1 ay); süre dolunca kiracı yeniden ödeme başlatır. **Yıllık dönem desteklenmiyor** (dönem sabit, fiyat yapılandırması plan başına tek tutar, checkout'ta dönem seçimi yok) → yıllık ödeme ayrı iş (backlog BILL-001). İndirim/komisyon kuralı yıllık dönemi hesaplayacak şekilde hazır ve testli: fiyat sırası plan → yıllık indirim (10 ay) → kod → net, komisyon net üzerinden tek seferlik. **Güncelleme 2026-10-26:** yıllık dönem BILL-001 ile eklendi (checkout `billingPeriod`, oturum dönemi saklanır, indirim/komisyon oturumun dönemiyle hesaplanır; backend `docs/SUBSCRIPTION_YEARLY_BILLING_API_CONTRACT.md`).
- **Fiyat:** kodda değil yapılandırmada; ödemeye **KDV eklenmiyor** (çekilen tutar = yapılandırılan fiyat, KDV hariç kabul edildi).
- **İade/iptal:** sağlayıcıdan iade olayı ve abonelik iptal komutu **yok**.
- **Platform yöneticisi:** JWT'de `platform_admin` claim'i var ama bununla korunan uç yoktu; `PlatformAdmin` rolü tüm izinlere bağlı olduğundan izinle klinik yöneticisinden ayrılamıyordu → yeni izin yerine claim'e bakan politika eklendi.

**Sapmalar / uygulama kararları:**

1. 12 ay penceresi **ilk gerçek tahsilatla** başlar (deneme sayılmaz). Aylıkta kural "pencere içindeki tahsilat" olarak uygulandı (aylık yenilemede en çok 12 tahsilat); pencere içindeki plan yükseltme fark tahsilatları da indirimlidir.
2. Komisyon yalnız **imzası doğrulanan webhook** tahsilatında yazılır; doğrulamasız panel "finalize" ve test sağlayıcısı (Manual) komisyon üretmez.
3. İade/iptal sağlayıcıdan gelmediği için platform yöneticisi tahsilat satırını gerekçeyle "İptal" işaretler; ödenmiş komisyon "geri alınacak" toplamına girer.
4. Kendi kodunu kullanma engeli: ortak kaydında isteğe bağlı bağlı kurum kimliği **ve** e-posta karşılaştırması; ikisinde de tek tip "geçersiz kod".
5. Kod kayıttan sonra da girilebilir, ancak yalnız **ilk ücretli tahsilattan önce** (abonelik sayfası).
6. Menü: Yönetim grubunda yalnız platform yöneticisine görünen "Satış ortakları" öğesi (görev tanımına göre; ADR-023 madde 4 "yeni sayfa kendi satırını almaz" ile gerilim: klinik kullanıcısı bu satırı hiç görmez).

**Mevcut akışta görülen, bu işte düzeltilmeyen riskler:** (a) panel finalize ucu ödemeyi sağlayıcıdan doğrulamadan aboneliği etkinleştiriyor; (b) süresi dolmuş denemede üst plana geçişte fark deneme penceresine göre oranlanıyor ve çekilen tutar 1 kuruşa iniyor.

**Düzeltme (2026-10-24, backend dal `feat/bill-002-003`, backlog BILL-002/003; main'e alınmadı):** (a) panel finalize yalnız `Manual` sağlayıcı oturumunu etkinleştirir; iyzico/Stripe oturumunda 409 `Billing.ManualFinalizeNotAllowed` döner, etkinleştirme yalnız imzası doğrulanan webhook ile olur (sağlayıcıya sorgu eklenmedi). (b) Süresi dolmuş deneme/ücretli dönemde yükseltme hedef planın tam fiyatıyla çekilir, kod indirimi bu tutara uygulanır; oranlama yalnız etkin ücretli dönem içindeki yükseltmede kalır.

## Ek (2026-11-29): Yıllık ödemede 2 ay hediye kalır

2026-11-25'te yıllık ödemenin 6 ay ücretine ("yarı fiyat") indirilmesi istenmişti; kod yalnız dalda kaldı, canlıya çıkmadı. Kullanıcı kararı (2026-11-29): **"yarı fiyat" olmayacak, kural "2 ay hediye"**: yıllık ödemede 10 ay ücreti alınır, canlıdaki kural budur. `SubscriptionPricing.YearlyBilledMonths = 10` tek yerde kalır; katalog, panel özeti ve checkout tutarı aynı kuraldan okur. Tanıtımda kazanç metni sayfada bir kez yazılır ("Yıllık ödemede 2 ay hediye", Paketler'de dönem anahtarının yanında); kartlarda tekrar etmez. Dal `feature/gecis-destegi-herkese`: 6 ay commit'i ve onu geri alan commit birlikte durur (BE `2ca67f84`, `cdd9d552`); net etkisi yoktur.

## Ek (2026-11-30): Koda ücretsiz ay ve fiyat kilidi

Kurucu klinik teklifi (ADR-035 2026-11-30 eki) için indirim koduna iki isteğe bağlı koşul eklendi; mevcut kodlar etkilenmez (ikisi de 0):

- **Ücretsiz ay** (0–12): kodla kayıt olan, hiç ödeme yapmamış kiracıya denemenin üstüne ödemesiz etkin dönem verir.
- **Fiyat kilidi** (0–60 ay): kodun kullanıldığı andaki paket fiyatlarını sabitler; abonelik kesilince düşer.

İndirim yüzdesi %0 olabilir (kurucu kod indirim değil, ücretsiz dönem ve kilit verir); komisyon %0 ile ortak Vetinity'nin kendisidir. Koşullar kullanım anında kopyalanır, sonradan kodu değiştirmek var olan kullanımları etkilemez. "Kodun geçerli sayılması" ve tek tip geçersiz yanıt kuralı (madde 5) değişmedi; kullanım limiti dolunca kod geçersizdir.

## Ek (2026-12-01): İndirim süresi koda özel; yıllık ödemede pencere kuralı

Kurucu klinik teklifi değişti (ADR-035 2026-12-01 eki: fiyat kilidi yerine 24 ay %20 indirim). Bunun için madde 3–4'teki sabit "ilk 12 ay" koda özel oldu:

- **İndirim süresi (ay)** kod koşuludur: 1–36, varsayılan **12**. Mevcut kodların değeri 12'dir; davranışları değişmez. Kullanım anında koddan kopyalanır (yüzdeler gibi). Komisyon penceresi aynı süreyi izler.
- **Pencere başlangıcı:** ilk tahsilatın karşılık geldiği **ücretli dönemin başlangıcı**. Normalde ödeme anıdır; kurucu klinik ücretsiz dönemde öderse ödenen dönem ücretsiz dönemin bitişinde başladığı için pencere de o gün başlar.
- **Aylık:** dönem başlangıcı pencere içindeyse indirim tamdır (değişmedi).
- **Yıllık (yeni kural):** yıllık ödemenin indirimi, ödenen yılın **pencere içinde kalan süresi oranında**dır. Gerekçe: madde 3'teki "yıllıkta tek tahsilat" kuralının amacı, bir yıllık ödemenin 12 ayı kapsadığı için indirimli sürenin 12 ayı aşmamasıydı ("yıllık satışta da 1 kerelik"). Oran kuralı bunu genelleştirir:
  - 12 aylık kodda ilk yıllık ödeme tam indirimli, ikinci yıllık ödeme pencere dışında kalır → indirimsiz. Eski davranış korunur.
  - 24 aylık kodda iki yıllık ödemenin ikisi de tam indirimli.
  - Pencere sonunu aşan yıllık ödemede (ör. birkaç aylık ödemeden sonra yıllığa geçiş) indirim yalnız pencere içinde kalan kısma uygulanır; toplam indirimli süre koda yazılan süreyi aşmaz. Eski kurala göre bu durumda yıllık ödeme hiç indirim almıyordu; bu küçük değişiklik bilerek yapıldı (müşteri vaat edilen süreyi tam alır, fazlasını almaz).
  - Paket yükseltme farkında da aynı oran uygulanır (yükseltilen kalan dönemin pencere içindeki kısmı).
- **Komisyon:** tahsilatın dönemi pencereyle örtüşüyorsa net tutar üzerinden işlenir (eskisi gibi tek kural); kurucu kodunda komisyon %0.
- **Uygulama:** dal `feature/kurucu-indirim-24-ay`. BE `2bdd22aa` (kod, migration `AddDiscountCodeDurationMonths`, testler), `02d134cc` (sözleşme §10); FE `c8a89c15` (abonelik), `7f4f60f7` (kod formu). Kural tek yerde: `DiscountRedemption.DiscountShare`.

## Ek (2026-12-01, ikinci): Komisyon paket başına, süresi 12 ay

Kullanıcı kararı (2026-12-01): satış ortağı komisyonu pakete göre olacak. Madde 2'deki tek komisyon yüzdesi ve 2026-12-01 ekindeki "komisyon penceresi indirim süresini izler" kuralı bununla değişir.

- **Oranlar:** Temel **%20**, Profesyonel **%15**, Kurumsal **%10**. Yeni kodda bu değerler varsayılan gelir. Platform yöneticisi kod başına değiştirebilir. Oranlar kullanım anında koddan kopyalanır; kodu sonradan değiştirmek var olan kullanımları etkilemez. Mevcut kodların tek oranı üç pakete aynen taşınır (canlıda henüz kod yok).
- **Hangi oran:** her tahsilat, o tahsilatın paketinin oranıyla hesaplanır. Paket değişirse sonraki tahsilatlar yeni paketin oranını alır. Yükseltme farkı tahsilatında yeni paketin oranı geçerlidir. Tahsilat kaydı paketi ve uygulanan oranı saklar.
- **Taban (değişmedi):** kliniğin indirim sonrası gerçekten ödediği tutar, KDV hariç. Ücretsiz aylarda tahsilat olmadığından komisyon yoktur. İade edilen tahsilatın komisyonu düşer.
- **Süre:** ilk tahsilatın ücretli dönem başlangıcından itibaren **12 ay**, kodun indirim süresinden **bağımsız**. Uygulama kararı: kullanıcı "12 ay" dedi; indirim süresi artık koda özel (1–36 ay) olduğundan komisyon ona bağlı kalsaydı uzun indirimli bir ortak kodu 12 aydan uzun komisyon öderdi.
  - 24 aylık indirimli kodda komisyon 12. ayda biter, indirim sürer.
  - 12 aydan kısa indirimli kodda komisyon 12 aya kadar sürer; bu tahsilatlar indirimsizdir.
- **Yıllık ödeme:** tutarın tamamına aynı oran uygulanır. Komisyon tahsilatla hak edilir (madde 4'teki "tek seferlik" ile aynı). Yıllık ödemenin dönemi 12 ay içinde başlıyorsa tamamı komisyonludur; indirimdeki gibi oranlama yoktur.
- **Ödeme:** ay sonunda, tahsil edilmiş (iptal edilmemiş) tutarlar üzerinden. Gerçek ödeme işletme açılınca başlar; sistem şimdiden hesaplayıp tutar. Ödeme sistem dışıdır (madde 8).
- **Görünürlük (değişmedi):** yalnız platform yöneticisi. Kod formunda üç oran; tahsilat listesinde ve CSV'de paket ve uygulanan oran görünür. Klinik tarafında hiçbir şey görünmez.
- **Uygulama:** dal `feature/komisyon-paket-bazli`. BE `6780ee8b` (sözleşme §11), `9ba7ab3e` (kod, migration `AddPlanCommissionRates`, testler); FE `664b8313` (kod formu, tahsilat listesi). Backend sözleşmesi `docs/SALES_PARTNER_DISCOUNT_API_CONTRACT.md` §11. Kural tek yerde: `DiscountRedemption.RecordCollection` (süre) ve `PlanCommissionRates` (paket oranı).
