# Kojo Admin (CMS)

Halaman statis satu file: `index.html`. Tanpa build step, tanpa backend sendiri —
semua operasi lewat Supabase Auth + RPC admin (`admin_*`), dengan allowlist
tabel `app_admins` (seed: `podelz@gmail.com`).

## Menjalankan

```bash
cd admin
python3 -m http.server 8787
```

Buka http://localhost:8787 lalu login dengan email admin + kata sandi akun
Supabase-nya.

Bisa juga di-deploy sebagai situs statis (Vercel/Netlify/Cloudflare Pages/GitHub
Pages) atau dibuka langsung sebagai `file://` — supabase-js dimuat dari CDN dan
request-nya ke API Supabase, jadi tidak butuh origin tertentu. Server lokal tetap
disarankan supaya perilakunya sama dengan produksi (dan agar tidak ada masalah
CORS/`file://` di browser tertentu).

## Isi

| Bagian | RPC / Query |
|---|---|
| Pengaturan Harga & Kuota | `select app_settings` + `admin_update_settings(jsonb)` |
| Daftar Toko | `admin_list_stores_page(p_limit,p_offset,p_search)` (paging 25/halaman, cari nama/email owner), `admin_grant_subscription(uuid,int)` (+7/+30 hari, dengan konfirmasi), `admin_revoke_subscription(uuid)` |
| Kredit Toko Ekstra | `admin_grant_extra_store_credit(email)` + `admin_list_extra_store_credits(p_limit,p_offset,p_search)` (daftar kredit: email, sumber, status Tersedia/Terpakai/Dibatalkan, toko pemakai), `admin_cancel_extra_store_credit(id)` (batalkan kredit yang belum dipakai) |
| Gerbang login | `admin_me()` — dipanggil setelah `signInWithPassword`; false ⇒ langsung sign out |

Semua RPC admin memeriksa ulang email pemanggil ke `app_admins` di server, jadi
mengubah HTML tidak menambah hak akses. Tabel `app_admins`, `iap_purchases`, dan
`store_creation_credits` tidak bisa dibaca/ditulis klien sama sekali.

## Menambah admin

Lewat SQL (SQL editor Supabase):

```sql
insert into public.app_admins (email) values ('admin2@contoh.com')
on conflict (email) do nothing;
```

## Catatan

- Harga ditampilkan sebagai Rupiah di bawah setiap input (format `id-ID`).
- "Cabut" meminta konfirmasi dan langsung menyetel `expires_at = now()`.
- Kredit toko ekstra hanya bisa diberikan ke email yang sudah punya akun
  (dicari di `auth.users`); kalau belum terdaftar, muncul pesan error.
- Menonaktifkan "Paywall aktif" membuka semua fitur tanpa langganan — pakai
  hanya untuk uji coba.
- Daftar toko & daftar kredit memakai paging server-side (25 per halaman, cari via
  kotak pencarian). Status langganan yang lewat masa berlaku ditampilkan
  **Kadaluarsa**.
- Tombol +7/+30 hari dan "Beri kredit" meminta konfirmasi; penambahan hari tidak
  bisa dibatalkan. Kredit toko ekstra yang **belum dipakai** bisa dibatalkan
  (tidak bisa dipakai lagi); kredit yang sudah dipakai toko tidak bisa dibatalkan.
