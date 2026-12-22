<p align="center">
  <img src="icon.png" width="112" alt="Satchel">
</p>

<h1 align="center">Satchel</h1>

<p align="center">
  Zayıf bilgisayarlar için hafif, hızlı ve ücretsiz Minecraft başlatıcısı.<br>
  <b>Tek tıkla kur, tek tıkla oyna.</b>
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ En son sürümü indir (Windows)</b></a>
</p>

---

## Satchel nedir?

Satchel, Minecraft'ı **az RAM ve zayıf ekran kartıyla bile akıcı** oynatmak için yazılmış bir başlatıcıdır. Yerel bir masaüstü uygulamasıdır (Tauri + Rust), tarayıcı motoru taşımaz; bu yüzden kendisi de hafiftir. Tamamen **ücretsizdir**.

> Bu depo yalnızca **kurulum dosyalarını (Releases)** ve bu tanıtımı içerir. Kaynak kodu kapalıdır.

## Kurulum

1. [Releases](../../releases/latest) sayfasından `Satchel_x.y.z_x64-setup.exe` dosyasını indir.
2. Çalıştır ve kurulum sihirbazını izle.
3. Satchel'i aç, hesabını seç ve **OYNA**'ya bas.

**Gereksinimler:** Windows 10 / 11 (64 bit). Java'yı sen kurmazsın; Satchel gereken sürümü kendisi indirir.

Satchel yeni sürüm çıkınca kendini günceller.

## Neler yapar?

### Performans
- **FPS Boost ön ayarları:** Patates PC, Dengeli ve Kalite. Bilgisayarın RAM ve işlemcisine göre önerilen ayarı kendisi seçer.
- **FPS modlarını otomatik kurar** (Sodium, Lithium, FerriteCore gibi); aynı mod zaten kuruluysa ikinci kez eklemez.
- **Satchel Lite (isteğe bağlı):** Oyun açıkken kullanılan gerçek RAM'i düşürmek için küçük yığın ve hafif Java ayarları kullanır. Çok modlu paketlerde ara sıra takılma yapabilir; sorun olursa kapat.
- **0-RAM modu:** Oyun açılınca Satchel kapanır, arkada bellek tutmaz.
- Boş bellek azsa oyuna ayrılan RAM'i kendiliğinden sınırlar, böylece "yetersiz bellek" çökmeleri azalır.

### Oyun ve modlar
- Vanilla, **Fabric, Forge ve NeoForge** desteği.
- **Modrinth ve CurseForge** üzerinden mod, doku paketi ve shader arama/kurma. Mod listesi kart görünümünde, filtre ve aramalı.
- **Sunucuya özel mod profilleri:** Her sunucu için ayrı mod seti; sunucuya girerken doğru profil seçilir.
- Mod paketi içe/dışa aktarma ve mod güncelleme denetimi.
- Shader (Iris/Oculus) tek tıkla kurulum.

### Sosyal
- **Arkadaşlar:** Satchel kullanan arkadaşlarını gör, sunucularına bağlan, davet gönder. Oyun içinde ESC menüsünden de erişilir.
- **Skin ve pelerin düzenleyici:** Hazır skin/pelerinler, kendi dosyanı yükleme ve diğer Satchel oyuncularına gösterme.
- **LAN'da oyna (UPnP):** Tek tıkla dünyanı arkadaşlarına aç.

### Güvenlik ve bakım
- **Çökme analizi:** Oyun çökünce nedeni sade bir dille anlatır ve mümkünse tek tıkla düzeltme önerir (RAM artırma, sorunlu modu kapatma gibi).
- **Dünya yedekleme** ve oynama süresi takibi.
- Ayarları dışa/içe aktarma, gizlilik anahtarları, hata bildirim kutusu.
- **Microsoft** ve çevrimdışı hesap desteği.

## Sık sorulanlar

**Ücretli mi?** Hayır. Satchel ücretsizdir.

**Verilerim nerede duruyor?** Oyun ve ayar dosyaları bilgisayarında, `%APPDATA%\.yorkoz` klasöründe tutulur. Paylaşım ve bağlantı özelliklerini ayarlardan kendin açıp kapatırsın.

**Windows "tanınmayan uygulama" uyarısı veriyor.** Kurulum dosyası henüz kod imzalı değil; **Daha fazla bilgi → Yine de çalıştır** ile devam edebilirsin.

**Sorun yaşıyorum.** Satchel içindeki hata bildirim kutusunu kullan ya da bu depoda bir *Issue* aç.

---

<p align="center">
  <sub>Developed by <a href="(https://yorkoz.com.tr/)"><b>Yorkoz Dev Team</b></a> · Satchel, Mojang veya Microsoft ile bağlantılı değildir.</sub>
</p>
