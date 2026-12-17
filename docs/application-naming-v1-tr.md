# Ro-ASD Uygulama Adlandırma v1

Durum: ACTIVE
Tarih: 2026-12-17

Uygulama adı kullanıcı için önemlidir. Bir sistemde her şeyin başına "Ro"
koymak kalabalık durur ve kullanıcı uygulamayı işlevine göre arar. Bu yüzden
Ro uygulamalarının **kullanıcıya görünen adı** "Ro" takısı taşımaz; sistem
diline göre işlevsel bir ad gösterilir. Ro markası sistem kimliğinde (açılış,
giriş ekranı, "Hakkında" pencereleri) kalır.

Kapsam şimdilik yalnız uygulamalardır.

## 1. Ne değişir

Kullanıcının gördüğü ad:

- uygulama başlatıcısı ve arama,
- görev çubuğu ve pencere başlığı,
- bildirimlerdeki uygulama adı,
- Uygulama Mağazası'ndaki listeleme (AppStream `name`).

Ad sistem diline göre gelir: `.desktop` dosyasında `Name=` İngilizce,
`Name[tr]=` Türkçe; uygulama içi pencere başlığı da aynı çeviriyi kullanır.
Diğer diller eklendikçe `Name[xx]=` ile gelir; eksik dilde İngilizce görünür.

## 2. Ne değişmez

Repository adı, RPM paket adı, komut adı, uygulama kimliği
(`.desktop` dosya adı, AppStream id, D-Bus adı), ayar ve veri yolları.
Bunlar değişirse güncellemeler ve kullanıcı ayarları bozulur.

Eski marka adı `.desktop` `Keywords=` alanında kalır; "ro store" yazan
kullanıcı uygulamayı yine bulur.

## 3. Ad tablosu

| Repository | Türkçe | İngilizce | Not |
|---|---|---|---|
| Ro-Store | Uygulama Mağazası | Software Store | "App Store" Apple markasıdır, kullanılmaz |
| ro-Control | Donanım Merkezi | Hardware Center | donanım izleme, sürücü, fan ve güç |
| Ro-Gallery | Galeri | Gallery | |
| ro-ScreenShot | Ekran Görüntüsü | Screenshot | |
| Ro-Music | Müzik | Music | |
| Ro-MediaWriter | Medya Yazıcı | Media Writer | |
| Ro-Printer | Yazıcılar | Printers | |
| Ro-Terminal | Uçbirim | Terminal | |
| Ro-KDE-Dolphin | Dosyalar | Files | |
| ro-Assist | Hoş Geldiniz | Welcome | |
| ro-Installer | Ro-ASD'yi Kur | Install Ro-ASD | sistemin kendisini kurar; marka kalır |

## 4. Yeni uygulama

Yeni bir Ro uygulaması önce bu tabloya Türkçe ve İngilizce adıyla eklenir.
Ad kısa, işlevsel ve başka bir ürünün markası olmayan bir ad olmalıdır.
