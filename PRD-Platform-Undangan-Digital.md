# PRD — Platform Self-Service Undangan Digital Pernikahan Indonesia

**Status:** Draft v1.0  
**Target rilis:** MVP dalam 12–16 minggu  
**Stack wajib:** Next.js, PostgreSQL, Prisma ORM, NextAuth, Supabase Storage, Midtrans Snap

## 1. Executive Summary

### Problem Statement

Pasangan dan wedding organizer (WO) di Indonesia membutuhkan undangan digital yang bukan hanya menarik secara visual, tetapi juga membantu mengoperasikan acara: mengelola RSVP, memantau kebutuhan catering, berkolaborasi, dan memahami kehadiran tamu. Produk yang ada cenderung menawarkan template kaku, RSVP dangkal, serta halaman berat untuk jaringan 4G.

### Proposed Solution

Membangun platform self-service untuk memilih template, membuat, mengedit, dan menerbitkan undangan pernikahan pada slug publik. Diferensiasi utama MVP adalah RSVP yang dapat ditindaklanjuti (status kehadiran, jumlah pendamping, pilihan sesi akad/resepsi, dan rekap catering) serta pengalaman publik yang ringan di jaringan 4G; desain template tetap dikurasi dan theming-nya dikunci oleh admin template.

### Success Criteria

Dalam 3–6 bulan sejak peluncuran:

- 300–500 undangan dibuat dan 150–250 pelanggan B2C berbayar pada bulan ke-3; 1.500–2.500 undangan dan 800–1.200 pelanggan berbayar pada bulan ke-6.
- GMV B2C mencapai Rp30–50 juta pada bulan ke-3 dan Rp150–250 juta pada bulan ke-6, dengan evaluasi yang disesuaikan terhadap musim pernikahan (termasuk Suro/Muharram).
- Konversi pengguna Free ke paket berbayar mencapai 25–30% pada cohort yang menerbitkan undangan.
- ≥95% halaman undangan publik mencapai Largest Contentful Paint ≤2,5 detik pada koneksi 4G simulasi dan perangkat mobile kelas menengah.
- ≥90% undangan aktif memiliki minimal satu RSVP; rekap RSVP dan catering tersedia ≤60 detik setelah RSVP tersimpan.

## 2. User Experience & Functionality

### User Personas

- **Pasangan pengantin:** membuat undangan sendiri dengan waktu terbatas dan membutuhkan informasi acara serta tamu yang rapi.
- **Admin pasangan/keluarga:** membantu mengisi konten dan memantau RSVP tanpa perlu berbagi kata sandi.
- **Wedding organizer (fase berikutnya):** mengelola undangan beberapa klien, menerima bagi hasil, dan membutuhkan ringkasan tamu untuk operasional acara.
- **Tamu undangan:** membuka tautan cepat di ponsel, mengetahui acara, mengirim RSVP/ucapan, dan melihat pilihan hadiah.
- **Admin platform:** mengelola kategori, template, aturan tema, dan kualitas katalog.

### User Stories & Acceptance Criteria

#### US-01 — Autentikasi akun

Sebagai calon pelanggan, saya ingin mendaftar, masuk, memverifikasi email, dan mereset kata sandi agar akun dan undangan saya aman.

- Pendaftaran email/kata sandi membuat akun berstatus `unverified` dan mengirim tautan verifikasi yang kedaluwarsa dalam 24 jam.
- Pengguna tidak dapat checkout atau menerbitkan undangan sampai email terverifikasi; pengguna tetap dapat menyimpan draft.
- Sign in menolak kredensial salah tanpa mengungkap apakah email terdaftar.
- Lupa kata sandi mengirim token sekali pakai yang kedaluwarsa dalam 60 menit; token menjadi tidak valid setelah dipakai.
- Password minimal 8 karakter; password tidak pernah disimpan atau ditulis ke log dalam bentuk plaintext.

#### US-02 — Paket dan checkout

Sebagai pelanggan, saya ingin melihat limit paket dan membayar dengan Midtrans Snap agar undangan dapat memakai fitur sesuai kebutuhan acara.

