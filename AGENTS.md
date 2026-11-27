# Aturan Wajib Fork `Nyuuk/kiri`

Dokumen ini mengikat seluruh **AI agent** dan **developer** yang bekerja di repository `Nyuuk/kiri`.

## 1. DILARANG BUILD ATAU TEST DI LOKAL

- **DILARANG KERAS** menjalankan `cargo build`, `cargo check`, `cargo test`, `cargo xtask`, `docker`, atau unit/integration test apa pun di mesin lokal.
- Mesin lokal hanya digunakan untuk membaca kode, mengedit file, memeriksa diff, dan operasi `git` / `gh`.

## 2. SEMUA VALIDASI & RELEASE WAJIB DI GITHUB ACTIONS

Semua kompilasi, pengujian, packaging (`.dmg` & `.tar.gz`), dan publikasi release **WAJIB** dilakukan melalui GitHub Actions workflow `.github/workflows/fork-release.yml`.

### Flow Wajib (Goal Mode)

1. Edit kode secara lokal.
2. `git add` & `git commit` perubahan.
3. `git push origin main` (atau push tag `v*`).
4. Pantau workflow `.github/workflows/fork-release.yml` menggunakan GitHub CLI:
   ```bash
   gh run list --workflow fork-release.yml --limit 5
   gh run watch <run-id>
   gh run view <run-id> --log-failed
   ```
5. Jika ada job yang gagal: baca log error via `gh run view --log-failed`, perbaiki kode secara lokal, `git commit`, lalu `git push` lagi.
6. Ulangi hingga **seluruh job HIJAU** (`validate-linux`, `build-guest-arm64`, `build-macos-arm64`, `release`) dan **GitHub Release** terbit otomatis lengkap dengan paket `.dmg`, `.tar.gz`, dan `SHA256SUMS.txt`.

## 3. SECURITY INVARIANTS FORK `Nyuuk/kiri`

Fitur-fitur telemetry/cloud/remote upstream berikut **WAJIB tetap hard-disabled** di seluruh target OS:

1. **Kiri Share**:
   - `crates/kiri/src/share.rs`
   - `crates/kiri/src/ui/sharing.rs`
2. **Auto-update**:
   - `crates/kiri/src/update.rs`
   - `crates/kiri-win/src/update.rs`
3. **Crash & Diagnostic Upload**:
   - `crates/kiri/src/diag/report.rs`
   - `crates/kiri-win/src/diag.rs`

### Larangan Koneksi Outgoing Upstream

- **DILARANG** mengaktifkan atau menambahkan kembali koneksi outgoing ke:
  - `edge.runkiri.com`
  - `*.runkiri.cloud`
  - `download.runkiri.com`
  - `runkiri.com`
- Job `validate-linux` di `.github/workflows/fork-release.yml` menjalankan step **Security Outbound Guardrail** untuk memverifikasi marker `Nyuuk/kiri` serta memastikan tidak ada endpoint aktif ke `edge.runkiri.com` / `download.runkiri.com`.

### Audit Wajib Saat Sync dari Upstream (`libracoder/kiri`)

Setiap kali melakukan merge/rebase/cherry-pick dari `upstream` (`libracoder/kiri`), **WAJIB** menjalankan audit berikut sebelum `git push`:

```bash
rg "runkiri|http://|https://" crates/ xtask/
```

Pastikan tidak ada regresi yang menghidupkan kembali Kiri Share, auto-update, atau crash/diagnostic upload sebelum mendorong perubahan ke `origin`.
