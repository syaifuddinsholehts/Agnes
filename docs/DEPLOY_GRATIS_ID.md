# Menjalankan Agnes Video Generator Secara Gratis (Panduan 2026)

Aplikasi ini = **backend Python/FastAPI** (`server.py`, port 8765) + **frontend statis**
(`static/`, hasil build `frontend/`) + **ffmpeg** untuk render video.
Karena butuh proses panjang (render video, TTS, upload), hosting statis seperti
**GitHub Pages tidak bisa** menjalankannya. Yang dibutuhkan: container/VM dengan CPU + disk.

---

## Ringkasan pilihan gratis

| Opsi | Gratis? | Cocok untuk | Catatan kunci |
|---|---|---|---|
| **Komputer/laptop sendiri + Cloudflare Tunnel** | Ya, penuh | Pemakaian pribadi, hasil paling cepat | Butuh PC menyala; dapat URL `https://...trycloudflare.com` atau domain sendiri gratis |
| **Oracle Cloud Always Free** (ARM Ampere A1) | Ya, permanen | 24/7 online | 2 OCPU / 12 GB RAM (dipotong Juni 2026), 200 GB disk; harus kartu untuk verifikasi (tidak ditagih); kapasitas ARM sering habis |
| **Render** (free web service) | Ya | Demo / coba-coba | 512 MB RAM, 0.1 CPU, tidur setelah 15 menit idle (~1 menit bangun), disk hilang saat restart, 5 GB bandwidth/bulan |
| **Railway** | Trial $5 (30 hari), lalu $1/bulan | Uji cepat | Setelah kredit habis service berhenti |
| **Koyeb / Fly.io / Hugging Face Docker Spaces** | **Tidak lagi** | — | Koyeb wajib Pro $29 (Feb 2026); Fly.io tanpa free tier; Docker/Gradio Spaces wajib PRO |
| **Google Cloud Run** | Kuota gratis besar | Skala-ke-nol | Perlu kartu; cold start lambat untuk render video |

> Kesimpulan praktis: **Render** untuk demo cepat, **Oracle Always Free** untuk
> pemakaian jangka panjang gratis, **PC sendiri + Cloudflare Tunnel** untuk kualitas terbaik.

---

## 1. Render (paling cepat, ±10 menit)

1. Push repo ini ke GitHub Anda (sudah: `syaifuddinsholehts/vgsyaif.sf`).
2. Buka <https://render.com> → **New → Web Service** → hubungkan repo.
3. Pilih **Docker** (Render membaca `Dockerfile` di repo), instance type **Free**.
4. Tambahkan environment variable:
   - `AGNES_API_KEY` = API key Agnes Anda (gratis dari upstream) — atau isi lewat UI setelah jalan.
   - `PORT` = `8765` (Dockerfile sudah `EXPOSE 8765`).
5. Deploy. URL gratis: `https://<nama-service>.onrender.com`.
6. Domain sendiri: Render Hobby memberi **2 custom domain gratis** (TLS otomatis).

Batasan yang harus diterima: RAM 512 MB → render video panjang bisa OOM/gagal.
Gunakan video pendek (1 scene, ≤10 detik) untuk uji coba.

## 2. Oracle Cloud Always Free (24/7, gratis permanen)

1. Daftar <https://cloud.oracle.com/free> (butuh kartu untuk verifikasi identitas, tidak ditagih).
2. Buat instance **VM.Standard.A1.Flex**: 2 OCPU, 12 GB RAM, image Ubuntu 22.04/24.04 (ARM64).
   Jika muncul *out of host capacity*, coba Availability Domain lain atau ulangi nanti.
3. Buka Security List → izinkan ingress TCP 80/443 (dan 8765 bila perlu).
4. Di VM:
   ```bash
   sudo apt update && sudo apt install -y docker.io docker-compose-plugin
   git clone https://github.com/syaifuddinsholehts/vgsyaif.sf.git && cd vgsyaif.sf
   # docker-compose.yml memakai image ghcr.io; untuk build sendiri:
   docker build -t agnes-local .
   docker run -d --name agnes -p 80:8765 -e AGNES_API_KEY=ISI_KEY \
     -v $PWD/agnes_data/working:/app/.working_dir \
     -v $PWD/agnes_data/config:/app/.agnes_config --restart unless-stopped agnes-local
   ```
5. Domain sendiri gratis: arahkan DNS (Cloudflare) ke IP VM, lalu pasang Caddy/Nginx
   untuk HTTPS otomatis:
   ```bash
   sudo apt install -y caddy
   # /etc/caddy/Caddyfile →  video.domainmu.com { reverse_proxy 127.0.0.1:80 }
   sudo systemctl reload caddy
   ```

## 3. PC sendiri + Cloudflare Tunnel (gratis, tanpa VPS)

```bash
# jalankan aplikasi
pip install -r requirements.txt && python server.py     # http://localhost:8765
# di terminal lain: URL publik gratis
cloudflared tunnel --url http://localhost:8765
```
Dapat URL `https://xxxx.trycloudflare.com`. Untuk domain sendiri + stabil,
buat *named tunnel* di dashboard Cloudflare (gratis).

---

## Catatan domain gratis

- **GitHub Pages**: hanya untuk halaman statis (showcase/landing), bukan aplikasi ini.
  Domain: `https://syaifuddinsholehts.github.io/vgsyaif.sf/`.
- Subdomain gratis: **DuckDNS**, **nip.io**, **sslip.io**, atau **Cloudflare Tunnel**.
- Domain `.my.id` / `.biz.id` murah (bukan gratis) bila ingin nama profesional.

## Tips hemat resource

- Set `AGNES_SWEEP_AGE_DAYS=7` agar file video lama otomatis dibersihkan (disk gratis kecil).
- Batasi durasi/scene saat memakai paket 512 MB; render panjang butuh ≥1 GB RAM.
- Simpan `.agnes_config` (berisi API key) di volume persisten, jangan di image.
