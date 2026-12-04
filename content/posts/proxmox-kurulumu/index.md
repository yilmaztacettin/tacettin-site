+++
title = "Proxmox VE Kurulumu: Adım Adım"
date = 2026-12-04
draft = false
tags = ["Proxmox", "Homelab", "Sanallaştırma"]
summary = "Eski bir PC'ye Proxmox VE 9.2 kurulumunu, USB hazırlamaktan ilk girişe kadar adım adım anlatıyorum."

[cover]
  image = "kapak.svg"
  alt = "Proxmox VE kurulumu"
+++

Bu yazıda elimdeki eski bir PC'ye **Proxmox VE 9.2** kurulumunu anlatıyorum.

## Donanım

| Parça | Özellik |
|---|---|
| İşlemci | Intel Core i7-7700 (4 çekirdek / 8 thread) |
| RAM | 32 GB |
| Disk | 512 GB SSD |

## 1. USB'yi hazırlamak

- ISO dosyasını **proxmox.com**'dan indirdim.
- **Rufus** ile USB belleğe yazdım.
- Rufus sorunca **"DD Image"** modunu seçtim. Bu adım önemli, yoksa kurulum açılmıyor.

## 2. USB'den başlatmak

PC açılırken boot menüsünü açtım ve **UEFI: Generic Flash Disk** seçeneğini seçtim.

## 3. Kurulum ayarları

- **Dosya sistemi:** ext4 (tek disk için en basit seçenek)
- **Ülke / Saat dilimi / Klavye:** Germany / Europe/Berlin / German
- **Hostname:** `pve01.home.arpa`
- **Ağ:** Sabit IP, gateway ve DNS

## 4. İlk giriş

Kurulumdan sonra tarayıcıdan `https://IP-ADRESI:8006` adresine girdim:

- Kullanıcı: `root`
- Realm: **Linux PAM**

## 5. Güncelleme

Lisans olmadan kullanmak için **enterprise** depolarını kapattım ve **no-subscription** deposunu ekledim. Sonra güncellemeyi `tmux` içinde başlattım, böylece bağlantı koparsa güncelleme yarıda kalmıyor:

```bash
tmux new -s upgrade
apt update && apt full-upgrade -y
```

## Öğrendiklerim

- `ls /dev/kvm` ile donanım sanallaştırmasının (VT-x) açık olup olmadığını kontrol edebilirsin.
- Proxmox güncellemesinde `apt upgrade` değil, **`apt full-upgrade`** kullanılmalı.
- Uzun işlemleri her zaman `tmux` içinde çalıştır.

<!--
Ekran görüntüsü eklemek için: Resmi bu klasöre koy (ör. rufus.png) ve şunu yaz:
![Rufus ayarları](rufus.png)
-->
