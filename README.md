# KisahAnimeID Web (`kisahanimeid-web`)

Website resmi untuk channel YouTube **[@KisahAnimeID](https://www.youtube.com/@KisahAnimeID)**, mencakup:
- `/` — Landing page editorial bergaya anime 2D
- `/privacy` — Kebijakan Privasi (*Privacy Policy*) yang mematuhi **Google API Services User Data Policy (Limited Use)** & **YouTube API Services**
- `/terms` — Ketentuan Layanan (*Terms of Service*) yang merujuk pada **YouTube Terms of Service**

Situs ini dibangun sebagai static site murni (HTML + Vanilla CSS, tanpa build step) sehingga sangat cepat dan langsung siap di-deploy ke **Vercel**.

---

## Struktur Proyek

```text
kisahanimeid-web/
├── index.html             # Landing page (/)
├── privacy/
│   └── index.html         # Kebijakan Privasi (/privacy)
├── terms/
│   └── index.html         # Ketentuan Layanan (/terms)
├── assets/
│   └── hero-anime.jpg     # Ilustrasi editorial anime 2D
├── styles.css             # Sistem desain CSS bersama
├── vercel.json            # Konfigurasi cleanUrls & security headers Vercel
└── README.md
```

---

## Cara Deploy ke Vercel

### Opsi 1: Melalui Vercel Dashboard (Disarankan)
1. Buka [vercel.com/new](https://vercel.com/new) dan login dengan akun GitHub Anda.
2. Pilih repository **`AbimanyuB/kisahanimeid-web`**.
3. Biarkan pengaturan build default (**Framework Preset: `Other`**, tanpa build command, **Output Directory: `.`**).
4. Klik **Deploy**.

### Opsi 2: Melalui Vercel CLI
```bash
npm i -g vercel
vercel --prod
```

---

## URL untuk Google Cloud Console (OAuth Consent Screen)

Setelah ter-deploy ke Vercel (misal `https://kisahanimeid-web.vercel.app` atau custom domain Anda), gunakan URL berikut pada konfigurasi **OAuth Consent Screen** untuk YouTube Data API v3:
- **Application home page**: `https://<domain-anda>/`
- **Application privacy policy link**: `https://<domain-anda>/privacy`
- **Application terms of service link**: `https://<domain-anda>/terms`
