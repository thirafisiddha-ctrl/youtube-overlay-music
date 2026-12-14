# YouTube Overlay Studio - Music Library

Private repo. Isi lagu No Copyright yang diunduh aplikasi lewat gateway (Cloudflare Worker).
Jangan diubah manual: `manifest.json` dibuat oleh `tools/music/build-manifest.js` di repo aplikasi
(`node tools/music/build-manifest.js --stage <folder>`), lalu commit hasilnya ke sini.

Struktur: `manifest.json` + `packs/<Nama Pack>/<Judul>.mp3`
