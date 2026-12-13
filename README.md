# SmtFxFPS

Windows 10 / 11 için oyun performansı programı. Her oyuna ve programa kendi profilini verir; oyun açılınca ayarları
kendiliğinden uygular, kapanınca eski haline döndürür.

**[SmtFxFPS'i indir](https://github.com/sametpl44/SmtFxFPS/releases/latest/download/SmtFxFPS-Kurulum.exe)** (~35 MB)

## Neler yapar

- Oyun açıkken turbo güç planına geçer, arka plan programlarını geri plana alır.
- NVIDIA ekran kartlarında oyun başına 3D ayarlarını performansa göre yapar (Radeon ve Intel için tarif verir).
- Eksik Visual C++, DirectX, .NET, WebView2 ve XNA bileşenlerini oyun kapalıyken kendiliğinden Microsoft'tan indirip
  kurar (Genel bakış sayfasından kapatılabilir).
- "Optimize et" ile bilgisayarı tarar, performansı ve gecikmeyi etkileyen ayarları gösterir; hangisinin yapılacağını
  kullanıcı seçer.
- "Yazılım güncelleme" sekmesi kurulu programları listeler; "Tara"ya basınca eski kalanları gösterir, seçtiklerini
  üreticinin kendi sitesinden indirip kurar. Kendiliğinden tarama ya da güncelleme yapmaz.
- FPS, sıcaklık ve gecikmeyi ölçer; istersen ekranda gösterir.
- Yeni sürümleri oyun açık değilken kendiliğinden kurar.

Oyunların belleğine dokunmaz, oyuna kod eklemez, anti-cheat programlarına karışmaz. Yaptığı değişiklikleri günlüğe yazar;
kaldırınca geri alır.

## Ne kadar hızlandırır

Bilgisayara ve oyuna göre değişir; bazı bilgisayarlarda fark olmaz. Program söz vermez: oyun modundaki işlem hızını
kendisi ölçer ve gerçek sonucu gösterir.

## Kurulum

1. Yukarıdaki dosyayı indirip çalıştır. Yönetici izni ister.
2. Masaüstündeki SmtFxFPS kısayolundan paneli aç.
3. İlk açılışta çıkan ekranda programın neyi kendiliğinden yapacağını seç ve "Anladım, başla"ya bas.

Program dijital sertifikayla imzalı değil; bu yüzden Windows ilk açılışta "bilinmeyen yayıncı" uyarısı gösterebilir.
Dosyayı yalnızca bu sayfadan indir.

## Otomatik güncelleme

Program açılışta ve 6 saatte bir bu sayfada yeni sürüm olup olmadığına bakar. Her güncelleme paketi ayrıca geliştiricinin
anahtarıyla imzalanır; imzası tutmayan paket kurulmaz. Ayarlar > Güncelleme'den kapatabilirsin. Bilgisayarından veri
gönderilmez.

## İnternet ve gizlilik

Program yalnızca şunlar için internete çıkar: kendi yeni sürümü (bu sayfa), eksik Microsoft bileşenleri (Microsoft) ve
senin başlattığın yazılım taraması (Microsoft'un herkese açık paket kataloğu ve program üreticilerinin siteleri).
Bilgisayarından hiçbir bilgi gönderilmez; hesap, kayıt ya da reklam yoktur.

## Sorun bildirme

Paneldeki "Sorun bildir" düğmesi, kişisel bilgilerden arındırılmış bir tanı metni hazırlar. Metni gözden geçirip
[sorun sayfasına](https://github.com/sametpl44/SmtFxFPS/issues/new) kendin yapıştırırsın; hiçbir şey kendiliğinden
gönderilmez.

## Kaldırma

Windows Ayarlar > Uygulamalar > SmtFxFPS > Kaldır.

Coded by **ShinTouZii**
