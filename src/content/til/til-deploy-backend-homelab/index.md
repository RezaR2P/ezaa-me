---
title: "TIL: Deploy Backend dari Homelab ke Internet Tanpa Buka Port"
date: 2026-12-07
description: "Cara deploy backend Node.js + MySQL ke VM Proxmox di rumah dengan Docker, Cloudflare Tunnel, Tailscale, dan CI/CD GitHub Actions, tanpa membuka satu port pun di router."
tags:
  [
    "til",
    "homelab",
    "docker",
    "cloudflare-tunnel",
    "tailscale",
    "github-actions",
  ]
draft: false
author: "Reza Ramdan Permana"
---

## Latar Belakang

Backend aplikasi pelacak kendaraan saya (Express + MySQL) harus bisa diakses dari internet, karena alat GPS di jalan dan aplikasi di HP perlu menghubunginya. Server saya adalah VM Ubuntu di Proxmox, di belakang router rumah tanpa IP publik. Membuka port di router berarti menaruh server rumah langsung di depan internet, jadi saya mencari cara yang lebih aman.

Yang saya pelajari: ada dua jalur yang bisa dibuat **tanpa membuka port**.

- **Cloudflare Tunnel** membawa lalu lintas _masuk_ dari internet ke server.
- **Tailscale** membawa GitHub Actions _masuk_ ke server untuk melakukan deploy.

## Gambaran

```
GitHub (push ke main)
  └─ Actions: test → build image → push ke GHCR → deploy
                                                   │ Tailscale
                                                   ▼
Internet ── Cloudflare ── Tunnel ──▶ VM (Docker)
 (HTTPS)    api.domainku.com        ├─ cloudflared
                                    ├─ api (Node.js)
                                    └─ db (MySQL, tanpa port ke luar)
```

Setelah semuanya siap, alurnya cukup **push ke `main`, lalu otomatis terdeploy**.

## Persiapan

- VM Ubuntu Server 24.04 di Proxmox dengan Docker
- Domain yang DNS-nya dikelola Cloudflare
- Akun Tailscale (paket gratis cukup)
- Repo GitHub dengan Dockerfile dan workflow Actions

## Langkah 1: Satu Compose, Tiga Layanan

Seluruh layanan dijalankan dengan Docker Compose. Database tidak punya port yang diterbitkan ke luar, dan `cloudflared` menjadi satu-satunya pintu masuk.

```yaml
services:
  db:
    image: mysql:8.4
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD:?wajib diisi di .env}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD:?wajib diisi di .env}
    volumes: [db-data:/var/lib/mysql]
  api:
    image: ghcr.io/akun/backend:${TAG}
    read_only: true
    cap_drop: [ALL]
    security_opt: [no-new-privileges:true]
  cloudflared:
    image: cloudflare/cloudflared:latest
    command: tunnel --no-autoupdate run --token ${CLOUDFLARE_TUNNEL_TOKEN}
```

Rahasia (password, JWT secret, token tunnel) hanya ada di berkas `.env` di server dan **tidak pernah di-commit**.

## Langkah 2: Cloudflare Tunnel

1. Zero Trust → Networks → Tunnels → buat tunnel baru.
2. Salin token-nya ke `.env` sebagai `CLOUDFLARE_TUNNEL_TOKEN`. Perintah instalasi yang ditampilkan tidak perlu dijalankan, karena `cloudflared` sudah ada di Compose.
3. Tambahkan _published application route_: `api.domainku.com` → `http://api:3000`.

Sebelum kontainernya berjalan, domain akan menampilkan **error 1033**. Itu normal.

## Langkah 3: Tailscale untuk Deploy

Server dan GitHub Actions dipertemukan lewat Tailscale. Server diberi tag `tag:server`, dan runner GitHub memakai node sementara bertag `tag:ci`:

```json
"tagOwners": {
  "tag:ci":     ["autogroup:admin"],
  "tag:server": ["autogroup:admin"]
}
```

```bash
sudo tailscale up --advertise-tags=tag:server --hostname=mantau-api
```

Lalu buat OAuth client (scope _Auth Keys: Write_, tag `tag:ci`) untuk dipakai workflow.

## Langkah 4: Kunci SSH yang Hanya Bisa Satu Hal

Repo saya publik, jadi kunci SSH untuk deploy harus dibatasi. Di `authorized_keys`, kunci itu hanya boleh menjalankan satu skrip:

```
restrict,command="/opt/mantau/ssh-entry.sh" ssh-ed25519 AAAA... github-actions
```

Skrip itu hanya menerima perintah `deploy <sha-commit-40-karakter>`. Kalaupun kunci bocor, penyerang tidak mendapat shell. Skrip dipasang sebagai milik **root** agar user `deploy` tidak bisa mengubahnya.

## Langkah 5: Workflow GitHub Actions

Tiga tahap: **test → build dan push image ke GHCR → deploy**. Secret disimpan di _environment_ `production`. Bagian deploy-nya kira-kira begini:

```yaml
- uses: tailscale/github-action@v3
  with:
    oauth-client-id: ${{ secrets.TS_OAUTH_CLIENT_ID }}
    oauth-secret: ${{ secrets.TS_OAUTH_SECRET }}
    tags: tag:ci
- run: ssh deploy@mantau-api "deploy ${{ github.sha }}"
```

Skrip `deploy.sh` di server menarik image, menjalankan migrasi database, menyalakan ulang layanan, lalu menunggu health check. Jika API tidak sehat dalam 90 detik, skrip **otomatis kembali ke versi sebelumnya**.

## Kendala yang Saya Temui

| Gejala                                   | Penyebab                                                        | Solusi                                                         |
| ---------------------------------------- | --------------------------------------------------------------- | -------------------------------------------------------------- |
| `Could not resolve host`, `apt` lambat   | DNS router tidak stabil                                         | Pakai DNS Google lewat `systemd-resolved`                      |
| Docker `permission denied`               | Grup `docker` belum aktif                                       | Logout lalu login lagi                                         |
| Actions: `Permission denied (publickey)` | Kunci di GitHub tidak cocok dengan server                       | Pasang ulang kunci publik, uji dengan perintah `ping`          |
| Skrip deploy mati tanpa pesan            | `.env` tidak punya baris `TAG=` dan `set -e` menghentikan skrip | Tambah `TAG=latest`, dan skrip dibuat tahan terhadap kasus itu |
| Actions: `Connection timed out`          | Jalur Tailscale belum terbentuk                                 | Re-run, lalu tambahkan `ping` dan percobaan ulang di workflow  |

Satu pelajaran berharga: **rahasia yang tidak sengaja tertempel di chat atau layar harus dianggap bocor dan diganti**. Saya sempat menempel kunci privat dan token, lalu menggantinya sebelum dipakai.

## Catatan Keamanan

- Tidak ada port yang dibuka di router. Firewall server hanya mengizinkan SSH.
- MySQL tidak punya port ke luar, dan API berjalan sebagai non-root dengan filesystem read-only.
- Action pihak ketiga sebaiknya di-_pin_ ke SHA commit, bukan tag, karena tag bisa dialihkan jika repositorinya disusupi.
- Aktifkan _required reviewers_ pada environment `production` agar tiap deploy menunggu persetujuan.

## Hasil

Setelah semuanya terpasang, `https://api.domainku.com/v1/health` menjawab `{"status":"ok"}`, dan setiap push ke `main` otomatis terdeploy lewat jalur yang tidak membuka satu port pun. Dengan cara ini homelab di rumah bisa melayani aplikasi sungguhan dengan risiko yang jauh lebih kecil.
