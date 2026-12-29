# itstako.com

Marketing site for Tako, published as it is by GitHub Pages.

- `index.html`: the public "Çok yakında" (coming soon) page.
- `onizleme/`: the five real pages, hidden for now (noindex, blocked in `robots.txt`, not in the sitemap). Open `https://itstako.com/onizleme/` to preview.
  - `onizleme/index.html` (home), `ozellikler/`, `paketler/`, `hakkimizda/`, `iletisim/`

Each page is a single self-contained HTML file (its CSS is inside it). Edit the file and commit.

To go live: move the contents of `onizleme/` to the root, replace `index.html`, remove the noindex tags and the `Disallow` line, and put the five pages back in `sitemap.xml`. Links inside the pages use the `/onizleme/` prefix and must be changed back.
