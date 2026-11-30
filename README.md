# Graf Rute Kota Medan: Pulo Brayan → Politeknik Negeri Medan (Polmed)

Aplikasi web interaktif **100% Gratis (Tanpa API Key)** menggunakan **Leaflet.js**, **OpenStreetMap**, dan **OSRM Public Routing** untuk memvisualisasikan struktur Graf `(V, E)`, 5 Path alternatif, perhitungan rute terpendek **Algoritma Dijkstra**, serta fitur **Custom Path Builder**.

## Cara Menjalankan

### Cara 1: Langsung Buka File (Tanpa Terminal)
Klik 2x file [`index.html`](./index.html) di file manager untuk membukanya langsung di browser.

### Cara 2: Menggunakan NPM / Vite Dev Server
```bash
cd /home/merl/Merl/GrafMAPS
npm install
npm run dev
```
Atau dengan Python HTTP server bawaan Linux:
```bash
cd /home/merl/Merl/GrafMAPS
python3 -m http.server 5173
```
Lalu buka `http://localhost:5173` di browser.

## Daftar 5 Path Rute (Brayan `V1` → Polmed `V13`)

| ID | Nama Path | Urutan Simpul (Node) | Total Jarak |
|---|---|---|---|
| **P1** | Jalur Barat-Tengah (Via Karya & Iskandar Muda) | `V1 → V3 → V4 → V8 → V12 → V13` | **7.9 km** *(Terpendek / Dijkstra)* |
| **P2** | Jalur Poros Kota (Via Yos Sudarso & Lap. Merdeka) | `V1 → V2 → V5 → V12 → V13` | **8.9 km** |
| **P3** | Jalur Silang Adam Malik (Via Glugur & Gatot Subroto) | `V1 → V2 → V8 → V12 → V13` | **8.4 km** |
| **P4** | Jalur Timur (Via Krakatau, Aksara & Masjid Raya) | `V1 → V6 → V7 → V11 → V13` | **13.8 km** |
| **P5** | Jalur Lingkar Barat (Via Helvetia & Ringroad Setiabudi) | `V1 → V3 → V10 → V9 → V13` | **16.6 km** |
