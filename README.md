# concat-repo

Repository `pacman` custom untuk Arch Linux yang berisi paket **`concat-bin`** (Free and open-source CapCut replacement video editor) dari [https://github.com/jub0t/Concat](https://github.com/jub0t/Concat).

Workflow GitHub Actions berjalan otomatis setiap 4 jam untuk mengecek versi stable terbaru upstream, memperbarui `PKGBUILD`, build `.pkg.tar.zst` di container `archlinux:base-devel`, dan menerbitkan ke tag tetap **`repo`**.

## Install

Tambahkan ke bagian bawah `/etc/pacman.conf`:

```ini
[concat-repo]
SigLevel = Optional TrustAll
Server = https://github.com/adttsonaisse/concat-repo/releases/download/repo
```

Lalu sinkronkan dan install:

```bash
sudo pacman -Syu concat-bin
```
