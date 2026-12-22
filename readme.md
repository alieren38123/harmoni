<p id="english" align="right"><b>English</b> &nbsp; <a href="#turkce"><kbd>&nbsp;Türkçe ↓&nbsp;</kbd></a></p>

# HARMONI (personal fork)

HARMONI is a Python app that takes the songs in a Spotify playlist, looks each one up on YouTube and downloads it with **yt-dlp**. It has a desktop interface and a command-line version.

> This is a personal fork of [Ssenseii/harmoni](https://github.com/Ssenseii/harmoni). The app was written by Ssenseii and the project's contributors. For the current version and ready-made downloads, go to the original project.

![Python](https://img.shields.io/badge/Python-3.11%2B-30363d?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows_%C2%B7_macOS_%C2%B7_Linux-30363d?style=flat-square)
[![License](https://img.shields.io/badge/license-MIT-30363d?style=flat-square)](LICENSE)

<img src="images/gui_demo.webp" alt="A playlist CSV is dropped on the home screen, its tracks fill the queue and download one by one" width="100%">

## What is different here

`main` is the original project as it stood at version 1.2.0 on 30 July 2026, with this README and new screenshots on top.

My own work is on the [`feature/download-controls`](../../tree/feature/download-controls) branch, an experiment with the Downloads screen of the desktop app. Two sliders set how many tracks download at the same time (1 to 8) and a speed limit for all of them together, and every track shows its own progress, speed and remaining time as it downloads. A failed download is retried automatically, with a longer wait before each new attempt. Whatever still fails at the end of the queue is listed in `inmeyen_sarkilar.txt`, next to the music. Tracks that are already in the folder are skipped.

<img src="images/gui_download_controls.png" alt="The Downloads screen on the branch, with sliders for the speed limit and parallel downloads, and three tracks downloading with their speed and remaining time" width="100%">

The branch is experimental. I sent the change to the original project as a pull request; the review asked for fixes, and it was closed in November 2026 without being merged. There is one known problem: cancelling a download can freeze the app.

## The app itself

The easiest way to bring a playlist in is [Exportify](https://exportify.net). You export the playlist there as a CSV file and the app imports it, with no Spotify API setup. You can also connect your Spotify account, and then the app reads your playlists and liked songs from there.

For each track the app searches YouTube for the artist and song name, downloads the first result and writes the track information into the MP3 file. You don't need a playlist for that: you can type the artist and song yourself. Downloading directly from a YouTube link is possible too, but only in the command-line version. The app can also find duplicates and tidy up the library.

<table>
  <tr>
    <td width="50%"><img src="images/gui_downloads.png" alt="Downloads screen"></td>
    <td width="50%"><img src="images/gui_youtube.png" alt="YouTube search screen"></td>
  </tr>
  <tr>
    <td align="center">Downloads</td>
    <td align="center">YouTube search</td>
  </tr>
</table>

## Running it from source

You need Python 3.11 or newer and ffmpeg.

```bash
git clone https://github.com/alieren38123/harmoni.git
cd harmoni
pip install -r requirements.txt
python gui_main.py
```

The command-line version needs a `config.json` file. The desktop app creates it on first launch, so if you have not opened the desktop app yet, copy the example file first:

```bash
cp config.json.example config.json
python main.py
```

To try the download controls, switch to the branch before you start the app:

```bash
git switch feature/download-controls
```

## Guides

The original project's guides: [installation](docs/guides/installation.md) · [desktop app](docs/guides/gui.md) · [command line](docs/guides/cli.md) · [Spotify setup](docs/guides/spotify-setup.md) · [settings](docs/guides/configuration.md) · [Docker](docs/guides/docker.md)

## License and use

[MIT](LICENSE), Copyright (c) 2025 Ssenseii.

The app is for personal use only. Respect copyright and the terms of the services you use.

<br>

---

<p id="turkce" align="right"><a href="#english"><kbd>&nbsp;English ↑&nbsp;</kbd></a> &nbsp; <b>Türkçe</b></p>

# HARMONI (kişisel fork)

HARMONI, Spotify listendeki şarkıları tek tek YouTube'da arayıp **yt-dlp** ile indiren bir Python uygulaması. Masaüstü arayüzü de var, komut satırı sürümü de.

> Bu depo, [Ssenseii/harmoni](https://github.com/Ssenseii/harmoni) projesinin kişisel bir fork'u. Uygulamayı Ssenseii ve projeye katkıda bulunanlar yazdı. Güncel sürüm ve hazır indirmeler için asıl projeye git.

![Python](https://img.shields.io/badge/Python-3.11%2B-30363d?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows_%C2%B7_macOS_%C2%B7_Linux-30363d?style=flat-square)
[![Lisans](https://img.shields.io/badge/lisans-MIT-30363d?style=flat-square)](LICENSE)

<img src="images/gui_demo.webp" alt="Liste CSV'si ana ekrana bırakılıyor, parçalar kuyruğa girip sırayla iniyor" width="100%">

## Bu fork'un farkı

`main` dalı, asıl projenin 30 Temmuz 2026'daki 1.2.0 hâli. Üstüne bu README'yi ve yeni ekran görüntülerini ekledim.

Benim yazdığım kısım [`feature/download-controls`](../../tree/feature/download-controls) dalında: masaüstü uygulamasının indirme ekranı için bir deneme. Ekrana iki kaydırıcı geliyor; biri aynı anda kaç parçanın ineceğini (1 ile 8 arası) belirliyor, öteki hepsinin toplam hızına sınır koyuyor. Her parçanın ilerlemesi, hızı ve kalan süresi inerken kendi satırında görünüyor. Uygulama inmeyen parçayı kendiliğinden yeniden deniyor ve her seferinde daha uzun bekliyor. Kuyruk bittiğinde hâlâ inmemiş olanları, müziklerin yanındaki `inmeyen_sarkilar.txt` dosyasına yazıyor. Klasörde zaten duran parçaları ise atlıyor.

<img src="images/gui_download_controls.png" alt="Daldaki indirme ekranı: hız sınırı ve paralel indirme kaydırıcıları, hızı ve kalan süresi görünen üç indirme" width="100%">

Dal deneysel bir çalışma. Değişikliği asıl projeye PR olarak gönderdim; incelemede düzeltme istendi ve PR, Kasım 2026'da birleştirilmeden kapandı. Bilinen bir sorunu var: indirmeyi iptal edince uygulama donabiliyor.

## Uygulamanın kendisi

Listeni uygulamaya vermenin en kolay yolu [Exportify](https://exportify.net): oradan CSV dosyası olarak indiriyorsun, uygulama da o dosyayı içe aktarıyor. Spotify API kurulumu gerekmiyor. İstersen Spotify hesabını da bağlayabilirsin, o zaman uygulama listelerini ve beğendiğin şarkıları doğrudan oradan alıyor.

Uygulama her parça için sanatçı ve şarkı adını YouTube'da arıyor, çıkan ilk sonucu indiriyor ve şarkı bilgilerini MP3 dosyasına yazıyor. Bunun için liste şart değil, sanatçıyı ve şarkıyı kendin de yazabilirsin. Doğrudan YouTube bağlantısından indirme yalnız komut satırı sürümünde çalışıyor. Kütüphanedeki kopyaları bulup dosyaları düzenleyen araçlar da var.

<table>
  <tr>
    <td width="50%"><img src="images/gui_downloads.png" alt="İndirmeler ekranı"></td>
    <td width="50%"><img src="images/gui_youtube.png" alt="YouTube arama ekranı"></td>
  </tr>
  <tr>
    <td align="center">İndirmeler</td>
    <td align="center">YouTube arama</td>
  </tr>
</table>

## Kaynaktan çalıştırma

Python 3.11 veya daha yenisi ile ffmpeg gerekiyor.

```bash
git clone https://github.com/alieren38123/harmoni.git
cd harmoni
pip install -r requirements.txt
python gui_main.py
```

Komut satırı sürümü `config.json` dosyasını istiyor. Masaüstü uygulaması bu dosyayı ilk açılışta kendisi oluşturuyor; onu henüz açmadıysan önce örnek dosyayı kopyala:

```bash
cp config.json.example config.json
python main.py
```

İndirme kontrollerini denemek istersen uygulamayı başlatmadan önce dala geç:

```bash
git switch feature/download-controls
```

## Kılavuzlar

Asıl projenin kılavuzları İngilizce: [kurulum](docs/guides/installation.md) · [masaüstü uygulaması](docs/guides/gui.md) · [komut satırı](docs/guides/cli.md) · [Spotify kurulumu](docs/guides/spotify-setup.md) · [ayarlar](docs/guides/configuration.md) · [Docker](docs/guides/docker.md)

## Lisans ve kullanım

[MIT](LICENSE), telif hakkı (c) 2025 Ssenseii.

Uygulama yalnız kişisel kullanım için. Telif haklarına ve kullandığın servislerin koşullarına uy.
