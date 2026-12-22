<p id="english" align="right"><b>English</b> &nbsp; <a href="#turkce"><kbd>&nbsp;Türkçe ↓&nbsp;</kbd></a></p>

# HARMONI (personal fork)

A Python app that downloads music from Spotify playlists and YouTube with **yt-dlp**. It has a desktop interface and a command line.

> This repository is a fork of [Ssenseii/harmoni](https://github.com/Ssenseii/harmoni). The app is the work of Ssenseii and its contributors. For the current version and ready-made downloads, use the original project.

![Python](https://img.shields.io/badge/Python-3.11%2B-30363d?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows_%C2%B7_macOS_%C2%B7_Linux-30363d?style=flat-square)
[![License](https://img.shields.io/badge/license-MIT-30363d?style=flat-square)](LICENSE)

<img src="images/gui_demo.webp" alt="A playlist CSV is dropped on the home screen, its tracks fill the queue and download one by one" width="100%">

## What is in this fork

| Branch | Contents |
|---|---|
| `main` | The original project at 1.2.0, as of 30 July 2026, plus this README and new screenshots |
| [`feature/download-controls`](../../tree/feature/download-controls) | My experiment with download controls for the desktop app |

The branch adds:

- 1 to 8 parallel downloads with a shared speed limit
- Live progress, speed and remaining time for each track
- Automatic retries with growing wait times
- Skipping tracks that are already in the folder
- A text file listing the tracks in the queue that failed to download

<img src="images/gui_download_controls.png" alt="Downloads screen in the branch: speed limit and parallel download sliders, three tracks downloading with speed and remaining time" width="100%">

**Status:** experimental. The change was proposed to the original project, the review asked for fixes, and it was closed in November 2026 without being merged. Known problem: cancelling a download can freeze the app.

## What the app does

- Imports Spotify playlists from an [Exportify](https://exportify.net) CSV file, with no API setup
- Optionally connects to your Spotify account for playlists and liked songs
- Searches YouTube for the artist and song, then downloads the first result
- Downloads directly from a YouTube link, only in the command line version
- Writes track information into MP3 files
- Finds duplicates and tidies the library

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

## Run from source

Requires Python 3.11 or newer and ffmpeg.

```bash
git clone https://github.com/alieren38123/harmoni.git
cd harmoni
pip install -r requirements.txt
python gui_main.py
```

The command line version needs a `config.json` file. The desktop app creates it on first launch. If you have not opened the desktop app yet, copy the example file first:

```bash
cp config.json.example config.json
python main.py
```

To try the download controls, switch to the branch first:

```bash
git switch feature/download-controls
```

## Documentation

Guides from the original project: [installation](docs/guides/installation.md) · [desktop app](docs/guides/gui.md) · [command line](docs/guides/cli.md) · [Spotify setup](docs/guides/spotify-setup.md) · [settings](docs/guides/configuration.md) · [Docker](docs/guides/docker.md)

## License and use

[MIT](LICENSE), Copyright (c) 2025 Ssenseii.

For personal use only. Respect copyright and the terms of the services you use.

<br>

---

<p id="turkce" align="right"><a href="#english"><kbd>&nbsp;English ↑&nbsp;</kbd></a> &nbsp; <b>Türkçe</b></p>

# HARMONI (kişisel fork)

Spotify listelerindeki ve YouTube'daki müzikleri **yt-dlp** ile indiren, masaüstü arayüzü ve komut satırı olan Python uygulaması.

> Bu depo, [Ssenseii/harmoni](https://github.com/Ssenseii/harmoni) projesinin bir fork'udur. Uygulama Ssenseii ve katkıda bulunanlara aittir. Güncel sürüm ve hazır indirmeler için asıl projeyi kullan.

![Python](https://img.shields.io/badge/Python-3.11%2B-30363d?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows_%C2%B7_macOS_%C2%B7_Linux-30363d?style=flat-square)
[![Lisans](https://img.shields.io/badge/lisans-MIT-30363d?style=flat-square)](LICENSE)

<img src="images/gui_demo.webp" alt="Ana ekrana bırakılan liste CSV'sindeki parçalar kuyruğa ekleniyor ve sırayla iniyor" width="100%">

## Bu fork'ta ne var?

| Dal | İçerik |
|---|---|
| `main` | Asıl projenin 30 Temmuz 2026'daki 1.2.0 hâli, bu README ve yeni ekran görüntüleri |
| [`feature/download-controls`](../../tree/feature/download-controls) | Masaüstü arayüzü için indirme kontrolleri denemem |

Dalda eklenenler:

- 1-8 paralel indirme ve ortak hız sınırı
- Her parça için canlı ilerleme, hız ve kalan süre
- Bekleme süresi artan otomatik yeniden deneme
- Klasörde zaten olan parçaları atlama
- Kuyrukta inmeyen parçaları listeleyen bir metin dosyası

<img src="images/gui_download_controls.png" alt="Daldaki indirme ekranı: hız sınırı ve paralel indirme kaydırıcıları, hızı ve kalan süresi görünen üç indirme" width="100%">

**Durum:** deneysel. Değişiklik asıl projeye önerildi, incelemede düzeltme istendi ve Kasım 2026'da birleştirilmeden kapandı. Bilinen sorun: indirmeyi iptal etmek uygulamayı dondurabilir.

## Uygulama ne yapar?

- [Exportify](https://exportify.net) CSV dosyasından Spotify listelerini içe aktarır, API kurulumu gerekmez
- İstersen Spotify hesabına bağlanıp listelerini ve beğendiğin şarkıları alır
- Sanatçı ve şarkı adını YouTube'da arar, ilk sonucu indirir
- Doğrudan YouTube bağlantısından indirir (yalnız komut satırı sürümünde)
- MP3 dosyalarına şarkı bilgilerini yazar
- Kütüphanedeki kopyaları bulur ve düzenler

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

Python 3.11 veya daha yenisi ve ffmpeg gerekir.

```bash
git clone https://github.com/alieren38123/harmoni.git
cd harmoni
pip install -r requirements.txt
python gui_main.py
```

Komut satırı sürümü `config.json` dosyasını ister. Masaüstü uygulaması bu dosyayı ilk açılışta oluşturur. Onu henüz açmadıysan önce örnek dosyayı kopyala:

```bash
cp config.json.example config.json
python main.py
```

İndirme kontrollerini denemek için önce dala geç:

```bash
git switch feature/download-controls
```

## Belgeler

Asıl projenin kılavuzları İngilizcedir: [kurulum](docs/guides/installation.md) · [masaüstü uygulaması](docs/guides/gui.md) · [komut satırı](docs/guides/cli.md) · [Spotify kurulumu](docs/guides/spotify-setup.md) · [ayarlar](docs/guides/configuration.md) · [Docker](docs/guides/docker.md)

## Lisans ve kullanım

[MIT](LICENSE), telif hakkı (c) 2025 Ssenseii.

Yalnız kişisel kullanım içindir. Telif haklarına ve kullandığın servislerin koşullarına uy.
