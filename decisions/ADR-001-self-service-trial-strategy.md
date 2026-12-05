# ADR-001 — Self-service trial stratejisi

## Durum

Kabul edildi

## Bağlam

Veteriner klinik yönetim yazılımlarında yaygın müşteri edinme modeli, potansiyel müşterinin satış temsilcisiyle görüşmesi, demo planlaması ve ardından erişim almasıdır. Bu model:

- Ürün keşfini yavaşlatır
- Küçük klinikler için giriş bariyeri oluşturur
- Ürünün gerçek değerini deneyimlemeden karar vermeyi zorunlu kılar

Vetinity, gizlenen veya yalnızca satış temsilcisinin ekran paylaşımında gösterilen bir ürün olarak konumlandırılmayacaktır. Doğrudan deneyimlenebilen modern bir SaaS olarak konumlandırılacaktır.

## Karar

1. **Self-service trial** ana müşteri edinme kanallarından biri olacaktır.
2. Kullanıcı kendi hesabını oluşturabilecek; trial başlatmak için biriyle görüşmesi **gerekmeyecektir**.
3. Deneme süresi başlangıç kararı olarak **14 gündür**.
4. Canlı demo tamamen kaldırılmayacak; büyük klinikler, hastaneler ve kurumsal müşteriler için **isteğe bağlı** canlı demo sunulabilecektir.
5. Trial hesabı günlük kullanımın büyük bölümünü deneyimleyebilecektir; gerçek dış sistem işlemleri kısıtlanabilir (detay: trial kısıtlama politikası).

## Gerekçe

- Modern SaaS beklentisi: kullanıcı anında deneyimlemek ister
- Küçük klinikler satış sürecine katlanmak istemez
- Ürün kalitesi kendi kendini satmalıdır
- Canlı demo kurumsal satış için hâlâ değerlidir; ancak ana kanal olmamalıdır

## Değerlendirilen alternatifler

| Alternatif | Neden reddedildi |
|---|---|
| Yalnızca satış temsilcisi ile demo | Yüksek sürtünme; ölçeklenemez edinme |
| Sınırsız ücretsiz plan | Maliyet kontrolü zor; değer algısı düşer |
| Canlı demonun tamamen kaldırılması | Kurumsal müşteriler kişiselleştirilmiş demo isteyebilir |

## Olumlu sonuçlar

- Daha hızlı müşteri edinimi
- Ürün değerinin doğrudan deneyimlenmesi
- Trial metrikleri ile veri odaklı optimizasyon
- Modern SaaS konumlandırması

## Riskler ve olumsuz sonuçlar

- Trial kötüye kullanımı (sahte hesaplar, kaynak tüketimi)
- Düşük nitelikli trial kayıtları (satış ekibi yükü)
- Gerçek dış sistem işlemlerinin trial'da kısıtlanması kullanıcı beklentisi yaratabilir

## Uygulama etkileri

- Kayıt ve onboarding akışı self-service olmalı
- Trial süresi ve kısıtlamalar abonelik modülünde yönetilmeli
- Trial metrikleri toplanmalı ([TRIAL-008](../backlog/feature-backlog.md))
- Canlı demo akışı ayrı kanal olarak korunmalı ([TRIAL-005](../backlog/feature-backlog.md))
- 2026-11-15 (kullanıcı kararları): rakipler denemeyi kapalı tutsa da deneme açık kalır. Toplu ve sahte hesaba karşı: kayıt e-posta koduyla doğrulanır, kod isteği Cloudflare Turnstile ister, bir e-posta adresiyle ve bir vergi/TC kimlik numarasıyla yalnız bir deneme açılır (vergi numarası şimdilik zorunlu, karar değerlendiriliyor; tek ayarla gevşetilebilir). SMS telefon doğrulaması ücret nedeniyle yapılmadı ([INT-003](../backlog/feature-backlog.md) ertelendi). Ayrıntı: [TRIAL-001](../backlog/feature-backlog.md), backend `docs/TRIAL_SIGNUP_ABUSE_API_CONTRACT.md`.

## İlgili belgeler

- [Feature backlog — TRIAL maddeleri](../backlog/feature-backlog.md)
- [Release plan — Aşama 3](../roadmap/release-plan.md#aşama-3--self-service-trial-açılışı)
- [Roadmap P0](../roadmap/roadmap.md#p0--çıkış-öncesi-ürün-deneyimi)
- [Ürün vizyonu](../vision/vision.md)

## Ek (2026-11-30, kullanıcı kararı): deneme kiracısında içe aktarma sınırı yok

Kullanıcının sözü: "Evet, sınır koyma. Klinik deneme aşamasında böyle bir sorun yaşarsa kullanmaz projeyi."

- Deneme kiracısındaki içe aktarma tablo başına 500 satır sınırı (TRIAL-004) kalktı; E-vet, Kolayvet ve Excel aktarmalarının hepsi için. `Trial.ImportLimitExceeded` kodu ve sihirbazdaki deneme uyarısı yok.
- Kötüye kullanıma karşı yalnız teknik güvenlik tavanı kalır ve deneme ile ücretli kiracıda aynıdır: dosya 10 MB, tablo başına 50.000, parti toplamı 100.000 satır, arka plan işlerinin zaman aşımı (backend `IMPORT_API_CONTRACT.md` §4.1, `TRIAL_LIMITS_API_CONTRACT.md` K4).
- Denemenin öbür sınırları aynen durur: hatırlatma e-postası günde 20, dışa aktarma 1.000 satır, elle açılan kayıtta kullanım kotası (1.000 müşteri, 2.000 hasta) ve 500 MB depolama.
- **İçe aktarma kullanım kotasına da bakmaz** (karar 2026-11-30, aynı gün): aktarmanın açtığı müşteri ve hasta TRIAL-006 kotası (1.000 müşteri, 2.000 hasta) sayılmadan oluşur; klinik eski verisini denemede tam taşır. Elle açılan yeni kayıt kotada kalır. Kural tek yer backend `TrialQuotaGuard` (`fromImport`).
