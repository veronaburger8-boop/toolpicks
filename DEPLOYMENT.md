# ToolPicks — Deployment Guide

Domain: **toolpicks.net**  
Stack: Astro + Tailwind + Cloudflare Pages (free)

## 1. Install dependencies

```bash
cd toolpicks
npm install
```

## 2. Local preview

```bash
npm run dev
```

Open http://localhost:4321

## 3. Build

```bash
npm run build
```

Output goes to `dist/`.

## 4. Deploy to Cloudflare Pages (recommended)

### Option A — Connect GitHub (easiest long-term)

1. Push the `toolpicks` folder to a new GitHub repository.
2. Go to [Cloudflare Dashboard](https://dash.cloudflare.com) → Pages → Create project.
3. Connect the GitHub repo.
4. Build settings:
   - Framework preset: Astro
   - Build command: `npm run build`
   - Build output directory: `dist`
5. Deploy.
6. In the project settings, add custom domain `toolpicks.net`.
7. Update your Namecheap nameservers to the ones Cloudflare provides (or use Cloudflare Registrar later).

### Option B — Direct upload (quick test)

1. Run `npm run build`.
2. In Cloudflare Pages → Create project → Direct Upload.
3. Drag the `dist` folder.
4. Add the custom domain afterward.

## 5. DNS

Once Cloudflare Pages is set up, it will give you the exact DNS records or nameserver instructions for toolpicks.net.

## 6. After launch

- Add real content by creating Markdown files in `src/content/reviews/`, `src/content/comparisons/`, and `src/content/blog/`.
- The dynamic routes will automatically generate pages.
- Update the category pages to list actual posts later.
- Apply to affiliate programs once you have a few live pages.

## Notes

- Hosting cost: $0 on Cloudflare Pages free tier.
- Domain renewal: ~$14/year on Namecheap.
- The site is fully static and extremely fast.
- You can later add a simple CMS (e.g. Decap CMS) if you want a web editor.
