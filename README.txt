MDT AUDIT TRACKER - PAKET NETLIFY
=================================
Struktur (jangan diubah):
  package.json
  netlify.toml
  public/index.html
  netlify/functions/api.mjs   <- backend + database (Netlify Blobs, gratis, bawaan Netlify)
Tanpa password aplikasi: siapa pun yang bisa membuka situs langsung masuk.

CARA DEPLOY (via GitHub, paling mudah):
1. Daftar github.com -> New repository (mis. "mdt-tracker") -> Create.
2. Klik "uploading an existing file", seret SELURUH ISI folder ini
   (package.json, netlify.toml, folder public, folder netlify), lalu Commit.
3. Daftar app.netlify.com (login dengan GitHub) -> Add new site -> Import an existing project
   -> GitHub -> pilih repo -> Deploy (pengaturan terbaca otomatis dari netlify.toml).
4. Tunggu status "Published", lalu buka link .netlify.app.
5. Import data lama: download CSV tab ACTIVE_NEW FORMAT, klik "Import CSV" di web.

