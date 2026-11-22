# Attendance-Developer-Workspace

Workspace absensi lokal berbasis React, TypeScript, Vite, CodeMirror, dan IndexedDB. Sumber berasal dari folder Greatday HR.

## Menjalankan

Node.js 22+ dan pnpm.

```sh
pnpm install --frozen-lockfile
pnpm dev
pnpm test
pnpm build
pnpm verify:build
```

Deploy isi `dist/`, bukan source `index.html`. Aplikasi ini independen dan tidak terhubung otomatis ke server absensi perusahaan. Data disimpan lokal. Editor, console, data inspector, dan record editor merupakan bagian dari aplikasi ini; prompt rancangan tidak diperlukan untuk menjalankannya.

## Rilis dan repositori

Tidak ditemukan rilis jadi yang sesuai dalam sumber terpilih. Paket ini berisi sumber; hasil build baru dapat dibuat sesuai lingkungan dan konfigurasi masing-masing.

Gunakan folder ini sebagai root repositori baru. Kredensial, riwayat Git lama, data pribadi, cache, rancangan agent, dan draft tidak disertakan. Metadata yang masih bertanda `REPLACE_WITH_...` perlu diisi sesuai hosting tujuan.

## Pemeriksaan paket sumber — 22 November 2026

23 tes; build produksi dan verifikasi aset lulus.
