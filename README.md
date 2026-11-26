# portfolio-source — Terminal Dashboard Portfolio Theme

A dark, terminal/dashboard-styled personal portfolio page. Fully static: one HTML file and one CSS file, no frameworks, no build step, no JavaScript and no external resources.

## Structure

```
portfolio-source/
├── index.html          # The page: edit the block marked "EDIT BELOW"
├── style.css           # All styles (palette in the :root variables at the top)
├── images/             # Favicon set + web manifest
├── vercel.json         # Security headers for Vercel (CSP, HSTS, X-Frame-Options…)
├── LICENSE
├── .gitattributes
└── .gitignore
```

The footer credit ("Theme by selimunsel") links to the original theme author.

## Customizing

Open `index.html` and replace every placeholder:

| Placeholder | Where | Replace with |
|---|---|---|
| `YOUR NAME`, `Your Name` | `<title>`, meta tags, header, status block | Your name |
| `Your Field`, `YOUR FIELD` | `<title>`, meta tags, status line | Your field (e.g. Network Systems & IT) |
| `CITY, COUNTRY` | Header badge | Your location, or delete the badge |
| `Your Role · Focus Area` | Under your name | Your title |
| Bio paragraph | `.bio` | A few sentences about you |
| `https://your-domain.com/` | canonical, `og:url`, `og:image`, `twitter:image` | Your live domain |
| Panel rows | EXPERIENCE … HOBBIES | Your own content |
| `you@example.com`, `yourhandle` | Footer | Your contact links |
| `Your Name` / `YourName` | `images/site.webmanifest` | Your name |

- **Remove a section:** delete its whole `<div class="panel">…</div>` block.
- **Add a line:** copy a `<div class="row">…</div>` inside a panel.
- **Second line under a value:** use `<span class="sub">…</span>` inside the value (see EDUCATION).
- **Links:** keep `target="_blank" rel="noopener noreferrer"` on external links.
- **Favicon:** replace the files in `images/` (keep the same names), or keep the included globe icon.
- **Colors:** change the variables in `:root` at the top of `style.css`.

## Running locally

Open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Deploying

Any static host works (Vercel, Netlify, Cloudflare Pages, GitHub Pages). On Vercel, import the repo with framework preset **Other** and no build command; `vercel.json` adds the security headers automatically. On other hosts, set the same headers in that host's own configuration.

## Security

- Content Security Policy: `default-src 'self'` with `object-src 'none'`, `form-action 'none'`, `frame-ancestors 'none'`. If you add an external font, script or image, allow its origin in the CSP in `vercel.json`.
- HSTS in `vercel.json` includes `includeSubDomains; preload`. Only keep `preload` if every subdomain of your domain is served over HTTPS; removing a domain from the preload list takes months.
- Before publishing, think about what you list: device names, operating systems, services and what is "not set up yet" tell visitors (and attackers) a lot about your setup.

## License

This project is licensed under the [MIT License](LICENSE).
