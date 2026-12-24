# Sercan Oto

**Sercan Oto için geliştirdiğim web tabanlı araç ve servis takip sistemi.**

![Sercan Oto kayıt ekranı, plaka ve şasi araması ile son servis kayıtları](gorseller/01-arac-sorgulama.png)

## Benden ne istendi?

Sercan Oto, servise gelen araçların kaydını tutabileceği, plaka veya şasi numarasıyla önceki işlemleri bulabileceği bir sisteme ihtiyaç duyuyordu.

## Ne geliştirdim?

### Araç ve servis kayıtları

- Plaka ve şasiyle arama, araç kartı ve servis geçmişi ekranlarını geliştirdim. Plaka değiştiğinde geçmişi şasi numarası üzerinden aynı araca bağlı tuttum.
- Servis kayıtlarına tarih ve durum filtreleri ekledim.
- Yerel SQLite veritabanı için tarihli USB yedekleme ve uygulama içinden geri yükleme akışını geliştirdim.

![Örnek aracın şasi numarası, araç kartı ve bağlı servis geçmişi](gorseller/02-servis-gecmisi.png)

### Arayüz ve görsel tasarım

- Sercan Oto’ya özel bir açılış animasyonu ve giriş ekranı tasarladım.
- Kullanıcının tek tuşla gece ve gündüz modu arasında geçiş yapmasını sağladım.
- Araç kartında, kayıt listesinde ve raporda plakaların kolay ayırt edilmesi için özel bir plaka görünümü tasarladım.
- Servis raporunun PDF şablonu için bir grafik tasarımcıyla iş birliği yaptım. Araç, müşteri ve işlem bilgilerinin bu şablona otomatik yerleşmesini geliştirdim.

![Sercan Oto açılış animasyonundan bir kare](gorseller/04-ozel-giris-ekrani.png)

| Gece modu | Gündüz modu |
| --- | --- |
| ![Servis geçmişi gece modunda](gorseller/05-gece-modu.png) | ![Aynı servis geçmişi gündüz modunda](gorseller/06-gunduz-modu.png) |

![Araç kartında kullanılan özel plaka görünümü](gorseller/07-ozel-plaka.png)

### PIN, otomatik biçimlendirme ve sesle yazma

- Uygulamaya dört haneli PIN ile giriş ve PIN değiştirme akışı ekledim.
- Plaka, ad, soyad ve telefon numarası girişlerini otomatik biçimlendirdim. Böylece farklı şekillerde yazılan bilgiler kayıt ve arama ekranlarında tutarlı görünüyor.
- Müşteri şikâyeti ve yapılan işlemler alanlarına Türkçe **Sesle Yaz** özelliği ekledim. Kullanıcı bu alanları konuşarak doldurabiliyor.

## Ne teslim ettim?

Windows’ta başlatıcıyla açılan taşınabilir bir uygulama paketi ve kısa kullanım kılavuzu teslim ettim. Paket, işletmenin araç ve servis kayıtlarını kendi bilgisayarında tutmasına, servis raporu almasına ve kayıtları USB belleğe yedeklemesine imkân veriyor.

![Uygulamanın ürettiği örnek servis raporu](gorseller/03-ornek-servis-belgesi.png)

*Ekranlar ve servis raporu kurgusal araç, müşteri ve işlem kayıtlarıyla hazırlanmıştır.*

**Geliştirici:** Mertcan Özcan
