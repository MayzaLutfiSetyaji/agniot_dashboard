# AgniOT Web Admin Panel (`baseline`)

Repositori pada *branch* `baseline` menyimpan *source code* awal **AgniOT Web Admin Panel** (berbasis Node.js, Express, Supabase, Tailwind CSS, dan Chart.js) sebelum penerapan optimasi performa melalui pendekatan *test-optimize-test*.

## Gambaran Umum
*AgniOT Web Admin Panel* digunakan untuk memantau dan mengendalikan sistem deteksi dini kebakaran pada penyimpanan tekstil, meliputi tampilan indikator suhu, gas/CO2, sensor api, status AI, grafik *real-time*, tabel *event log* (beserta ekspor CSV), serta kontrol pompa.

## Pengukuran Baseline
Pengukuran awal dilakukan sebelum perubahan optimasi menggunakan audit **Lighthouse** (mode *Desktop*) serta uji beban **k6** melalui *tunnel* `ngrok` (`https://shelve-startling-hulk.ngrok-free.dev`) dengan skenario *ramp-up* ke 10 VUs (15 detik), beban puncak stabil 25 VUs (30 detik), dan *ramp-down* ke 0 VUs (15 detik).

### Hasil Audit Frontend (Lighthouse — Desktop)
* **Performance Score:** `85`
* **First Contentful Paint (FCP):** `1.6 s`
* **Largest Contentful Paint (LCP):** `1.6 s`
* **Total Blocking Time (TBT):** `0 ms`
* **Cumulative Layout Shift (CLS):** `0`
* **Speed Index (SI):** `2.2 s`
* **Accessibility / Best Practices / SEO:** `91` / `96` / `50`[cite: 5]

### Hasil Uji Beban API & Jaringan (`k6` via `ngrok`)
* **Max VUs:** `25`
* **Total Request (`http_reqs`):** `718` (`11.82 reqs/s`)
* **Error Rate (`http_req_failed`):** `0.00%`
* **Duration (`avg`):** `101.32 ms`
* **Duration (`p95`):** `112.61 ms`
* **Duration (`max`):** `164.09 ms`
* **Checks Passed:** `100.00%` (`1436/1436`)[cite: 5]

## Identifikasi Bottleneck
* **Frontend:** Skrip eksternal (`Chart.js`, `@supabase/supabase-js`) dan skrip lokal (`/js/dashboard.js`) belum menggunakan `defer` sehingga memengaruhi FCP, LCP, dan *Speed Index*
* **Aplikasi & Jaringan:** Middleware `compression` serta pengaturan `Cache-Control` (`maxAge: '1h'`, `etag: true`) pada aset statis belum dioptimalkan di awal *middleware*
* **Jaringan / Pengujian:** Jalur *reverse tunnel* publik `ngrok` berpotensi memicu *jitter* atau lonjakan durasi sesaat pada pengujian beban[cite: 1, 5]

## Menjalankan Proyek
1. Pasang dependensi:
   ```bash
   npm install
