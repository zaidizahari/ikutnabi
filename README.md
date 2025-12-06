
# Bulugh al‑Maram — Amalan Nabi (Cloudflare Pages)

App full‑stack (Next.js + Cloudflare Pages Functions + D1) untuk mencari amalan Nabi ﷺ berdasar Bulugh al‑Maram. Pengguna taip amalan (cth: "puasa") → app senaraikan hadith berkaitan + ringkasan BM (para‑frasa) + pautan rujukan.

## Jalankan Lokal
```bash
pnpm install
pnpm dev
```

## ETL Data
1) Letak JSON sumber di `data/sources/bulugh_al_maram.json` (rujuk repo hadith-json).
2) Jana SQL import:
```bash
pnpm etl
```

## D1: Cipta & Import (CLI Wrangler)
```bash
# Cipta D1
npx wrangler d1 create bulugh-db

# Skema
npx wrangler d1 execute bulugh-db --remote --file=./db/schema.sql

# Import data
npx wrangler d1 execute bulugh-db --remote --file=./db/import.sql
```

## Deploy ke Cloudflare Pages (GitHub)
- Connect repo → pilih **Framework: Next.js**.
- Build command: `npx @cloudflare/next-on-pages@1`
- Output dir: `.vercel/output/static`
- Tambah env: `NODE_VERSION=18`
- **Settings → Functions → Bindings**: tambah D1 binding `DB` menunjuk ke `bulugh-db`.

## Etika Kandungan
- Simpan **matn Arab** (warisan klasik) + metadata.
- **Terjemahan moden berlesen** jangan disalin; guna **ringkasan BM** para‑frasa anda dan **pautkan** ke sumber.

## Rujukan
- Cloudflare Pages Functions & bindings: https://developers.cloudflare.com/pages/functions/
- Next.js di Cloudflare Pages (Edge): https://www.npmjs.com/package/@cloudflare/next-on-pages
- D1 (SQL + FTS5): https://developers.cloudflare.com/d1/sql-api/sql-statements/
- Bulugh al‑Maram (struktur kitab): https://sunnah.com/bulugh
- Dataset JSON: https://github.com/AhmedBaset/hadith-json
