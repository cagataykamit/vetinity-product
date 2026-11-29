# 2026-11-29 — Süreç denetimi düzeltmeleri ve paketler sayfası

**Canlıda:** API `d326ecdc` (main-be), panel ve tanıtım `d3159aaa` (main-fe, `main-6763E7F7.js`). Migration yok. Portal ve klinik sitesi değişmedi.

## Ne değişti

- **Süreç denetimi (2026-11-29) P1'leri:** Boş saat listesi kayıtla aynı çakışma kuralını kullanır (hekimsiz randevu); yatışa bağlı vital taburcu saatinden sonra girilse de görünür; randevusuz geliş hastanın bugünkü randevusuna bağlanır ve "Gelmedi" kalkar; ortak tarih alanında üst sınır kaydetme anına göre.
- **Karar gerektirmeyen P2/P3'ler:** Olağan dışı vitalde açık onay; zorunlu tarihlerde "şimdi" önerisi ve hata alanın altında; muayeneden aşıda varsayılan "Uygulandı" ve sonraki doz önerisi; taburcu ve gelişi tamamlamada açık borç uyarısı; içe aktarmada geri alma saati yerel ve sonuç ekranında Geri al; "süzgeç" → "filtre"; kayıt defterindeki hukuki ibare kaldırıldı ve diğer metin düzeltmeleri.
- **Paketler:** Yıllık ödemede "2 ay hediye" (10 ay ücreti) tek yerde; fiyatın yanında "+ KDV" tek satırda (kayıt sayfasında da); "Size özel çözümler" kitle sayısı katalogdan; geçiş desteği tüm paketlerde ücretsiz.

## Testler

- Backend: Domain 1421, Application 4784, Integration 2283 (4 atlandı); hepsi geçti.
- Panel: 502 dosya / 4046 test; `vetinity-web` derlemesi başarılı.

## Doğrulama

- API açıldı, ilk dakikada hata kaydı yok. Panel `main-*.js` ve `ngsw.json` yerel derlemeyle aynı; `/panel/today`, www, `/paketler`, giriş 200.
- Geri alma: `api-eski`, `web-eski`.

## Açık

- Denetimin ürün kararı isteyen 16 bulgusu iki oturumda yapılıyor (`feature/denetim-a`, `feature/denetim-b`).
- Paketler sayfası canlıda tarayıcıda gözle denenmedi (yerel ekran görüntüleriyle onaylandı).
