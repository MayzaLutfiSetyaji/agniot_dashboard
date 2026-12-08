---

### `README.md` — Branch `optimized`

```markdown
# AgniOT Web Admin Panel (`optimized`)

Repositori pada *branch* `optimized` berisi *source code* **AgniOT Web Admin Panel** setelah penerapan optimasi performa secara bertahap mengikuti siklus *test-optimize-test* berdasarkan acuan *baseline*.

## Gambaran Umum
*AgniOT Web Admin Panel* menyajikan pemantauan telemetri sensor (suhu, gas/CO2, sensor api), status sistem, grafik *real-time* (Chart.js), riwayat *event log* dan ekspor CSV, serta kontrol pompa untuk sistem deteksi dini kebakaran penyimpanan tekstil.

## Tindakan Optimasi yang Dilakukan
* **Atribut `defer` pada skrip frontend:** Menambahkan atribut `defer` pada pemuatan skrip `Chart.js`, `@supabase/supabase-js`, dan `/js/dashboard.js` di `public/index.html` agar *parsing* HTML dan *rendering* awal tidak terhambat
* **Perapihan jalur *real-time*:** Menyelaraskan pembaruan data langsung di `public/js/dashboard.js` melalui kanal Supabase `postgres_changes` dengan manajemen referensi kanal agar tidak terjadi duplikasi *listener* maupun pembaruan tampilan ganda
* **Kompresi dan `Cache-Control` aset statis:** Memasang paket `compression` (`npm install compression`), mengaktifkan middleware kompresi sebelum *static file* dan rute dijalankan, serta mengatur `express.static('public', { maxAge: '1h', etag: true })` di `server.js`
* **Pembatasan data pada `exportCSV`:** Menyesuaikan kueri `telemetry_logs` agar memilih kolom spesifik (`id, timestamp, temperature, flame, co2, ai_status`), mengurutkan berdasarkan `timestamp` secara menurun, dan membatasi hasil maksimal 1.000 baris menggunakan `.limit(1000)`[cite: 1, 2, 3, 4, 5]

## Perbandingan Pengukuran (Baseline vs Optimized)
Pengujian pasca-optimasi dilakukan menggunakan skenario yang sama: audit **Lighthouse** (mode *Desktop*) dan uji beban **k6** melalui *tunnel* `ngrok` (`https://shelve-startling-hulk.ngrok-free.dev`) dengan tahapan *ramp-up* ke 10 VUs (15 detik), beban puncak stabil 25 VUs (30 detik), dan *ramp-down* ke 0 VUs (15 detik).

### Audit Frontend (Lighthouse — Desktop)
* **Performance Score:** `85` -> `99` (+14 poin)
* **First Contentful Paint (FCP):** `1.6 s` -> `0.7 s`
* **Largest Contentful Paint (LCP):** `1.6 s` -> `0.7 s`
* **Total Blocking Time (TBT):** `0 ms` -> `0 ms`
* **Cumulative Layout Shift (CLS):** `0` -> `0`
* **Speed Index (SI):** `2.2 s` -> `0.7 s`
* **Accessibility / Best Practices / SEO:** `91` / `96` / `50`[cite: 5]

### Uji Beban API & Jaringan (`k6` via `ngrok`)
* **Max VUs:** `25`
* **Total Request (`http_reqs`):** `718` (`11.82 reqs/s`) pada *baseline* -> `717` (`11.76 reqs/s`) pada *optimized*
* **Error Rate (`http_req_failed`):** `0.00%` -> `0.00%`
* **Duration (`avg`):** `101.32 ms` -> `101.47 ms`
* **Duration (`p95`):** `112.61 ms` -> `115.02 ms`
* **Duration (`max`):** `164.09 ms` -> `152.98 ms`
* **Checks Passed:** `100%` (`1436/1436`) -> `100%` (`1434/1434`)[cite: 5]

## Menjalankan Proyek
1. Pasang dependensi:
   ```bash
   npm install
