# [Aaqib Arshad — Portfolio](https://programmer-313.vercel.app/)

A personal portfolio for **Aaqib Arshad**, a Backend Software Engineer. It presents a short introduction, skills, work experience, projects, certifications, education, languages, and contact links.

## Architecture

The site is a single self-contained HTML document: [`src/index.html`](src/index.html). Its CSS is in one `<style>` element in the document head, and its vanilla JavaScript is in one `<script>` element at the end of the body. The portrait, project screenshots, favicon, and icons are embedded as data URLs.

Keeping the site in one file avoids a build step and makes it easy to preview, share, or deploy as a static page. It has no framework, package manager, or runtime dependency.

## Run locally

You can open `src/index.html` directly in a modern browser. The page has no relative image, stylesheet, or script files to resolve. Some browsers restrict `localStorage` on `file://` pages; the theme code catches storage errors and continues with the default dark theme.

For a local HTTP preview, run this command from the project root:

```sh
python -m http.server 8000 --directory src
```

Then open <http://localhost:8000/>. On Windows, `py -m http.server 8000 --directory src` is also commonly available.

## Customize the content

Resume-derived content is written directly in the HTML body. Edit the matching semantic section in `src/index.html`:

| Section | Where to edit |
| --- | --- |
| Hero and featured skills | `#hero` |
| About | `#about` |
| Full skill list | `#skills` |
| Work history | `#experience` |
| Portfolio projects | `#projects` |
| Certificates and verification links | `#certifications` |
| Degree and coursework | `#education` |
| Languages | `#languages` |
| Email, phone, location, and social profiles | `#contact` |
| Copyright line | `<footer>` |

Use the existing heading hierarchy when editing: the page has one `h1`; each major section uses an `h2`; individual experience, project, certificate, and education entries use `h3` headings.

### Find placeholders

Search `src/index.html` for `PLACEHOLDER`, `TODO`, `lorem`, or `example.com` before publishing. The current intentional placeholder is the Open Graph image URL:

```html
<meta property="og:image" content="https://example.com/portfolio-preview.jpg">
```

Replace it with an absolute HTTPS URL to the image you want shown in link previews. The comment immediately above it marks it as a placeholder. There are no visible `[PLACEHOLDER: ...]` strings in the page content.

### Change colors

Color tokens are at the start of the `<style>` element:

- `:root` contains the light palette.
- `:root[data-theme="dark"]` overrides the palette for dark mode.

Edit the existing custom properties such as `--bg`, `--surface`, `--border`, `--text-primary`, `--text-muted`, `--primary`, `--primary-fg`, `--secondary`, and `--accent` in both blocks to keep the themes coordinated. Other CSS properties refer to these tokens, so changing the palette there updates the site consistently. Check text and action contrast in both themes after changing colors.

### Add or remove experience

Each role is an `<article>` inside `#experience`. Copy an existing article to add another role, then update its role/company heading, location, `<time>` dates, technology tags, and outcome bullets. Remove an entire article to remove a role. Keep outcome statements factual and supported by the resume.

### Add or remove a project

Each project is an `<article>` inside `#projects`. Copy an existing project article and update:

1. Its `h3` project name.
2. The image, its descriptive `alt`, and its width/height attributes.
3. The description, one `<li>` per technology in `<ul class="tech-tags">`, and any source/demo links.

To keep the page self-contained, embed an optimized screenshot as an image data URL instead of pointing to a separate local image file. Keep `loading="lazy"` and `decoding="async"` on project screenshots. Remove an entire project article to remove it from the page.

## Light and dark mode

The theme switch updates `data-theme` on the `<html>` element. CSS selects the matching variable set from that attribute. The switch button also updates its accessible label and `aria-pressed` state.

The JavaScript stores a manually selected theme in `localStorage` under the key **`theme`**, with the value `light` or `dark`. On later visits, that saved choice takes precedence. If there is no saved choice, the page starts in dark mode, as set by `<html data-theme="dark">` and the `initialTheme` fallback in the script.

OS preference detection is currently commented out. The site therefore does **not** follow `prefers-color-scheme` on a first visit; the dark default is intentional. If you prefer OS-based first-visit behavior, restore the commented `matchMedia("(prefers-color-scheme: light)")` check and use it only as the fallback when `savedTheme` is not `light` or `dark`. Saved manual choices should remain higher priority.

## Deploy

No build or install step is needed. The deployable site directory is `src/`, which contains `index.html`.

### Recommended: Netlify Drop

For the quickest deployment, drag the **`src` folder** into [Netlify Drop](https://app.netlify.com/drop). The folder itself should contain `index.html` at its top level. Netlify’s [Drop guide](https://docs.netlify.com/start/quickstarts/netlify-drop-quickstart/) describes publishing a local static site without a build step. After deployment, replace the Open Graph image placeholder with a publicly accessible image URL and deploy the update.

### GitHub Pages

GitHub Pages branch publishing supports the repository root or a `docs/` folder as the selected publishing source. Since this project keeps the page in `src/`, either move the file to the repository root or use a GitHub Actions workflow that publishes `src/`. See [GitHub Pages publishing-source setup](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site). Publishing this portfolio makes its content public; check contact details and other content before deployment.

### Vercel

Vercel can serve a static HTML site without a framework. Configure the project root/output directory to serve the folder containing `index.html` (`src/` for this layout) and leave build/install commands empty. See [Vercel build configuration](https://vercel.com/docs/builds/configure-a-build) for output-directory settings.

## Browser support

Use a current version of Chrome, Edge, Firefox, or Safari. The page uses standard HTML, CSS Grid, CSS custom properties, `clamp()`, `IntersectionObserver`, `localStorage`, and the CSS `:has()` selector for a coordinated CTA hover effect. `IntersectionObserver` and `localStorage` are guarded so the page remains usable if either is unavailable; browsers without `:has()` may skip that hover-only enhancement. Reduced-motion preferences disable the page’s transitions and smooth scrolling.

The font stack names Inter, Geist, and JetBrains Mono before system fallbacks, but no web font is downloaded. Rendering uses an installed font from that stack or the system fallback.

## Project files

```text
src/
  index.html   # Complete site: content, styles, and behavior
  README.md      # Project and deployment notes
```
