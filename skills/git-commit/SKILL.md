---
name: git-commit
description: Enforce a safe, verified, staged per-module git commit and push workflow (pre-commit checks, secret scanning, atomic module commits, clean single-line commit messages, and branch safety). MUST be read before running git commit or git push.
---

# Git Commit & Push Workflow (Universal)

Pastikan setiap proses `git commit` dan `git push` berjalan aman, terverifikasi, dan bertahap per modul di stack atau repositori mana pun.

## 1. Verifikasi Sebelum Commit

- **Cek & jalankan pemeriksaan proyek** yang relevan dengan tech stack repositori:
  - Jalankan codegen/build jika menyentuh file yang membutuhkan generator (misalnya ORM, serializer, router, atau schema).
  - Jalankan linter/static analysis dan pastikan bersih.
  - Jalankan formatter sesuai standar proyek.
  - Jalankan test suite dan pastikan semua lulus.
- **Periksa data sensitif sebelum staging/commit (`git diff --cached`):**
  - Pastikan tidak ada credential, API key, signing key, token, file `.env`, atau data sensitif lain yang ikut ter-stage, terutama pada repositori publik.

## 2. Commit Bertahap per Module (Atomic Commits)

- Pisahkan commit berdasarkan module atau layer logis (misalnya `dependencies/config`, `core/shared`, `ui/theme`, `features/<nama>`, `tests`, `docs`).
- Hindari menggabungkan perubahan lintas banyak module yang tidak saling terkait ke dalam satu commit besar.

## 3. Format & Gaya Commit Message

- **Format:** `<type>: <deskripsi singkat>` (tanpa scope `(...)`, cukup single-line).
- **Bahasa & gaya:** Bahasa Inggris, huruf kecil (*lowercase*) di awal deskripsi setelah `:`, menggunakan kata kerja imperatif (`add`, `create`, `implement`, `use`, `update`, `change`, `remove`, `rename`, `tidy up`).
- **Daftar `type`:**
  - `feat:` — fitur, komponen, halaman, atau service baru
  - `refactor:` — penyesuaian kode/UI, pemindahan file, update state/skema/model, pembersihan kode
  - `fix:` — perbaikan bug, logic, layout, atau error
  - `chore:` — penambahan/upgrade library, konfigurasi env, CI, atau tooling
  - `docs:` — dokumentasi (`AGENTS.md`, `ROADMAP.md`, `README`, changelog)
  - `style:` — penyesuaian formatting/style tanpa ubah logic

## 4. Aturan Branch & Push

- Cek branch aktif sebelum push (`git status` / `git branch`) agar tidak salah target branch.
- Ikuti konvensi branch & alur PR/CI yang tertulis di `AGENTS.md` atau `CONTRIBUTING.md` repositori jika ada (default: kerjakan fitur di branch fitur `feat/<nama-fitur>` dari branch utama/integrasi, lalu integrasikan lewat PR).
- Push ke remote sesuai branch aktif (`git push origin <branch>` atau `git push -u origin <branch>` untuk branch baru), lalu pastikan working tree bersih (`git status`).
