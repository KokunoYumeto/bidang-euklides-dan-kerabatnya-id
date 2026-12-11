# Bidang Euklides dan Kerabatnya: terjemahan Bahasa Indonesia *Euclidean Plane and Its Relatives* karya Anton Petrunin

Terjemahan Bahasa Indonesia yang lengkap dari *Euclidean Plane and Its Relatives: A Minimalist Introduction* karya
Anton Petrunin (20 bab), dengan pendamping orisinal enam unit, solusi dan bahan penguasaan, empat pemeriksaan
kumulatif, dua capstone, serta pembaca HTML, EPUB, dan PDF. Sebuah buku kerja geometri dua dimensi (Clemens–Snapp,
Unit 001–022) diterbitkan sebagai rilis terpisah.

## Cara pembuatan

Terjemahan, pendamping, solusi, pemeriksaan kumulatif, capstone, penyuntingan teknis, produksi pembaca, dan
pemeriksaan deterministik dikerjakan oleh AI: OpenAI Codex gpt-5.6-sol, Ultra. Sumber kerjanya adalah repositori penulis pada commit
`0b0858e1e985f4c8dadbb6075ae9e095cd4a8981` (saksi terbit: arXiv `1302.1630v25`, edisi ketiga, cetakan kesepuluh,
revisi 2025-07-07). Label sumber dipertahankan; backend menambahkan ID stabil untuk bab, konsep, latihan, petunjuk,
solusi, dan aset.

## Status

Kursus utama lengkap: seluruh 20 bab, pendamping, solusi, dan bahan penguasaan. Masih mungkin ada kesalahan.

## Isi dan cara memulai

- [Pembaca HTML lengkap](https://kokunoyumeto.github.io/bidang-euklides-dan-kerabatnya-id/): urutan semantik, MathML,
  deskripsi gambar, dan tautan stabil.
- [PDF utama lengkap](https://github.com/KokunoYumeto/bidang-euklides-dan-kerabatnya-id/releases/download/2026.12.11-complete-course/BIDANG_EUKLIDES_DAN_KERABATNYA_ID_SPINE_COMPLETE.pdf).
- [Rilis kursus lengkap](https://github.com/KokunoYumeto/bidang-euklides-dan-kerabatnya-id/releases/tag/2026.12.11-complete-course):
  semua pembaca, manifest, checksum, dan paket sumber/backend.
- [Buku kerja geometri dua dimensi, Unit 001–022](https://github.com/KokunoYumeto/bidang-euklides-dan-kerabatnya-id/releases/tag/2026.08.29-unit001-022):
  rilis terpisah karena narasinya berlisensi CC BY-NC-SA 4.0 dan lapisan bangunnya GPL-2.0
  ([README_RELEASE.md](README_RELEASE.md)).

Struktur repositori:

- `docs/`: pembaca HTML lengkap (GitHub Pages);
- `source/id-ID/` dan `backend/`: sumber LaTeX, lokalisasi Bahasa Indonesia, dan backend dari tahap produksi awal;
- `output/`: pembaca Unit Produksi 001;
- `00_control/`: otoritas, keputusan, hak, dan bukti build/QA; `scripts/`: build dan pemeriksaan struktural.

Sumber lengkap kursus, termasuk `companion/id-ID/` (pendamping enam unit), `solutions/id-ID/` (solusi, penguasaan,
pemeriksaan, dan capstone), dan `accessible/id-ID/` (pembaca HTML dan EPUB), ada di paket sumber/backend rilis kursus
lengkap.

Paket sumber/backend tidak memuat sampul, font P22 yang hak pakainya terbatas, `mppics/macros.mp` yang provenance
lisensinya belum cukup, log mentah, cache, jalur lokal, atau kredensial; rinciannya ada di
`00_control/RIGHTS_AND_COMPONENTS.md`.

## Sumber dan atribusi

- Anton Petrunin, *Euclidean Plane and Its Relatives: A Minimalist Introduction*: [laman penulis](https://anton-petrunin.github.io/birkhoff/),
  [repositori sumber](https://github.com/anton-petrunin/birkhoff) (commit `0b0858e1e985f4c8dadbb6075ae9e095cd4a8981`,
  tree `4c931765feb8e83b77b079e618b994a74efa5cf3`), arXiv `1302.1630v25`.
- Edisi ini merupakan karya turunan independen dan tidak disahkan oleh penulis sumber.

## Hak

Terjemahan kursus utama dan volume solusi Bab 1–20, yang memuat soal-soal buku, tersedia menurut
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), mengikuti karya asli; atribusi dan ShareAlike tetap
wajib. Butir uji penguasaan dalam volume itu yang merupakan soal baru, bukan pernyataan ulang latihan Petrunin,
beserta kunci dan rubriknya, ditulis oleh AI dan didedikasikan ke domain publik dengan CC0 1.0. Pendamping enam unit
beserta solusi dan bahan penguasaannya, empat pemeriksaan kumulatif, dua capstone, dan suplemen luring dalam pembaca
HTML ditulis oleh AI dan didedikasikan ke domain publik dengan
[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Hak komponen lain tidak digeneralisasi. Lihat
[LICENSE.md](LICENSE.md).