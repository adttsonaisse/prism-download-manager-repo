# prism-download-manager-repo

Repository `pacman` custom untuk Arch Linux yang berisi paket **`prism-download-manager-bin`** (Fast open-source download manager) dari [https://github.com/FortoGraphy/prism-download-manager](https://github.com/FortoGraphy/prism-download-manager).

Workflow GitHub Actions berjalan otomatis setiap 4 jam untuk mengecek versi stable terbaru upstream, memperbarui `PKGBUILD`, build `.pkg.tar.zst` di container `archlinux:base-devel`, dan menerbitkan ke tag tetap **`repo`**.

## Install

Tambahkan ke bagian bawah `/etc/pacman.conf`:

```ini
[prism-download-manager-repo]
SigLevel = Optional TrustAll
Server = https://github.com/adttsonaisse/prism-download-manager-repo/releases/download/repo
```

Lalu sinkronkan dan install:

```bash
sudo pacman -Syu prism-download-manager-bin
```
