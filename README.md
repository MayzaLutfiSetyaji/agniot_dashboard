# AgniOT Web Admin Panel (`baseline`)

Branch ini menyimpan *source code* awal **AgniOT Web Admin Panel** (berbasis Node.js, Express, Supabase, Tailwind CSS, dan Chart.js) sebelum penerapan optimasi performa melalui pendekatan *test-optimize-test*[cite: 5].

## Gambaran Umum
*AgniOT Web Admin Panel* berfungsi sebagai antarmuka pemantauan dan kontrol untuk sistem deteksi dini kebakaran pada penyimpanan tekstil, mencakup pemantauan indikator suhu, gas/CO2, sensor api, status AI, grafik *real-time*, tabel *event log* (termasuk fitur ekspor CSV), serta kontrol pompa[cite: 2, 5].

## Metrik Pengukuran Baseline
Pengukuran awal dilakukan sebelum perubahan optimasi melalui audit **Lighthouse** (mode *Desktop*) dan uji beban **k6** melalui *tunnel* `ngrok` (`https://shelve-startling-hulk.ngrok-free.dev`) dengan skenario *ramp-up* ke 10 VUs (15 detik), beban puncak stabil 25 VUs (30 detik), dan *ramp-down* ke 0 VUs (15 detik)[cite: 5].

### Hasil Audit Frontend (Lighthouse — Desktop)
* **Performance Score:** `85`[cite: 5]
* **First Contentful Paint (FCP):** `1.6 s`[cite: 5]
* **Largest Contentful Paint (LCP):** `1.6 s`[cite: 5]
* **Total Blocking Time (TBT):** `0 ms`[cite: 5]
* **Cumulative Layout Shift (CLS):** `0`[cite: 5]
* **Speed Index (SI):** `2.2 s`[cite: 5]
* **Accessibility / Best Practices / SEO:** `91` / `96` / `50`[cite: 5]

### Hasil Uji Beban API & Jaringan (`k6` via `ngrok`)
* **Max VUs:** `25`[cite: 5]
* **Total Request (`http_reqs`):** `718` (`11.82 reqs/s`)[cite: 5]
* **Error Rate (`http_req_failed`):** `0.00%`[cite: 5]
* **Duration (`avg`):** `101.32 ms`[cite: 5]
* **Duration (`p95`):** `112.61 ms`[cite: 5]
* **Duration (`max`):** `164.09 ms`[cite: 5]
* **Checks Passed:** `100.00%` (`1436/1436`)[cite: 5]

## Identifikasi Bottleneck Utama
* **Frontend:** Skrip eksternal (`Chart.js`, `@supabase/supabase-js`) dan skrip lokal (`/js/dashboard.js`) belum menggunakan `defer` sehingga memengaruhi FCP, LCP, dan *Speed Index*[cite: 1, 5].
* **Aplikasi & Jaringan:** Middleware `compression` serta pengaturan `Cache-Control` (`maxAge: '1h'`, `etag: true`) untuk aset statis belum dioptimalkan di awal *middleware*[cite: 1, 5].
* **Jaringan / Pengujian:** Jalur *reverse tunnel* publik `ngrok` berpotensi menimbulkan *jitter* atau lonjakan durasi sesaat pada pengujian beban[cite: 5].

## Menjalankan Proyek Secara Lokal
1. Pasang dependensi:
   ```bash
   npm install
