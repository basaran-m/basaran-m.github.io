# My website (Hugo)

## Where things live

| What you want to change          | File                          |
|----------------------------------|-------------------------------|
| Bio paragraph                    | `content/_index.md`           |
| Name, email, office, CV, photo   | `hugo.toml` (under `[params]`)|
| Navigation bar                   | `hugo.toml` (`[[menus.main]]`)|
| Papers, education, teaching, etc.| `data/*.yaml` (read in templates as `hugo.Data.<filename>`) |
| **The design (colors, fonts...)**| `static/css/style.css`        |
| **The page structure (HTML)**    | `layouts/`                    |
| Photo, CV, any other files       | `static/`                     |

Anything in `static/` is copied to the site as is, so `static/CV_MehmetBasaran.pdf`
is served at `/CV_MehmetBasaran.pdf`.

## Run it on your computer

1. Install Hugo (the "extended" edition):
   - macOS: `brew install hugo`
   - Windows: `winget install Hugo.Hugo.Extended`
   - Linux: `sudo snap install hugo`, or download from the Hugo releases page on GitHub
2. Copy your photo and CV into `static/`.
3. In this folder, run `hugo server`.
4. Open http://localhost:1313. The page reloads every time you save a file.

## Put it online (GitHub Pages)

1. Copy these files into your existing site repo. Move your old `index.html`,
   photo and CV out of the repo root (photo and CV go into `static/`).
2. On GitHub: **Settings > Pages > Source: GitHub Actions** (one-time).
3. Commit and push to `main`. The workflow in `.github/workflows/hugo.yaml`
   builds the site; watch it in the **Actions** tab. Every later push redeploys.

Don't commit the `public/` folder: it's the build output and `.gitignore` already skips it.

## Adding a separate page later

Create e.g. `content/teaching.md` with a `title:` at the top, and add a template
`layouts/_default/single.html`:

```html
{{ define "main" }}
<h1>{{ .Title }}</h1>
{{ .Content }}
{{ end }}
```

It will appear at `/teaching/`.
