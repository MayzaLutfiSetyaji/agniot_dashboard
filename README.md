# AgniOT Web Admin Panel (`optimized`)

Source code **AgniOT Web Admin Panel** setelah optimasi performa bertahap dengan pendekatan *test-optimize-test* berdasarkan acuan *baseline*.

## Optimasi yang Dilakukan
* Atribut `defer` pada skrip `Chart.js`, `@supabase/supabase-js`, dan `/js/dashboard.js` di `public/index.html`.
* Perapihan alur pembaruan *real-time* di `public/js/dashboard.js` melalui kanal Supabase `postgres_changes`.
* Middleware `compression` serta `express.static('public', { maxAge: '1h', etag: true })` di `server.js`.
* Pembatasan kolom (`id, timestamp, temperature, flame, co2, ai_status`), pengurutan `timestamp` menurun, dan `.limit(1000)` pada kueri `telemetry_logs` untuk ekspor CSV.

## Hasil Pengukuran (Baseline vs Optimized)

### Lighthouse (Desktop)
* Performance Score: `85` -> `99` (+14 poin)
* First Contentful Paint (FCP): `1.6 s` -> `0.7 s`
* Largest Contentful Paint (LCP): `1.6 s` -> `0.7 s`
* Total Blocking Time (TBT): `0 ms` -> `0 ms`
* Cumulative Layout Shift (CLS): `0` -> `0`
* Speed Index (SI): `2.2 s` -> `0.7 s`
* Accessibility / Best Practices / SEO: `91` / `96` / `50`

### Uji Beban k6 (`25 VUs` via `ngrok`)
* Total Request (`http_reqs`): `718` (`11.82 reqs/s`) -> `717` (`11.76 reqs/s`)
* Error Rate (`http_req_failed`): `0.00%` -> `0.00%`
* Duration (`avg`): `101.32 ms` -> `101.47 ms`
* Duration (`p95`): `112.61 ms` -> `115.02 ms`
* Duration (`max`): `164.09 ms` -> `152.98 ms`
* Checks Passed: `100%` (`1436/1436`) -> `100%` (`1434/1434`)

## Menjalankan Proyek
```bash
npm install
node server.js
