# MIGA Tech Portfolio

A responsive, multi-page portfolio starter for the MIGA Tech brand.

## Included
- Home, About, Projects, Services and Contact pages
- Dark and light themes, responsive navigation and project filters
- Project data loaded from `data/site-data.json`
- Contact form that prepares an email in the visitor's email application
- Service worker and web manifest for basic offline caching
- Local admin login and dashboard for editing profile/project content
- JSON import/export workflow for manual publishing

## Run locally
Run a local web server from this folder. For example, with Python installed:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

Opening HTML files directly with `file://` is not supported because the site loads JSON using `fetch()`.

## Admin dashboard
Open `/admin/login.html`.

Starter password: `miga-change-me`

Change it immediately from the dashboard.

## Important publishing and security notes
This is a static, front-end MVP. The admin password is stored in browser storage and is **not secure authentication**. Anyone who can inspect the deployed files can bypass it. Do not use this dashboard to protect private data. Before public production use, connect a real server-side authentication and database service.

Admin edits are saved only in the current browser. To publish changes for all visitors:
1. Open the admin dashboard and make your edits.
2. Choose **Export publish file**.
3. Replace `data/site-data.json` with the downloaded file.
4. Redeploy the site.

The contact form opens the visitor's email application; it does not send mail from a server. Replace `your-email@example.com` in `data/site-data.json` before launch.

## Deploy
This is a static site and can be deployed to GitHub Pages, Netlify, Cloudflare Pages or another static host. Upload the contents of this folder, not the ZIP itself.

## Before launch
- Replace the placeholder contact email.
- Add real GitHub/demo links to projects.
- Review project descriptions and status labels.
- Replace or add project artwork if desired.
- Add a proper backend/auth provider before treating admin access as private.
