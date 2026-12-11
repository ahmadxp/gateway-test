# GoBiz QRIS Gateway

Self-hosted payment gateway untuk merchant GoBiz / GoPay Merchant:
API key sendiri, QRIS dinamis + kode unik, checkout pembeli,
deteksi mutasi GoBiz, dan webhook bertanda tangan.

Versi ini sudah di-bundle: tidak ada `node_modules`, tidak perlu
`npm install`. Cukup jalankan `node server.js` (Node.js >= 18),
lalu buka `/admin` untuk setup pertama.

Env opsional: `PORT` (default 8890), `APP_BASE_URL`, `COOKIE_SECURE`,
`DATA_DIR`, `MASTER_KEY`.

Catatan: jalur ini tidak resmi (memakai sesi dashboard GoBiz milik
merchant sendiri untuk membaca mutasi) dan tidak berafiliasi dengan
GoTo/GoPay/GoBiz. Jangan commit folder `data/` atau file `.env`.
