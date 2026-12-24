# Sercan Oto

**Sercan Oto için geliştirdiğim web tabanlı araç ve servis takip sistemi.**

![Sercan Oto kayıt ekranı, plaka ve şasi araması ile son servis kayıtları](gorseller/01-arac-sorgulama.png)

## Benden ne istendi?

Sercan Oto, servise gelen araçların kaydını tutabileceği, plaka veya şasi numarasıyla önceki işlemleri bulabileceği bir sisteme ihtiyaç duyuyordu.

## Ne geliştirdim?

- Plaka ve şasiyle arama, araç kartı ve servis geçmişi ekranlarını geliştirdim. Plaka değiştiğinde geçmişi şasi numarası üzerinden aynı araca bağlı tuttum.
- Servis kayıtlarına tarih ve durum filtreleri ekledim. İşletmenin servis formunu, kayıt bilgilerinden otomatik doldurulan PDF çıktısına uyarladım.
- Yerel SQLite veritabanı için tarihli USB yedekleme ve uygulama içinden geri yükleme akışını geliştirdim.

![Örnek aracın şasi numarası, araç kartı ve bağlı servis geçmişi](gorseller/02-servis-gecmisi.png)

## Ne teslim ettim?

Windows’ta başlatıcıyla açılan taşınabilir bir uygulama paketi ve kısa kullanım kılavuzu teslim ettim. Paket, işletmenin araç ve servis kayıtlarını kendi bilgisayarında tutmasına, servis raporu almasına ve kayıtları USB belleğe yedeklemesine imkân veriyor.

![Uygulamanın ürettiği örnek servis raporu](gorseller/03-ornek-servis-belgesi.png)

*Ekranlar ve servis raporu kurgusal araç, müşteri ve işlem kayıtlarıyla hazırlanmıştır.*

**Geliştirici:** Mertcan Özcan
