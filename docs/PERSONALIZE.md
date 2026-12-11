# Maintaining Yolanda’s academic website

This is an al-folio v1 site, using the pinned gem layouts. The main Sass entry point (`assets/css/main.scss`) is a tracked override of the pinned core entry point, with one added `@use "personal"` line. The About layout and navigation header also have tracked overrides to render the name through `_includes/personal-name.liquid`. This makes Yufeng regular and (Yolanda) bold while preserving plain-text identity metadata. The responsive Research card grid and its scoped styles live in `_pages/research.md`, using the core page layout’s `_styles` field.

## Content and images

- About: `_pages/about.md`. The three supplied paragraphs are preserved, with verified university, faculty, and course links.
- Site icon: `assets/img/favicon.png` is the circular crop of your supplied `WechatIMG1693.jpg`; `assets/img/apple-touch-icon.png` is the mobile icon. `_config.yml` controls both paths. The original artwork is preserved.
- Profile photo: `assets/img/profile.jpg` is the browser-friendly JPEG copy of your supplied `Untitled-1 (dragged).tiff`. Replace `profile.jpg` to update the photo, or change `profile.image` and `profile.image_alt` in `_pages/about.md`. The original TIFF is unchanged.
- Research: edit the Markdown files in `_projects/`. `importance` controls their order. `summary` is the one- or two-sentence problem summary shown on the card, and `status` is retained as source metadata but is not displayed on the cards. Set `pdf` to an approved public PDF URL or a local path such as `/assets/pdf/Delay_Ledger.pdf` to make the card image/title/summary open that PDF in a new tab. A labeled link is also displayed below the summary; `pdf_label` controls its text and defaults to Paper (for example, use Proposal, Report, or Slides). Additional links can be added with `resources`. A local PDF link appears only once that file exists, so the preconfigured paths do not create broken links. Set `pdf: ""` to disable a link explicitly. There are no secondary project pages. The Markdown body and other metadata are retained in the source files for editing/reference and are not published as detail pages.
- Project PDFs: add the files to `assets/pdf/projects/` using the preconfigured names below. Each card automatically becomes clickable when its file is present; no content edits are needed. External public PDF URLs also work in the `pdf` field. Use documents ready for public sharing.

  | Project                                   | Filename in `assets/pdf/projects/`                                                     |
  | ----------------------------------------- | -------------------------------------------------------------------------------------- |
  | Latent Hazard Uncertainty Quantification  | `Latent_Hazard_under_model_Misspecification.pdf`                                       |
  | Post-Fire Debris-Flow Protection Planning | `PFDF_research_proposal.pdf`                                                           |
  | Delay Ledger (DeLed)                      | `Performance_Analysis_of_a_Ledger_based_Inter_Airline_Slot_Substitution_Mechanism.pdf` |
  | Semantic Union Operator (LOTUS)           | `CSE_584_Final_Report.pdf`                                                             |
  | autoslideR                                | `autoslider-r-in-pharma.pdf`                                                           |

- Semantic Union slides are linked from `resources` in `_projects/semantic-union.md` to `assets/pdf/projects/CSE584 Project Presentation.pdf`. The PFDF primary document is labeled Proposal, and autoslideR links to its presentation as Slides.
- Project thumbnails: add your images under `assets/img/`, then change `image` and `image_alt` in each corresponding `_projects/*.md` file. Current thumbnails are `latent_hazard/thumbnail.png`, `pfdf.png`, `deled.png`, `sem-union.png`, and `autoslideR.png`. The layout fits each complete image into an 8:5 frame without cropping (640 × 400 recommended) and uses three columns on desktop, two on tablets, and one on phones. No layout change is needed when replacing an image.
- Image attribution: optional `image_credit` and `image_credit_url` fields display a linked credit above the resource buttons. PFDF credits the USGS public-domain infographic at the source URL supplied.
- autoslideR’s CRAN package link is in `resources` in `_projects/autoslider.md`.
- Public academic email and GitHub: `_data/socials.yml`. No unverified Scholar, LinkedIn, or ORCID identities are included.
- CV page: `_pages/cv.md` provides download/open links to the public PDF attachment. No education or experience entries are rendered separately; `_data/cv.yml` is not used by this page.
- CV download: replace `assets/pdf/Yolanda_Zhou_CV.pdf` with a sanitized public PDF, using the same filename. The original application CV stays outside the repository. Remove phone numbers, home addresses, and private draft/report links from every replacement, including PDF annotations and metadata. The supplied public copy was rewritten after redaction, with metadata cleared.

