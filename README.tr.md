# macOS Portfolio

[English](README.md) · **Türkçe**

macOS masaüstü görünümünde, tek dosyalık kişisel portfolyo sitesi. Kurulum, derleme ya da kütüphane gerektirmez: `index.html` dosyasını düzenleyip herhangi bir statik barındırmaya yüklemen yeterli.

![Önizleme](docs/screenshots/desktop.jpg)

## Özellikler

- **Masaüstü:** Sürüklenebilir simgeler, seçim kutusu, sağ tık menüleri, Dock ve menü çubuğu
- **Pencereler:** Taşınabilir, büyütülebilir (yeşil düğme ya da başlığa çift tıklama) pencereler
- **Finder:** Kenar çubuklu, geri/ileri gezinmeli Projeler, Hakkımda ve Oyunlar klasörleri
- **Widget'lar:** Profil, takvim, analog saat ve GitHub'daki son commit
- **Projeler:** Her proje için ayrı pencere, otomatik kayan görsel galerisi ve tüm projeleri listeleyen "Projelerim" penceresi
- **Terminal:** `help`, `ls`, `open <proje>`, `neofetch`, `sudo hire-me` gibi komutlar
- **Oyunlar:** Yılan, Zıpla (sonsuz koşu) ve XOX
- **Ayarlar:** Açık/koyu tema, 4 duvar kağıdı ve Türkçe/İngilizce dil seçimi
- **Sade görünüm:** Tek tıkla klasik, sade bir web sayfasına geçiş
- **Mobil:** Telefonda ana ekran ve klasör mantığıyla çalışır, tablet uyumludur

## Ekran görüntüleri

| | |
|---|---|
| ![Galerili proje penceresi](docs/screenshots/project.jpg) | ![Sistem Ayarları](docs/screenshots/settings.jpg) |
| Galerili proje penceresi | Sistem Ayarları |
| ![Oyunlar](docs/screenshots/games.jpg) | ![Terminal](docs/screenshots/terminal.jpg) |
| Oyunlar | Terminal |

<p align="center"><img src="docs/screenshots/mobile.jpg" alt="Telefonda" width="260"><br>Telefonda</p>

## Kendine uyarlama

Bütün içerik `index.html` içindeki iki ayar nesnesinden gelir. Başka bir yere dokunman gerekmez.

### `ME`: kişisel bilgiler

| Alan | Açıklama |
|---|---|
| `name`, `role` | Adın ve unvanın. Sayfa başlığında ve widget'larda görünür |
| `tagline` | Karşılama widget'ındaki tek cümlelik tanıtım |
| `about` | Terminaldeki `about` komutunun çıktısı |
| `location` | Profil widget'ında görünen konum |
| `chips` | Profil widget'ındaki ve `neofetch` çıktısındaki teknolojiler |
| `story` | Hakkımda penceresi: `headline`, `paragraphs` ve sade görünümdeki `titles` |
| `email` | E-posta penceresi ve iletişim bağlantıları |
| `handle` | Terminaldeki bilgisayar adı (`visitor@handle`) |
| `github` | GitHub kullanıcı adın. Son commit widget'ı ve repo listesi buradan çekilir |
| `linkedin` | LinkedIn profil adresin. Boş bırakırsan LinkedIn simgeleri gizlenir |
| `skills` | Hakkımda'daki yetkinlik tablosu: `["Başlık","Açıklama"]` satırları |
| `en` | Yukarıdaki alanların İngilizceleri. Ziyaretçi İngilizceyi seçince bunlar gösterilir |

### `PROJECTS`: projeler

```js
{
  id: "web",                          // benzersiz kısa ad (terminalde: open web)
  title: "Örnek Web Sitesi",
  meta: "Web sitesi · Yayında",       // başlığın üstündeki küçük yazı
  c: ["#34d399", "#047857"],          // simge renkleri (degrade)
  icon: "star",                       // I nesnesindeki simgelerden biri
  img: "img/ornek-site.svg",          // tek görsel (isteğe bağlı)
  shots: [["img/1.png", "Açıklama"]], // ya da kayan galeri (isteğe bağlı)
  desc: "Projenin açıklaması.",
  result: "<b>Yayında:</b> ornek.com",
  tags: ["React", "Node.js"],
  links: [["Kaynak kod", "https://github.com/..."]],
  en: { title: "...", desc: "..." }   // İngilizce karşılıklar (isteğe bağlı)
}
```

Hazır simgeler: `star`, `phone`, `cube`, `notch`, `game`, `db`, `monitor`, `flask`, `file`, `term`, `git`, `link`, `mail`, `list`.

Görsellerini `img` klasörüne koyup yollarını `img` ya da `shots` alanına yazman yeterli.

## Yayınlama (ücretsiz)

### GitHub Pages

1. Bu repoyu fork'la ya da "Use this template" ile kopyala.
2. `index.html` içindeki `ME` ve `PROJECTS` nesnelerini düzenle.
3. Repoda **Settings → Pages → Branch: `main`** seç ve kaydet.
4. Birkaç dakika sonra site `https://kullanici-adi.github.io/repo-adi/` adresinde açılır.

Kendi alan adını kullanmak için Pages ayarlarındaki **Custom domain** kısmına adresini yaz ve alan adı firmanın DNS paneline GitHub'ın verdiği kayıtları ekle.

### Diğer seçenekler

Site tamamen statik olduğu için Cloudflare Pages, Netlify ya da Vercel'e klasörü sürükleyip bırakarak da yayınlayabilirsin.

## Yerel olarak çalıştırma

Herhangi bir statik sunucu yeterli:

```bash
npx serve .
# ya da
python -m http.server 8000
```

## Lisans

[MIT](LICENSE). Dilediğin gibi kullanabilir, değiştirebilir ve dağıtabilirsin.
