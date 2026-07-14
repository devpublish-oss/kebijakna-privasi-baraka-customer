# Kebijakan Privasi — Baraka Customer

Halaman statis Kebijakan Privasi untuk aplikasi **Baraka Customer (Baraka Express)**.

## URL setelah deploy

Repo: [devpublish-oss/kebijakna-privasi-baraka-customer](https://github.com/devpublish-oss/kebijakna-privasi-baraka-customer)

```
https://devpublish-oss.github.io/kebijakna-privasi-baraka-customer/
```

Gunakan URL tersebut di Google Play Console sebagai **Privacy Policy URL**.

## Deploy ke GitHub Pages

1. Repo GitHub: `devpublish-oss/kebijakna-privasi-baraka-customer`
2. Push isi folder ini ke branch `main`:

   ```powershell
   cd "e:\Latihan Koding\Python\Bot Baraka\baraka-customer-kebijakan-privasi"
   git add index.html README.md .gitignore
   git commit -m "Add Baraka Customer privacy policy page"
   git branch -M main
   git remote add origin https://github.com/devpublish-oss/kebijakna-privasi-baraka-customer.git
   git push -u origin main
   ```

3. Di GitHub: **Settings → Pages**
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `(root)`
   - Simpan

4. Tunggu beberapa menit, lalu buka URL GitHub Pages di atas.

## Struktur

| File | Fungsi |
|------|--------|
| `index.html` | Halaman Kebijakan Privasi (konten publik) |
| `README.md` | Panduan deploy |

## Pembaruan konten

Edit `index.html`, commit, dan push. GitHub Pages akan memperbarui situs secara otomatis.
