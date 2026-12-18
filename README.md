# Dhirender Kaushik — Static Academic Portfolio

Built with plain HTML5, CSS3 and vanilla JavaScript. No React, build step or package installation required.

## Pages
- `index.html` — Home
- `about.html` — About Us
- `research.html` — Research
- `blog.html` — Blog
- `media.html` — Media

## Run locally
Open the folder in VS Code and use the Live Server extension, or run `python -m http.server 8000` from this directory and visit `http://localhost:8000`.

## Deploy to Vercel
Import this folder/repository into Vercel. Framework Preset: **Other**. Build Command: leave empty. Output Directory: `.`. No build command is required.

## Future admin panel
The `data/` JSON files define content models, and `admin/README.md` describes the planned secure admin architecture. The current version does not include a functioning admin login or database; it is a static front-end. For a real admin panel, connect Supabase Auth, Database and Storage and enforce server-side/RLS permissions.

## Client content still required
Designation, institution, educational qualifications, biography, experience, verified publications/Google Scholar URL, awards, contact details and approved social links. The site deliberately avoids inventing these facts. Blog cards currently marked as draft topics are placeholders, not published posts.


## Contact page
The Contact Us page includes a static mailto form. It opens the visitor’s email application and does not save submissions. Connect a backend or form service for production form handling. The listed academic email was found in a published paper and should be reconfirmed with the client before launch.

## Profile and publication sourcing
Selected academic details and publications are recorded in `data/profile.json` and `data/research.json`. The profile is not presented as a complete CV or bibliography; confirm current designation, contact details and publication matching with the client before final launch.
