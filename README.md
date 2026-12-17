# YANZ STORE — Next.js

Website katalog dan formulir konsultasi layanan game, dibuat dengan Next.js App Router.

## Menjalankan di komputer / Termux

1. Install Node.js versi LTS.
2. Ekstrak folder project.
3. Jalankan:

```bash
npm install
cp .env.example .env.local
npm run dev
```

4. Buka `http://localhost:3000`.

## Aktifkan WhatsApp admin

Buka `.env.local`, lalu isi nomor admin dalam format internasional tanpa `+`, spasi, atau tanda baca:

```env
NEXT_PUBLIC_WHATSAPP_NUMBER=628xxxxxxxxxx
```

Di Vercel, masukkan variabel yang sama melalui **Project → Settings → Environment Variables**, lalu lakukan redeploy.

## Deploy ke GitHub dan Vercel

1. Buat repository baru di GitHub, misalnya `yanz-store`.
2. Upload/push semua file project ini ke repository.
3. Masuk ke Vercel dan pilih **Add New → Project**.
4. Import repository `yanz-store`.
5. Framework akan terdeteksi sebagai Next.js. Build command: `npm run build`.
6. Tambahkan `NEXT_PUBLIC_WHATSAPP_NUMBER` di Environment Variables.
7. Klik Deploy.

## Struktur

- `app/page.jsx` — halaman utama dan formulir konsultasi.
- `app/globals.css` — desain responsif hitam dan emas.
- `app/api/orders/route.js` — validasi permintaan dan pembuatan ID konsultasi.
- `package.json` — dependensi dan perintah project.
- `vercel.json` — konfigurasi deployment Vercel.

## Catatan sebelum dipakai

- Harga layanan masih perlu kamu isi/konfirmasi; website tidak menampilkan harga palsu.
- Form saat ini belum terhubung database dan belum menerima pembayaran otomatis.
- Jangan meminta atau menyimpan password, OTP, PIN, atau kode pemulihan akun pelanggan.
- Pastikan layanan yang ditawarkan sesuai aturan game dan ketentuan platform terkait.
