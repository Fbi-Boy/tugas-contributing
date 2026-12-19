# Panduan Kontribusi

Terima kasih telah berkontribusi pada proyek **Bank Sampah Sahabat Ibu**. Dokumen ini menjelaskan aturan kerja tim agar riwayat kode tetap rapi dan mudah ditinjau.

## 1. Alur Kerja (Branching)

Proyek memakai alur **GitHub Flow** yang disederhanakan:

| Branch | Fungsi | Aturan |
|---|---|---|
| `main` | Kode siap rilis | Dilindungi, hanya menerima merge lewat Pull Request |
| `develop` | Integrasi fitur sebelum rilis | Merge dari branch fitur setelah lulus review |
| `feature/<nama-fitur>` | Fitur baru | Dibuat dari `develop`, umur maksimal ±3 hari |
| `fix/<nama-bug>` | Perbaikan bug | Dibuat dari `develop` |
| `hotfix/<nama>` | Perbaikan darurat produksi | Dibuat dari `main`, lalu di-merge ke `main` dan `develop` |

Nama branch memakai huruf kecil dan tanda hubung, contoh: `feature/riwayat-setoran`, `fix/saldo-negatif`.

## 2. Pesan Commit

Gunakan format [Conventional Commits](https://www.conventionalcommits.org):

```
<tipe>(<scope>): <deskripsi singkat>
```

- Tipe yang diizinkan: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`, `perf`.
- Deskripsi memakai kata kerja perintah bahasa Inggris, huruf kecil, maksimal 72 karakter, tanpa titik.
- Contoh: `feat(setoran): add photo upload on deposit form`

Pesan commit diperiksa otomatis oleh **husky + commitlint**; commit yang tidak sesuai akan ditolak.

## 3. Gaya Kode

- PHP mengikuti **PSR-12** (cek dengan `./vendor/bin/pint --test`).
- JavaScript mengikuti ESLint + Prettier bawaan proyek.
- Nama variabel dan fungsi deskriptif; hindari singkatan yang tidak umum.
- Jangan meng-commit berkas `.env`, kredensial, atau folder `vendor/` dan `node_modules/`.

## 4. Pull Request

1. Pastikan branch sudah diperbarui dari `develop` (`git pull --rebase origin develop`).
2. Jalankan pengujian lokal: `php artisan test` dan lint.
3. Buat Pull Request ke `develop` dengan judul mengikuti format commit.
4. Isi deskripsi PR: **apa** yang diubah, **mengapa**, dan **cara menguji**; lampirkan tangkapan layar bila ada perubahan tampilan.
5. Minimal **1 reviewer** menyetujui dan CI berstatus hijau sebelum merge.
6. Gunakan **Squash and merge** agar riwayat `develop` tetap satu commit per fitur.

## 5. Melaporkan Bug / Usulan Fitur

Buka *Issue* dengan label `bug` atau `enhancement`. Sertakan langkah reproduksi, hasil yang diharapkan, hasil aktual, serta versi browser/perangkat.

## 6. Code Review

- Reviewer memberi komentar yang spesifik dan sopan, fokus pada kode, bukan orangnya.
- Gunakan awalan `nit:` untuk saran kecil yang tidak wajib.
- Penulis PR menanggapi setiap komentar sebelum meminta review ulang.

---
Disusun oleh Fabi Faharudin Faiz (E41251344) — Golongan D.