## Multiple links per project

Keep `pdf` for the main document, set `pdf_label` to its type (Paper, Proposal, Report, or Slides), and add `resources` in the same project’s front matter for any posters, slides, code repositories, or websites. Each entry needs a `label` and `url`. For example (replace the example paths/URL with your own):

```yaml
pdf: /assets/pdf/projects/Latent_Hazard_under_model_Misspecification.pdf
resources:
  - label: Poster
    url: /assets/pdf/projects/Latent_Hazard_Poster.pdf
  - label: Website
    url: https://example.com/project/
```

Put PDF posters/slides in `assets/pdf/projects/`. Other file types can use any public site asset path. Local resources appear only when their file exists; external URLs appear immediately. Resource labels display as separate links below the card summary, so readers can choose what to open. All open in a new tab. There are no secondary project pages.

## Local preview

With Ruby 3.3 or newer and Bundler installed:

```sh
bundle install
npm ci
LANG=en_US.UTF-8 bundle exec jekyll serve --host 127.0.0.1 --port 4000
```

Open `http://127.0.0.1:4000/personal_website_zzz/`. Keep the configured base URL for project-site previews.

For this workstation session, temporary Ruby was installed under `/private/tmp/academic-ruby`; gems are ignored under `vendor/bundle`. If that temporary environment still exists:

```sh
PATH=/private/tmp/academic-ruby/bin:$PATH LANG=en_US.UTF-8 BUNDLE_PATH=vendor/bundle bundle exec jekyll serve --host 127.0.0.1 --port 4000
```

## GitHub Pages deployment

The existing remote is `git@github.com:yolandazzz13/personal_website_zzz.git`. Configuration uses `url: https://yolandazzz13.github.io` and `baseurl: /personal_website_zzz`. The intended public URL is `https://yolandazzz13.github.io/personal_website_zzz/`.

The retained deployment workflow builds Jekyll on main/master pushes, validates pull requests without deploying, and publishes `_site` to `gh-pages`. The workflow explicitly requests the write permission it needs. GitHub Pages should use **Settings → Pages → Deploy from a branch → gh-pages / (root)**, as documented in `docs/INSTALL.md`. Subsequent pushes to `main` rebuild and publish the site automatically.

Keep private source documents in the parent application folder. Jekyll’s source is this website checkout, never its parent. Build output, private/reference folders, temporary files, TeX sources, and Word documents are ignored or excluded. Do not use `git add` on the parent application directory.

## Typography, accents, and page widths

- Lora is loaded through `third_party_libraries.google_fonts.url.fonts` in `_config.yml` and applied in `_sass/_personal.scss`, with Georgia/serif fallbacks.
- Accent colors live in `_sass/_personal.scss`: reference lavender `#8f7bb7`, deeper light-mode links `#7b66a4`, and lighter dark-mode links `#b4a0d7`, with corresponding hover and selection colors.
- Base width remains `930px` in `_config.yml`. Research alone uses `1209px` (30% wider), scoped through `_pages/research.md`’s `_styles`. Responsive containers still fit smaller screens.
- `assets/css/main.scss` retains the core Sass imports and adds the personal partial. Its upstream source and hash are recorded in `.al-folio-overrides.yml`; audit it when upgrading the core gem.

- Name emphasis: `_includes/personal-name.liquid` renders the name; `.name-first`, `.name-nickname`, and `.name-last` in `_sass/_personal.scss` control the weights. The About layout and header overrides only replace the original name markup with this shared include.
