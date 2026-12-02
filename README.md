# Bildirim Arşivi (Android)

Android Studio ile açılabilen başlangıç uygulaması. Yeni bildirimleri, kullanıcı Android ayarlarından bildirim erişimini verdikten sonra yerel SQLite veritabanına kaydeder. Son bildirimleri gösterir, JSON, PDF veya Excel çalışma kitabı (`.xlsx`) olarak dışa aktarır, kayıtları temizler ve e-posta uygulamasıyla paylaşır. Uygulama için özel zil ikonu da eklendi.

## Açma

Projeyi Android Studio'da açıp Gradle eşitlemesinin tamamlanmasını bekleyin. Uygulamayı telefona yükleyin, **Bildirim erişimini aç** düğmesine basıp uygulamaya izin verin.

## Kapsam ve sınırlar

- Android'in bildirim dinleyicisine sunduğu başlık ve metin saklanır. Kaynak uygulama veya işletim sistemi içeriği gizlediyse gizli metin elde edilmez; bu uygulama kilit ekranı gizlilik ayarlarını aşmaz.
- Bildirim erişimi güçlü bir izindir. Kullanıcı izni istediği zaman Android ayarlarından kapatabilir.
- Veriler şu an uygulamanın yerel SQLite veritabanındadır; yedekleme kapalıdır. Veritabanı düz metin içerir ve bu ilk iskelette şifreleme yoktur.
- E-posta paylaşımı kullanıcı tarafından başlatılır. Periyodik otomatik gönderim, güvenli kimlik doğrulama/SMTP veya bir e-posta sağlayıcı entegrasyonu gerektirir ve bu başlangıç sürümünde etkin değildir.
- Bu bir Android uygulamasıdır; iOS üçüncü taraf uygulamaların bildirim içeriğine bu şekilde genel erişim vermez.
