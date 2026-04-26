## 1) Start Infrastruktur (Resource Provisioning / IaaS)

Jalankan dari folder project:

```powershell
docker compose up -d --scale web=2
docker compose ps
```

Penelasan:

- Service `web` adalah worker node (dua container atau lebih).
- Service `loadbalancer` adalah entry point.
- Provisioning cepat terjadi karena container bisa dibuat dalam hitungan detik.

Bukti visual:

- Di terminal: dua instance `web` + satu `loadbalancer` status `Up`.
- Di Docker Desktop: tab Containers menampilkan beberapa worker node.

## 2) High Availability + Load Balancing + Fault Tolerance

### 2.1 Cek distribusi request (tanpa cache)

```powershell
for ($i=1; $i -le 8; $i++) { curl.exe -s -D - http://localhost:8080/live -o NUL | findstr /I "X-Upstream-Addr X-Cache-Status" }
```

Ekspektasi:

- Header `X-Cache-Status: BYPASS`
- Header `X-Upstream-Addr` berganti-ganti antar IP worker (indikasi distribusi beban).

### 2.2 Simulasi kegagalan satu node

Lihat nama container web:

```powershell
docker compose ps
```

Matikan salah satu worker:

```powershell
docker stop <nama_container_web_salah_satu>
```

Uji akses ulang:

```powershell
for ($i=1; $i -le 8; $i++) { curl.exe -s -o NUL -w "HTTP %{http_code}\n" http://localhost:8080/live }
```

Troubleshooting jika muncul `HTTP 404`:

```powershell
docker compose restart loadbalancer
curl.exe -i http://localhost:8080/live
```

Penyebab umum:

- Load balancer belum me-reload konfigurasi terbaru.
- Path `/live` diteruskan ke backend sebagai `/live`, padahal worker default hanya punya root `/`.

Penjelasan:

- Layanan tetap tersedia karena masih ada node lain.
- Ini adalah fault tolerance horizontal: kegagalan satu instance tidak mematikan keseluruhan service.

## 3) Elasticity & Scalability (Manual Auto-Scaling Simulation)

Scale up tanpa downtime:

```powershell
docker compose up -d --scale web=4
docker compose ps
```

Jelaskan:

- Ini horizontal scaling: menambah jumlah instance (`web`) secara paralel.
- Berbeda dengan vertical scaling yang menambah CPU/RAM pada satu mesin yang sama.

Simulasi scale down:

```powershell
docker compose up -d --scale web=2
docker compose ps
```

Catatan teori:

- Elasticity berarti kapasitas menyesuaikan kebutuhan trafik.

## 4) Performa: Caching Layer + Content Delivery (Simulasi CDN)

### 4.1 Caching layer di load balancer

Request pertama (biasanya MISS), lalu ulang beberapa kali (HIT):

```powershell
curl.exe -i http://localhost:8080/
curl.exe -i http://localhost:8080/
curl.exe -i http://localhost:8080/
```

Perhatikan header:

- `X-Cache-Status: MISS` pada request awal.
- `X-Cache-Status: HIT` pada request berikutnya.

Makna:

- Beban worker turun karena response disajikan dari cache layer Nginx.

### 4.2 Simulasi CDN (edge delivery)

```powershell
curl.exe -i http://localhost:8080/cdn/index.html
```

Perhatikan header:

- `X-CDN-Sim: edge-cache-...`

Makna:

- Konten statis dikirim langsung oleh edge node (load balancer), bukan selalu ke worker.
- Ini meniru prinsip CDN: latensi lebih rendah dan origin server lebih ringan.

## 5) Penjelasan Prinsip IDEAL pada Demo

Gunakan narasi berikut di video:

- Isolated:
  Setiap service berjalan di container terpisah (`web` dan `loadbalancer`) dalam network bridge.
- Democratic:
  Tiap worker node setara, request bisa didistribusikan merata.
- Elastic:
  Jumlah worker bisa naik/turun cepat dengan `--scale` tanpa stop service utama.
- Adaptive:
  Infrastruktur beradaptasi saat node gagal, request tetap dilayani node yang sehat.
- Less-coupled:
  Client hanya kenal entry point (`localhost:8080`), tidak terikat ke worker tertentu.

## 6) Checklist Momen Wajib Saat Rekaman

- Tampilkan `docker compose ps` (minimal 2 web + 1 loadbalancer).
- Tunjukkan hit `/live` berulang dan `X-Upstream-Addr` berubah.
- Matikan 1 worker (`docker stop ...`) lalu buktikan akses tetap sukses.
- Tunjukkan scaling up (`--scale web=4`) dan jelaskan horizontal vs vertical scaling.
- Tunjukkan cache MISS ke HIT di endpoint `/`.
- Tunjukkan endpoint `/cdn/index.html` dan header `X-CDN-Sim`.

## 7) Cleanup Setelah Demo

```powershell
docker compose down
```
