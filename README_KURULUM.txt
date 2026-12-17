FABRİKA ELEKTRİK AMBARI - ANDROID PROJE KAYNAĞI
Sürüm: 0.1.0 (çevrimdışı ilk prototip)

BU PAKET APK DEĞİLDİR. Android Studio ile APK oluşturulabilen proje kaynaklarıdır.

MALZEME AKTARIMI
- Excel dosyasındaki 3.662 dolu malzeme kaydı uygulama içine gömülmüştür.
- 75 boş SON alanı başlangıç stoğu olarak 0 alınmıştır.
- SAP numarası, marka, malzeme, tipi, açıklamalar, SON, RAF, YER ve NOTLAR korunmuştur.
- İç uygulama kodu ELK-0001 biçiminde ayrı oluşturulmuştur; SAP numarasının yerine geçmez.
- SON alanındaki metin miktarları (ör. 3+1, 1 KUTU) metin olarak korunur. Bunlarda stok giriş/çıkışı öncesi sayım ile sayısal stok girilmelidir.

APK OLUŞTURMA
1. Android Studio'yu bilgisayara kurun.
2. Bu klasörü Android Studio ile Open seçeneğinden açın.
3. Gradle eşitlemesinin tamamlanmasını bekleyin.
4. Build > Build Bundle(s) / APK(s) > Build APK(s) seçin.
5. Oluşan APK, app/build/outputs/apk/debug/ klasöründe olur.
6. APK'yı Android telefona aktarın ve kurulum iznini vererek yükleyin.

MEVCUT ÖZELLİKLER
- İnternetsiz çalışan Android WebView kabuğu.
- 3.662 kayıtla malzeme arama/listeleme.
- Yeni malzeme ekleme.
- Stok girişi, çıkışı ve sayım düzeltme.
- Teslim alan, bölüm, makine no, iş emri no ve not alanları.
- Hareket geçmişi.
- Telefonda localStorage ile saklama ve yedek metni oluşturma.

ÖNEMLİ SINIRLAMALAR
- Bu kaynak proje derlenip gerçek telefonda test edilmiş APK değildir.
- Kamera ile barkod okutma, imza alma, PDF/Excel raporu, çok kullanıcılı senkronizasyon ve otomatik yedekleme bu ilk prototipte yoktur.
- Veriler uygulamanın WebView yerel depolamasında tutulur. Uygulama verisi temizlenirse kayıp olabilir; yedek alın.
- Fabrika ortamında gerçek stok kaydı için kullanmadan önce telefon üzerinde test edin ve yedek alın.