- Paket Free, Basic, Premium, dan Ultimate/WO ditampilkan dengan harga, limit tamu, limit undangan, fitur, dan masa aktif yang jelas.
- Konfigurasi awal: Free Rp0/30 tamu/30 hari/watermark/**maksimal satu undangan digital per akun**; Basic Rp49–75 ribu/150 tamu/90 hari; Premium Rp129–179 ribu/500 tamu/6 bulan; Ultimate/WO mulai Rp249 ribu dengan multi-admin dan opsi tanpa limit tamu.
- Pengguna Free hanya dapat membuat satu undangan digital selama akun tersebut ada, termasuk bila undangan di-unpublish atau masa aktifnya berakhir. Untuk membuat undangan kedua, pengguna harus beralih ke paket berbayar.
- Sistem menolak pembuatan atau publikasi undangan baru ketika limit undangan paket sudah tercapai.
- Checkout menghasilkan transaksi Midtrans Snap dengan `order_id` unik; paket hanya aktif setelah webhook pembayaran tervalidasi.
- Webhook diproses idempoten, diverifikasi dengan signature Midtrans, dan tidak mempercayai status dari redirect browser.
- Pembayaran gagal, tertunda, kedaluwarsa, dan sukses memiliki status yang terlihat di dashboard.

#### US-03 — Katalog dan pembuatan undangan

Sebagai pasangan, saya ingin memilih template berdasarkan kategori lalu membuat undangan agar dapat mulai mengisi konten tanpa kemampuan desain.

- Katalog memuat kategori, thumbnail, nama template, dan preview responsif.
- Pengguna dapat membuat draft dari template yang tersedia pada paketnya.
- Setiap undangan memiliki slug publik unik; slug hanya berisi huruf kecil, angka, dan tanda hubung.
- Jika slug sudah dipakai, sistem menolak penyimpanan dan menawarkan pengguna memilih slug lain.
- Draft tidak dapat diakses publik; tombol Publish memvalidasi konten wajib dan mengubah status ke `published`.
- Unpublish menarik halaman publik tanpa menghapus data undangan.

#### US-04 — Editor konten dan acara ganda

Sebagai pasangan, saya ingin mengedit detail akad dan resepsi, galeri, cerita, hadiah, serta countdown agar undangan memuat seluruh informasi acara.

- Editor mendukung nol sampai dua sesi acara: Akad dan Resepsi; setiap sesi memiliki judul, tanggal/waktu, zona waktu WIB, lokasi, alamat, URL peta, dan catatan opsional.
- Publish mensyaratkan minimal nama pasangan, foto/hero yang diwajibkan template, dan minimal satu sesi acara dengan waktu dan lokasi.
- Galeri mendukung gambar JPEG/PNG/WebP; tiap file divalidasi ukuran dan tipe, dioptimalkan, serta disajikan dari Supabase Storage.
- Love Story mendukung daftar kronologis berisi tanggal opsional, judul, dan deskripsi.
- Info hadiah digital mendukung rekening/e-wallet, nama penerima, nomor/ID, instruksi, dan gambar QR opsional.
- Countdown menampilkan waktu menuju acara terdekat yang akan datang; setelah seluruh acara lewat, countdown tidak menampilkan nilai negatif.

#### US-05 — RSVP dan rekap operasional

Sebagai penyelenggara, saya ingin melihat RSVP dan estimasi catering secara hampir real-time agar bisa mengambil keputusan operasional.

- Halaman publik menawarkan RSVP untuk hadir, tidak hadir, atau masih ragu; tamu dapat memasukkan nama, nomor WhatsApp opsional, jumlah kehadiran, sesi yang dihadiri, dan catatan.
- Validasi jumlah kehadiran mengikuti limit paket/kapasitas undangan; perubahan RSVP memperbarui agregat secara atomik.
- Dashboard menampilkan total per status, total orang hadir, breakdown per sesi, serta estimasi catering berdasarkan total orang hadir.
- Tampilan rekap tersedia maksimal 60 detik setelah pengiriman RSVP dan dapat diekspor CSV pada paket Premium ke atas.
- Form RSVP melindungi spam dengan rate limit, honeypot, dan CAPTCHA adaptif bila pola penyalahgunaan terdeteksi.

#### US-06 — Halaman publik dan Wall of Wishes

Sebagai tamu, saya ingin membuka undangan yang cepat dan mengirim ucapan agar dapat berpartisipasi tanpa membuat akun.

- Halaman publik desktop-responsive dengan prioritas pengalaman mobile; konten inti tetap terbaca tanpa JavaScript penuh.
- Aset media di-lazy-load; audio, jika didukung template, tidak autoplay dengan suara dan tidak memblokir render.
- Wall of Wishes menerima nama, ucapan, dan status hadir opsional; entri baru ditampilkan publik setelah lolos moderasi otomatis dasar.
- Pemilik undangan dapat menyembunyikan atau menampilkan kembali ucapan; audit mencatat tindakan moderasi.
- Halaman publik hanya dapat diindeks mesin pencari jika pemilik memilih opsi indexing; default adalah `noindex`.

#### US-07 — Theming template terkunci

Sebagai admin platform, saya ingin menentukan palet dan token visual per template agar kualitas desain terjaga.

- Setiap template memiliki `theme_config` tervalidasi (warna, tipografi, spacing, varian komponen yang diizinkan).
- Editor undangan tidak menyediakan kontrol untuk mengubah `theme_config`, CSS kustom, font, atau warna template.
- Renderer publik hanya menggunakan konfigurasi tema dari versi template yang telah dipublikasikan admin.
- Perubahan konfigurasi template tidak mengubah undangan yang telah dipublikasikan tanpa proses migrasi/versi eksplisit.

#### US-08 — Admin katalog

Sebagai admin platform, saya ingin CRUD kategori dan template agar katalog dapat dikelola tanpa deployment aplikasi.

- Hanya pengguna dengan role `admin` yang dapat membuka panel admin dan API admin.
- Admin dapat membuat, mengubah, mengarsipkan, dan mengurutkan kategori.
- Admin dapat membuat draft template, mengunggah thumbnail/aset, mengatur paket minimum, theme config, serta mempublikasikan versi template.
- Template yang masih digunakan tidak dapat dihapus permanen; admin hanya dapat mengarsipkannya.
- Perubahan admin mencatat aktor, waktu, tipe entitas, dan nilai sebelum/sesudah yang aman untuk diaudit.

#### US-09 — Kolaborasi multi-admin (fase 1.1)

Sebagai pasangan, saya ingin mengundang pasangan/keluarga/WO sebagai kolaborator agar tidak perlu berbagi akun.

- Owner dapat memberi role `editor` atau `viewer` pada email terverifikasi.
- Editor dapat mengubah konten tetapi tidak mengelola pembayaran, plan, atau kepemilikan.
- Viewer hanya dapat melihat dashboard dan rekap; paket Ultimate/WO menjadi syarat multi-admin.

### Non-Goals

- Marketplace vendor, booking WO, atau CRM vendor penuh.
- Pemrosesan/penahanan dana amplop digital atau payment gateway untuk hadiah tamu pada MVP; hanya informasi rekening/e-wallet/QRIS milik penerima.
- Kustom CSS, upload font, atau override warna oleh end user.
- Aplikasi mobile native.
- Undangan multi-bahasa, custom maps pin, cetak QR fisik, custom domain, dan white-label pada MVP (direncanakan sebagai add-on/fase lanjutan).
- Reminder WhatsApp terintegrasi pada MVP; desain data harus siap untuk provider WA pada fase 1.1.

## 3. AI System Requirements (If Applicable)

Tidak ada fitur AI pada MVP. Tidak ada model, prompt, atau evaluasi AI yang diperlukan. Moderasi Wall of Wishes awal menggunakan filter kata, rate limit, dan review pemilik; keputusan memakai layanan moderasi AI harus melalui PRD tambahan serta evaluasi false-positive/false-negative.

## 4. Technical Specifications

### Architecture Overview

```text
Browser (dashboard / halaman publik / admin)
             │
       Next.js (App Router)
   ┌─────────┼──────────┐
NextAuth   Route handlers   Server rendering / cache
   │             │                  │
Email provider  PostgreSQL          Supabase Storage CDN
                 │
          Midtrans Snap + signed webhook
```

- **Next.js:** App Router dengan Server Components untuk katalog dan halaman undangan publik; Client Components hanya untuk editor, RSVP, wishes, dan checkout.
- **PostgreSQL + Prisma ORM:** PostgreSQL adalah sumber data utama untuk identitas aplikasi, undangan, konten, paket, transaksi, RSVP, wishes, dan audit log. Prisma menyediakan schema, migration versioned, type-safe query client, dan akses transaksi untuk webhook pembayaran serta agregasi RSVP.
- **NextAuth:** autentikasi Credentials Provider berbasis email/kata sandi, session aman berbasis database, token verifikasi email dan reset password. Gunakan Prisma Adapter yang kompatibel dengan versi NextAuth yang dipilih.
- **Supabase Storage:** bucket privat untuk upload mentah dan bucket/public delivery terkontrol untuk aset undangan. Akses unggah memakai signed upload URL; validasi dilakukan server-side sebelum aset direferensikan konten.
- **Midtrans:** server membuat Snap transaction; webhook server-to-server menjadi sumber kebenaran pembayaran dan mengaktifkan entitlement langganan.

### Core Data Model

| Entitas | Atribut penting |
|---|---|
| `users` | id, email unik, password_hash, email_verified_at, role |
| `plans` | id, code, price_idr, invitation_limit, limit_scope (`lifetime`/`active`), guest_limit, active_days, feature_flags |
| `subscriptions` | user_id, plan_id, status, starts_at, expires_at, entitlement_snapshot |
| `payments` | id, user_id, midtrans_order_id unik, gross_amount, status, raw_webhook_ref |
| `categories` | id, name, slug unik, sort_order, archived_at |
| `templates` / `template_versions` | template_id, category_id, status, required_plan, schema_version, theme_config, renderer_key |
| `invitations` | id, owner_id, template_version_id, slug unik, status, published_at, expires_at, content_json |
| `invitation_members` | invitation_id, user_id, role |
| `rsvps` | invitation_id, guest token/identity, attendance_status, party_size, sessions, submitted_at |
| `wishes` | invitation_id, name, message, moderation_status, hidden_at |
| `media_assets` | id, owner_id, storage_path, mime_type, byte_size, scan_status |
| `audit_logs` | actor_id, entity_type, entity_id, action, metadata, created_at |

`content_json` harus divalidasi terhadap JSON Schema per `template_version`; renderer tidak boleh mengonsumsi field bebas. `theme_config` bersifat immutable pada invitation dan direferensikan melalui versi template.

### Integration Points

- **Email:** provider transactional (TBD) untuk verifikasi, reset password, undangan kolaborator, dan notifikasi status pembayaran. Kirim secara asinkron dengan retry dan dead-letter logging.
- **Midtrans Snap:** endpoint membuat token transaksi setelah user dan plan tervalidasi. Endpoint webhook menerima status, melakukan validasi signature, deduplikasi `order_id`, lalu memperbarui payment dan subscription dalam transaksi database.
- **Supabase Storage:** kebijakan bucket mencegah public write; service key tidak pernah dikirim ke browser. File diunggah via URL bertanda tangan dan dibatasi tipe/ukuran.
- **Analytics produk:** event server-side minimum: `signup_completed`, `email_verified`, `template_previewed`, `invitation_created`, `invitation_published`, `checkout_started`, `payment_succeeded`, `rsvp_submitted`, dan `wish_submitted`. Penyedia analytics: TBD.

### Performance, Accessibility, and Reliability

- P95 TTFB halaman undangan cached ≤800 ms dari region target Indonesia; P95 API write RSVP ≤1,5 detik pada beban target MVP.
- LCP p75 mobile ≤2,5 detik dan CLS ≤0,1 pada template rilis. Uji dengan throttling 4G dan perangkat kelas menengah.
- Gambar memakai ukuran responsif, WebP/AVIF jika kompatibel, batas ukuran unggah yang terdokumentasi, dan lazy loading di bawah fold.
- Halaman publik memenuhi WCAG 2.1 AA untuk kontras, navigasi keyboard, label formulir, dan alternatif teks aset yang relevan.
- Backup PostgreSQL harian dengan retensi minimum 30 hari; uji pemulihan sebelum rilis publik. Target ketersediaan MVP 99,5% per bulan, tidak termasuk downtime provider pihak ketiga.

### Security & Privacy

- Password memakai Argon2id atau bcrypt dengan parameter yang direkomendasikan library; session cookie `HttpOnly`, `Secure`, `SameSite=Lax` minimal.
- Terapkan RBAC dan pemeriksaan kepemilikan di semua route handler/server action; jangan hanya menyembunyikan kontrol di UI.
- Rate limit pada autentikasi, reset password, RSVP, wishes, dan pembuatan checkout. Lindungi dari CSRF, XSS, injection, open redirect, dan upload file berbahaya.
- Minimalkan PII tamu: nomor WhatsApp opsional, jelaskan tujuan pemakaian, dan batasi akses hanya owner/member yang berwenang. Jangan tampilkan nomor telepon ke publik.
- Sediakan kebijakan privasi, persetujuan pemrosesan data saat RSVP, dan mekanisme penghapusan/ekspor data yang memenuhi kebutuhan PDP Indonesia setelah penilaian legal.
- Simpan rahasia Midtrans, SMTP, database, dan Supabase hanya di server-side secret manager/environment variables; redaksi PII dan secret dari log.

### Testing & Release Gates

- Unit test: validator konten, perhitungan entitlement/masa aktif/limit satu undangan Free, rekap RSVP, slug, dan pemetaan status webhook.
- Integration test: signup-verification-reset, checkout sampai webhook idempoten, RBAC admin/member, upload signed URL, publish/unpublish, RSVP/wish moderation.
- E2E: alur pengguna Free dan Premium dari signup hingga halaman publik di viewport mobile dan desktop.
- Contract test: payload/validasi signature Midtrans menggunakan sandbox dan fixture status transaksi.
- Security test sebelum go-live: dependency scan, authorization test pada semua resource ID, dan verifikasi tidak ada secret pada client bundle.
- Release gate: 100% test kritis lulus, tidak ada kerentanan high/critical terbuka, dan semua template publik lulus performance/accessibility budget.

## 5. Risks & Roadmap

### Phased Rollout

| Fase | Cakupan | Kriteria keluar |
|---|---|---|
| **MVP (12–16 minggu)** | Auth, verifikasi/reset, katalog & admin template/kategori, draft-editor-publish, akad/resepsi, galeri, love story, hadiah digital, countdown, halaman publik ringan, Wall of Wishes, RSVP+rekap dasar, tier Free/Basic/Premium, Midtrans Snap | Beta tertutup dapat membuat dan menerbitkan undangan, pembayaran tervalidasi webhook, serta rekap RSVP akurat pada test acceptance. |
| **v1.1** | Multi-admin, export CSV, analytics dashboard, reminder WhatsApp, add-on (QR cetak, custom map pin, multi-bahasa), eksperimen funnel dan pricing | ≥25% konversi cohort publish dan KPI performa publik tercapai selama 4 minggu berturut-turut. |
| **v2.0** | Workspace WO, paket/white-label B2B2C, revenue share 20–30%, custom domain, analytics pasca-acara lebih lengkap, segmentasi tamu | 40–60 partner aktif atau validasi demand yang setara; operasi komisi dan dukungan partner siap. |

### Technical Risks

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Webhook Midtrans terlambat/duplikat | Entitlement salah atau pelanggan belum aktif | Signature verification, idempotency key, state machine payment, reconciliation job. |
| Lonjakan trafik saat hari-H | Halaman lambat atau RSVP gagal | Cache halaman publik, CDN aset, endpoint RSVP ringan, load test sebelum kampanye. |
| Media besar dan template berat | Gagal memenuhi target 4G | Performance budget per template, image optimization, larangan autoplay audio, QA Lighthouse. |
| Spam/pelecehan pada RSVP dan wishes | Biaya moderasi dan pengalaman buruk | Rate limit, honeypot, CAPTCHA adaptif, moderasi pemilik dan audit log. |
| Kebocoran PII/akses lintas undangan | Risiko privasi dan hukum | RBAC server-side, signed URL, privacy review, testing otorisasi otomatis. |
| Ambiguitas regulasi amplop digital | Risiko kepatuhan bila memproses dana | MVP hanya menampilkan instruksi pembayaran; tinjauan legal dan partner berizin sebelum gateway hadiah. |
| Kebutuhan WO memperluas scope terlalu dini | MVP terlambat | Validasi B2C dahulu; workspace/white-label dibatasi v2.0. |

### Open Decisions

- Konfirmasi positioning komersial utama saat launch: B2C direct atau pilot B2B2C dengan WO; produk MVP mendukung B2C dan tidak memasukkan portal WO penuh.
- Terapkan limit Free sebagai satu undangan sepanjang umur akun; untuk paket berbayar, definisikan `jumlah undangan aktif` sebagai halaman berstatus `published` dan belum expired, bukan jumlah penerima.
- Pilih provider email dan analytics sesuai anggaran serta persyaratan data residency.
- Definisikan kebijakan retensi konten dan akses halaman setelah masa aktif berakhir (disarankan: halaman dinonaktifkan, data disimpan 30 hari sebelum penghapusan terjadwal dengan notifikasi).
