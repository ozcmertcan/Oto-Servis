# Sercan Oto

**Sercan Oto için geliştirdiğim araç ve servis takip uygulaması.**

![Sercan Oto kayıt ekranı, plaka ve şasi araması ile son servis kayıtları](gorseller/01-arac-sorgulama.png)

## Benden ne istendi?

Sercan Oto, servise gelen araçları kaydedebileceği, plaka veya şasi numarasıyla önceki işlemleri bulabileceği bir uygulamaya ihtiyaç duyuyordu. İşletmenin kullandığı servis formunun PDF olarak hazırlanabilmesi ve kayıtların USB belleğe yedeklenebilmesi de istenen işin parçasıydı.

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
