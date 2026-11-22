<h1 align="center">Attendance Developer Workspace</h1>

<p align="center">Workspace lokal untuk mengelola data absensi dengan editor kode, konsol eksekusi, dan penampil data yang saling tersinkron.</p>

<p align="center">
  <img alt="React" src="https://img.shields.io/badge/React-19-61dafb?style=flat-square&logo=react&logoColor=white" />
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5.9-3178c6?style=flat-square&logo=typescript&logoColor=white" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-7-646cff?style=flat-square&logo=vite&logoColor=white" />
  <img alt="Penyimpanan" src="https://img.shields.io/badge/penyimpanan-IndexedDB-555?style=flat-square" />
  <img alt="Node" src="https://img.shields.io/badge/Node.js-22%2B-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
</p>

<p align="center">
  <a href="#fitur">Fitur</a> ·
  <a href="#menjalankan">Menjalankan</a> ·
  <a href="#arsitektur">Arsitektur</a> ·
  <a href="#data-dan-batasan">Data dan batasan</a>
</p>

---

## Ringkasan

Aplikasi ini adalah ruang kerja absensi yang berjalan sepenuhnya di browser. Anda dapat membaca, memvalidasi, menghitung, dan mengedit catatan absensi melalui skrip JavaScript di editor, dengan hasil yang langsung terlihat pada dashboard, tabel catatan, dan data inspector. Semua data berada di perangkat.

## Fitur

- **Dashboard** ringkasan absensi untuk periode terpilih (bulanan atau rentang kustom).
- **Editor kode** berbasis CodeMirror 6 dengan sintaks JavaScript/JSON, pencarian, dan templat skrip siap pakai: baca data, validasi, hitung jam kerja dan lembur, serta ubah catatan.
- **Konsol dan terminal eksekusi** dengan log bertingkat (info, success, warning, error, debug), kontrol jeda/hentikan, dan kecepatan eksekusi.
- **Data inspector** untuk memeriksa isi basis data lokal.
- **Editor catatan** per tanggal: jam masuk, jam pulang, shift, dan catatan; status *present*, *incomplete*, *absent*, atau *off*.
- **Pengaturan tampilan:** tema (dark, monochrome, rainbow), ukuran dan jenis font, tata letak *split* atau *stacked*, serta mode ringkas.

## Menjalankan

Memerlukan **Node.js 22+** dan **pnpm**.

```sh
pnpm install --frozen-lockfile
pnpm dev            # server pengembangan di 127.0.0.1
pnpm test           # pengujian Vitest
pnpm build          # type-check dan build produksi ke dist/
pnpm verify:build   # verifikasi aset hasil build
```

Deploy isi `dist/`, bukan `index.html` sumber.

## Arsitektur

```text
src/
  pages/        Workspace, AttendanceRecords, Settings
  components/   attendance, code-editor, dashboard, data-inspector,
                developer-console, terminal
  services/     attendance-engine, execution-engine, storage-service, templates
  hooks/        useWorkspace
  utils/        date
scripts/        verify-build.mjs
```

Skrip pengguna dijalankan oleh **interpreter terbatas** (`execution-engine`) yang hanya mengekspos API absensi lokal. Skrip tidak mendapat akses ke objek global browser, `eval`, maupun `Function`; pemanggilan seperti `fetch` ditolak.

## Data dan batasan

- Aplikasi bersifat **independen** dan tidak terhubung ke server absensi mana pun.
- Data disimpan lokal di IndexedDB dan tidak dikirim keluar dari browser. Menghapus data situs akan menghapusnya.
- Templat bawaan memakai data contoh; gantilah dengan data Anda sendiri.

## Status validasi

23 pengujian, build produksi, dan verifikasi aset lulus (22 November 2026).
