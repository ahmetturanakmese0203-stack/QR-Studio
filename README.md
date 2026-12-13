# QR Studio – GitHub Pages ile yayınlama

Bu klasör çevrimdışı çalışan, telefona kurulabilen (PWA) QR Studio uygulamasıdır.
Tüm dosyalar (kütüphaneler, yazı tipi, simgeler) paketin içindedir, internetten bir şey yüklenmez.

## GitHub'a koyma
1. github.com'da hesabına gir (yoksa ücretsiz hesap aç).
2. Sağ üstte "+" > "New repository". Adına `qr-studio` yaz, "Public" seç, "Create repository" de.
3. Açılan sayfada "uploading an existing file" bağlantısına tıkla.
4. Bu klasörün İÇİNDEKİ her şeyi (index.html, sw.js, manifest.webmanifest, libs, fonts, icons klasörleri) sürükleyip bırak. Klasörün kendisini değil, içindekileri yükle. index.html deponun en üst seviyesinde olmalı.
5. Alttaki "Commit changes" düğmesine bas.
6. Depoda "Settings" > "Pages" bölümüne git. "Branch" kutusundan `main` ve `/ (root)` seç, "Save" de.
7. 1-2 dakika bekle. Aynı sayfada adresin görünür: https://KULLANICIADIN.github.io/qr-studio/

## Telefona kurma (Android)
1. Telefonda Chrome ile adresi aç.
2. Menü (üç nokta) > "Ana ekrana ekle" veya "Uygulamayı yükle".
3. Bir kez internetle açtıktan sonra uygulama internetsiz de çalışır.

## APK'ya çevirme (isteğe bağlı)
1. pwabuilder.com'u aç, GitHub Pages adresini yaz, "Start" de.
2. "Package for stores" > "Android" > "Generate package".
3. İndirilen ZIP'in içinde .apk dosyası bulunur.

## Güncelleme
Dosyayı GitHub'da değiştirdiğinde, yeni sürümün görünmesi için uygulamayı iki kez kapatıp aç.
Büyük bir değişiklik yaptığında sw.js içindeki `qr-studio-v1` adını `qr-studio-v2` yap.
