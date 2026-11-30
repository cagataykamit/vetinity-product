# ADR-028 — Aşı "gecikmiş" ve "yaklaşan" tanımı gün bazlıdır

## Durum

**Kabul edildi (2026-10-16, kullanıcı kararı).** Klinik ayarı olarak seçtirilmez; tek tanım (ayar eklemek iki davranışı sürekli desteklemek demek, ADR-025'teki sadelik ilkesi). Pilotta bir klinik saat bazlı ister ise yeniden değerlendirilir.

## Karar

1. **Gün sınırı klinik yerel günüdür (Europe/Istanbul).** "Bugün" = o günün 00:00'ından 24:00'ına kadar.
2. **Gecikmiş aşı:** vadesi **bugünün başından önce** olan planlı aşı. Bugün vadesi olan aşı, saati geçmiş olsa bile "bugün" sayılır, gecikmiş sayılmaz; ertesi gün gecikmiş olur.
3. **Yaklaşan aşı (Pano uyarısı, "önümüzdeki 7 gün"):** vadesi bugünün başından itibaren bugün dahil 7 takvim günü içinde olan planlı aşı. Liste bağlantısı (başlangıç/bitiş tarihi) aynı aralığı taşır; sayı ile liste birebir uyuşur.
4. Vefat eden hastanın aşıları her iki tanımda da sayılmaz (değişmez).
5. Tanım **tek yerde** (backend) yaşar; sayaç, listeler, hasta özeti, hatırlatma işçisi ve frontend aynı kuralı kullanır.

## Sonuçlar

- Backend: tanımı kullanan her yerin envanteri ve tek kurala bağlanması; testler; sözleşme belgeleri.
- Frontend: Pano kartı/uyarısı ve liste bağlantısı aynı aralığı kullanır; yerel hesap varsa kaldırılır.
- Hatırlatma işçisi bu tanımı kullanıyorsa müşteriye giden mesajın zamanı değişebilir; etkisi raporlanır.

## Ek (2026-11-30, kullanıcı kararı): 1 ay sınırı yalnız uyarılar içindir

**Bağlam.** 2026-11-21'de "gecikmiş aşı son 1 takvim ayı görünsün" kararı verildi ve kod bunu bütün gecikmiş görünümlerine uyguladı. Kolayvet aktarma denetiminde (gerçek dosya) eski programdan gelen 75 geçmiş vadenin 71'i bu yüzden hasta kartında görünmedi: kart "planlanmış aşı yok" diyordu. Kullanıcı kararın anlamını netleştirdi: sınır, klinik uzun süredir gelmeyen kişilerin bilgisiyle bunalmasın diye **uyarılar** içindir; veri gizlenmez.

**Karar.**

1. **Uyarı ayrı kavramdır, son 1 takvim ayı** (değişmedi, karar 2026-11-21): pano ve Bugün uyarıları, Rapor Merkezi "Bakmanız gerekenler" sayacı, bildirim ve hatırlatma sayıları, rozetler. Bunlar "son 1 ayda" diye yazar.
2. **Görünürlük ayrı kavramdır, veri gizlenmez:** hasta kartı (özet "Sıradaki" ve Yapılacaklar), takvim (eski vade kendi gününde), sahip portalının Aşılar sayfası, muayenedeki hasta bağlamı, AI "aşısı geciken" araması ve hasta geçmişi özeti bütün gecikmiş dozları gösterir.
3. **Gecikmiş aşı listesi:** varsayılan görünüm son 1 ay; filtreyle ("1 aydan eski dahil") bütün gecikmişler görülür. Aşı raporu (durum + tarih aralığı) zaten tamamını verir.
4. **Aktarma sonu:** "Eski programdan gelen gecikmiş aşılar" listesi indirilebilir (müşteri, telefon, hasta, aşı, vade, gecikme günü); klinik sahipleri bu listeyle arar.
5. Kural tek yerde: `VaccinationDueRule` (backend); uyarı ve görünürlük iki ayrı kapsamdır: `VaccinationOverdueScope.Recent` (uyarı, sayaç, rozet) ve `VaccinationOverdueScope.All` (görünürlük, veri).

**Sonuç.** Backend `fix/kolayvet-denetim` (`512c4700`, `61411ef0`); sözleşmeler BACKEND-CONTRACT-STANDARD (`overdueScope`), PET_OPEN_ITEMS, PET_TIMELINE, PORTAL, APPOINTMENT_CALENDAR, IMPORT §7.16. Frontend: gecikmiş listesinde kapsam filtresi, aktarma sonucunda liste indirme.
