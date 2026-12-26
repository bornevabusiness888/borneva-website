# Website Borneva (borneva.id)

Website statis satu file untuk GitHub Pages.

1. Buat repository public, misalnya `borneva-website`.
2. Add file > Upload files: `index.html`, `CNAME`, `README.md` dan folder `images`, lalu Commit.
3. Settings > Pages > Source: Deploy from a branch > `main` / `(root)` > Save.
4. Di pengelola DNS domain, tambahkan:

| Type | Name | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | USERNAME.github.io |

5. Settings > Pages: pastikan Custom domain `borneva.id`, lalu centang Enforce HTTPS.

Nomor WhatsApp: edit `const WA_NUMBER=""` di `index.html` (contoh `62812xxxxxxx`).

Foto yang masih perlu ditambahkan ke folder `images` (nama harus sama persis):
`cocopeat.jpg`
