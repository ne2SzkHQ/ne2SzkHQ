# Sigalagala NPU — Website (website/)

This folder contains the static prototype website for Sigalagala National Polytechnic University. The site includes the following pages:

- `index.html` — Homepage
- `about.html` — Mission, vision and history
- `programs.html` — Program listings and short descriptions
- `admissions.html` — Application steps, fees and contacts
- `departments.html` — Departments index
- `departments/*.html` — Individual department pages (Civil, Electrical, ICT, Mechanical, Business, Applied Sciences)
- `faculty.html` — Faculty & staff overview
- `facilities.html` — Campus facilities and labs
- `contact.html` — How to get in touch

Most content has been updated with official content and images sourced from the Sigalagala National Polytechnic website (https://sigalagalapoly.ac.ke/) — files are stored under `assets/official/`.

Files downloaded from the official site (examples):
- `assets/official/Sigalagala_Poly_Logo_1920x540.png` (main logo)
- `assets/official/Sigalagala_Poly_Logo_350px100.png` (small logo)
- `assets/official/Sticky_Logo_1080x300.png` (sticky header logo)
- `assets/official/slider-*.jpg` (hero/slider images)
- `assets/official/banner22.jpg` and `news_thumb_unnamed2.jpg` (banners/news images)
- `assets/official/prospectus.pdf`, `Application-Form.pdf`, `OFFICIAL-FEE-STRUCTURE.pdf` (admissions downloads)

These files are included with your permission. If you prefer different images or have higher-resolution assets, replace files in `assets/official/` and update pages as needed.

Quick preview

```bash
# from repo root
cd website
python3 -m http.server 8000
# then open http://localhost:8000
```

Editing

- Pages are plain HTML under `website/` and `website/departments/`.
- Styling is in `website/assets/styles.css`.
- Keep links relative if you move or deploy this folder so pages link correctly.

Deployment ideas

- GitHub Pages: push this repo and enable GitHub Pages to serve `website/` or the `gh-pages` branch.
- Netlify / Vercel: drag-and-drop the `website/` folder or connect to the repo and set the build to serve static files.

Form handling and downloads

- Application form: `website/apply.html` (demo). Replace the Formspree fetch endpoint in the page with your Formspree ID or set up Netlify Forms to capture submissions.
- Prospectus: `website/assets/prospectus.pdf` (placeholder) — replace with official prospectus PDF.
- Brochure: `website/assets/brochure.pdf` (placeholder) — replace with an official brochure PDF.
- Campus map: `website/assets/campus-map.svg` — placeholder map image; consider embedding an interactive map (Google Maps/Mapbox) in production.

Formspree quick setup

1. Create an account at Formspree and create a new form. Formspree will provide an endpoint like `https://formspree.io/f/<your-id>`.
2. Replace the placeholder endpoint in `website/apply.html` with your Formspree endpoint.
3. Optionally customize the form to capture additional fields or attach files (file uploads may require advanced configuration).

Netlify Forms quick setup

1. Add `data-netlify="true"` and `name="applyForm"` to the `<form>` element in `apply.html` and deploy on Netlify.
2. Netlify will collect form submissions and make them available from your site dashboard.
