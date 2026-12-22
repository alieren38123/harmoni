# HARMONI (kişisel fork)

[English](readme.md) · **Türkçe**

Spotify listelerindeki ve YouTube bağlantılarındaki müzikleri **yt-dlp** ile indiren, masaüstü arayüzü ve komut satırı olan Python uygulaması.

> Bu depo, [Ssenseii/harmoni](https://github.com/Ssenseii/harmoni) projesinin bir fork'udur. Uygulama Ssenseii ve katkıda bulunanlara aittir. Güncel sürüm ve hazır indirmeler için asıl projeyi kullan.

![Python](https://img.shields.io/badge/Python-3.9%2B-30363d?style=flat-square)
![Platform](https://img.shields.io/badge/platform-Windows_%C2%B7_macOS_%C2%B7_Linux-30363d?style=flat-square)
[![Lisans](https://img.shields.io/badge/lisans-MIT-30363d?style=flat-square)](LICENSE)

<img src="images/gui_main.png" alt="HARMONI ana ekranı" width="100%">

## Bu fork'ta ne var?

| Dal | İçerik |
|---|---|
| `main` | Asıl projenin 30 Temmuz 2026'daki 1.2.0 hali ve bu README |
| [`feature/download-controls`](../../tree/feature/download-controls) | Masaüstü arayüzü için indirme kontrolleri denemem |

Dalda eklenenler:

- 1-8 paralel indirme ve ortak hız sınırı
- Her parça için canlı ilerleme, hız ve kalan süre
- Bekleme süresi artan otomatik yeniden deneme
- Klasörde zaten olan parçaları atlama
- Her çalıştırmadan sonra başarısız indirmelerin raporu

**Durum:** deneysel. Değişiklik asıl projeye önerildi, incelemede düzeltme istendi ve Kasım 2026'da birleştirilmeden kapandı. Bilinen sorun: indirmeyi iptal etmek uygulamayı dondurabilir.

## Uygulama ne yapar?

- [Exportify](https://exportify.net) CSV dosyasından Spotify listelerini içe aktarır, API kurulumu gerekmez
- İstersen Spotify hesabına bağlanıp listelerini ve beğendiklerini alır
- YouTube bağlantısından veya sanatçı ve şarkı aramasından indirir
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

Python 3.9 veya daha yenisi ve ffmpeg gerekir.

```bash
git clone https://github.com/alieren38123/harmoni.git
cd harmoni
pip install -r requirements.txt
python gui_main.py
```

Komut satırı sürümü için `python main.py` kullan. İndirme kontrollerini denemek için önce dala geç:

```bash
git switch feature/download-controls
```

## Belgeler

Asıl projenin kılavuzları İngilizcedir: [kurulum](docs/guides/installation.md) · [masaüstü uygulaması](docs/guides/gui.md) · [komut satırı](docs/guides/cli.md) · [Spotify kurulumu](docs/guides/spotify-setup.md) · [ayarlar](docs/guides/configuration.md) · [Docker](docs/guides/docker.md)

## Lisans ve kullanım

[MIT](LICENSE), Telif hakkı (c) 2025 Ssenseii.

Yalnız kişisel kullanım içindir. Telif haklarına ve kullandığın servislerin koşullarına uy.
