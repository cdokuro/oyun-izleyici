# Raven Watch

Oyun oynarken canlı **FPS, 1% / 0.1% low, frametime, GPU / CPU / RAM** değerlerini gösteren hafif çoklu-PC telemetri, oyun HUD ve web komuta merkezi (`serhatbahar.com/komuta`); her oyun oturumunu kaydedip **oyun başına toplam süre ve ortalamaları**, ayrıca **PC'ler arası karşılaştırmayı** sunar.

- **Linux** (CachyOS / Arch tabanlı, AMD · NVIDIA · Intel): FPS için [MangoHud](https://github.com/flightlessmango/MangoHud) kayıtları, sensörler için `/sys` ve `/proc`.
- **Windows 10/11** (NVIDIA / Intel / AMD): FPS için Intel'in [PresentMon](https://github.com/GameTechDev/PresentMon)'u, sensörler için `psutil`, `nvidia-smi` ve WMI.

> **Sürüm:** `v0.6.4` — Panodaki 3B ekran kartı artık tuşa basmadan, sol tuşla sürükleyerek döner; tutma alanı daha geniş, kartın üstüne çift tık ilk açıya döndürür (panoyu kapatmaz). `v0.6.3`: Küçük HUD ve tam ekran panoda daha ferah yerleşim: RAM ve VRAM bloklarında eşit aralıklar, fan yazısı ile ikon ayrıldı, panonun alt kartlarında içerik başlıktan uzaklaştı, ağ grafiği alanı belirgin, alt bilgi satırı artık kesilmiyor. `v0.6.2`: Panoda elle döndürülebilen **3B Sapphire PULSE RX 9070 XT** (orta tuş ya da Ctrl ile sürükle, tekerlekle çevir; orta tuşa çift tık ilk açı), fanlar gerçek karttaki gibi (ortadaki küçük ve ters döner, 0 RPM'de durur), sıcaklıkların arkasındaki ışıma ve Ryzen yanındaki işaret kaldırıldı. Küçük HUD: çift tıkla tam ekran pano, PULSE fan ikonu, CPU bölümü panodaki CPU renginde, sıcaklıklar kendi ısı renginde (buz mavisi → 75 °C kehribar → 85 °C kırmızı) ve 0–100 °C çubuğuyla. `v0.6.1`: Panoda iri ve renkli GPU / CPU sıcaklıkları, En Çok Kullananlar'da sol tıkla seçim, RAM toplamı takılı boyuta yuvarlanır (32 GB / 16 GB), gerçeğine yakın Ryzen kapağı, alt bilgide oyun içi kısayollar, Linux'ta **Ctrl+Alt+D** pano kısayolu. `v0.6.0`: Tam ekran panoda sabit görünüm (2D işlemci, Sapphire NITRO+ tarzı 3D ekran kartı, 3D RAM ve güç kaynağı), **En Çok Kullananlar**'da programa sağ tık (pencereye geç, dosya konumu, görev yöneticisi, sonlandır), pano ayarları (her şeyin üstünde / normal pencere, tam ekran / boyutlandırılabilir pencere), görev çubuğunda görünmeyen pano ve **AltGr+D** kısayolu, yeni Raven Watch ikonu. `v0.5.10`: Linux'ta uygulama içi güncelleme artık hata vermiyor (geçici dosya `/tmp` yerine kurulum klasöründe). `v0.5.9`: Oyun içinde **AltGr+R** (Linux: Ctrl+Alt+R) ya da 🔄: 2,5 sn sonra FPS ölçümü sıfırdan başlar, menü FPS'i istatistiklere girmez. `v0.5.8`: Kısa ve sığan güncelleme düğmesi. `v0.5.7`: Pano görsel düzeltmeleri (daha sade işlemci ve güç kaynağı, ince grafik çizgileri, sağ üstte düğme grubu). `v0.5.6`: Panoda **3/4 görünüm** seçeneği, Enermax Revolution D.F.X tarzı güç kaynağı, program bazlı CPU / GPU / RAM tablosu. `v0.5.5`: Trident Z5 tarzı RAM, işlemci ikonunda kullanıcının işlemcisi (AMD / Intel), 🔄 takılı kare yakalayıcıyı da yeniden başlatır. `v0.5.4`: Oyun algılanmazsa **🔄 Oyunu Yeniden Algıla** düğmesi (mini HUD, pano, sağ tık). `v0.5.3`: Sol monitörde **tam ekran pano** (sağ tık → 🖥️ Tam Ekran Pano); ekran kartı, AM5 işlemci ve DDR5 RAM aynı çizim diliyle animasyonlu, artık mini HUD'da da. `v0.4.8` (eski numarayla v4.8.0; depo adı artık `ravenwatch`, v1.0 tamamlanınca çıkacak): Sağ tık menüsü artık HUD'un altında kalmıyor. `v4.7.0`: Üç tema: **Neon**, **Windows 11 Mica** (gerçek Mica/Acrylic cam) ve **Edna**; her temada rengi değiştirilebilir ve her tema kendi rengini hatırlar. `v4.6.0`: İki süreçli hafif mimari (7/24 ~15–20 MB tepsi servisi + oyun açılınca otomatik HUD, **oyundayken `Ctrl+Shift+R` ile HUD aç/kapa**), tek tık **`RavenWatch-Setup.exe`**, sıfır-dokunuş cihaz geçişi + otomatik legacy kapanışı, pinned LAN TLS ve SHA-256 doğrulamalı GitHub Release güncelleyici.

## Özellikler
- Dikey HUD paneli (taşınır, boyutlanır, saydamlaşır, üç tema — Neon, Windows 11 Mica, KDE "Edna" — ve her birinde seçilebilir vurgu rengi); üstte saat ve tarih şeridi; tek ekranda sadece tepsi simgesi.
- Oyun algılama ve **oturum kaydı** (SQLite, günlük yedekler, bozulmaya karşı onarım).
- Oyun Geçmişi penceresi: oyun başına toplam, tek tek oturumlar, not ekleme, CSV dışa aktarma.
- **Gerçek takılmaları gösteren** low değerleri: menü / yükleme ekranı patlamaları ayıklanır, kısa takılmalar korunur.
- İsteğe bağlı özel GitHub deposuyla **PC'ler arası senkron ve karşılaştırma** (laptop ↔ masaüstü gibi).
- Linux: oyun içi gösterge (MangoHud) modları: gizli / tek satır / detaylı.

## Kurulum

### Linux (CachyOS / Arch)
```bash
sudo pacman -S --needed python pyside6 mangohud lib32-mangohud git pciutils libnotify
git clone https://github.com/cdokuro/ravenwatch.git && cd ravenwatch
bash kur.sh "PC Adı"
```
Güncellemek için `git pull && bash kur.sh`.

### Windows (Tek Tık Kurulum)
1. [Releases sayfasından](https://github.com/cdokuro/ravenwatch/releases/latest) **`RavenWatch-Setup.exe`** indirip çift tıkla ve **"Kur ve Başlat"** de — başka hiçbir manuel adım gerekmez!
2. Alternatif (PowerShell tek satır): `irm https://raw.githubusercontent.com/cdokuro/ravenwatch/main/kur.ps1 | iex`
3. Oyundayken HUD'u istediğin an açıp kapatmak için **`Ctrl+Shift+R`** bas.
4. Sorun olursa `%LOCALAPPDATA%\oyun-izleyici\tani.bat` sensörleri ve PresentMon'u dener.

## Ayarlar (`makine.conf`)
Linux: `~/.config/oyun-izleyici/makine.conf` · Windows: `%APPDATA%\oyun-izleyici\makine.conf`

| Anahtar | Anlamı |
|---|---|
| `ad` | Listelerde görünen PC adı |
| `mod` | `otomatik` (2+ ekran = panel, tek ekran = tepsi) · `panel` · `tepsi` |
| `baslik` | Oyun yokken panelin altındaki yazı |
| `engelle` | Windows: oyun sayılmayacak programlar (`foo.exe, bar.exe`) |
| `gpu_adi`, `cpu_adi`, `ram_etiketi` | Otomatik algılanan adları ezmek için |
| `senkron` | `acik` / `kapali` |

## Veriler
Oturumlar yerelde SQLite dosyasında tutulur (Linux: `~/.local/share/oyun-izleyici/oyunlar.db`, Windows: `%LOCALAPPDATA%\oyun-izleyici\oyunlar.db`) ve her gün yedeklenir. Hiçbir veri internete gönderilmez; GitHub senkronunu sen kurarsan **kendi özel depona** yazılır.

## PC'ler arası karşılaştırma (isteğe bağlı)
Kendi **özel** GitHub deponu aç, her PC'de kurulumu depo adıyla çalıştır:
```bash
OI_KAYIT_DEPOSU=sahip/depo bash kur.sh            # Linux
powershell -File kur.ps1 -KayitDeposu sahip/depo   # Windows
```
Betik bir SSH anahtarı üretir; ekrana yazdığı genel anahtarı depoya *yazma izinli deploy key* olarak eklemen yeterli. Her PC yalnızca kendi `makineler/<kimlik>/` klasörüne yazar.

## Bilinen sınırlar
- Windows'ta işlemci gücü (W) ve fan devri okunamaz; işlemci sıcaklığı ACPI ısıl bölgesinden gelir (her dizüstüde yok).
- Windows'ta oyun içi gösterge yok (panel ayrı penceredir; kenarlıksız pencereli oyunlarda görünür).
- Windows'ta AMD / Intel ekran kartlarının sıcaklık / güç değerleri sürücüsüz okunamaz (NVIDIA tam desteklenir).
- Linux'ta birden fazla ekran kartı (iGPU + dGPU) varsa MangoHud kaydı `pci_dev` ile dGPU'ya sabitlenir (AMD için otomatik).

## Lisans
Henüz belirlenmedi.
