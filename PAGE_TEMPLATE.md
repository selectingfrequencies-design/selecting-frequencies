# Selecting Frequencies — Page Creation Template

## Input
The user may provide only a relative path, for example:

`tools/visuals`

Treat this as a request to create or update that page.

If no content is specified, inspect existing relevant resources.
Ask for clarification only when essential information is missing.

## Step 1 — Resolve path
For the example above:

- Directory: `tools/visuals/`
- Entry point: `tools/visuals/index.html`
- Expected URL: `/tools/visuals/`

Reject paths that escape the repository root.

## Step 2 — Reuse website design
Read `DESIGN.md` and use `index.html` in the repository root as the layout reference for new website pages. Reuse its header, typography, colors, gradients, button and card styles, responsive rules, and complete footer with its logo and social links. Use the existing layouts when editing Playlists or Ambient Soothes.

On new subpages, keep the homepage navigation's appearance and order. Use links for Home (`/#home`), About (`/#about`), Music (`/#music`), and Contact (`/#contact`) so they open the corresponding homepage tabs.

The shared logo (`images/SF-logo-tsp.png`) and background (`images/sf-background.png`) live in the repository-root `images/` directory. Replace `{{SITE_ROOT}}` with the document-relative path back to the repository root, including the trailing slash. Use `./` at the root, `../` one level down, or `../../` two levels down, as in `tools/visual/index.html`. Apply the same prefix in HTML attributes and inline CSS URLs for these shared assets.

For page-specific images, first look in the requested page directory. Link to the existing files relative to that page’s `index.html`, using a filename for a sibling image or the appropriate subdirectory path. For example, a page at `tools/visual/index.html` uses `../../images/SF-logo-tsp.png` for the logo and `16_9%20Golden%20Ratio%20Composition%20Guide.png` for a guide in `tools/visual/`.

## Step 3 — Add content
Copy the reusable HTML below into the new page’s `index.html`. Replace every placeholder, escape text for HTML, and add the requested content inside `main`. Set the document language if the page is written in a language other than English.

Use real available content and assets.

For resource pages:
- Title and description
- Preview when available
- Instructions or explanation
- Working download/open links
- Related resources

Do not fabricate content.

## Step 4 — Validate
Check:
- `index.html` exists
- Links resolve correctly
- All four navigation links open the intended homepage tabs
- Shared assets and page-specific images load both from the published URL structure and when opening the local HTML file directly
- Header, navigation, and complete footer match the homepage on desktop and mobile
- HTML is valid
- No unintended changes elsewhere

If suitable local tests exist, run them.

## Step 5 — Report
Return:
- Files created or modified
- Summary of content
- Expected public URL
- Any issues or missing files

Do not claim successful publication without verification.


## Reusable HTML

Use this block for new regular subpages. Preserve the header and footer.
The hero uses the homepage background. For optional content, use `.buttons` with
`.button.primary` or `.button.secondary`, or `.about-columns` with
`.about-info-card` for a responsive card grid. Check the layout against
the root `index.html` if the homepage has since changed.

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>{{PAGE_TITLE}} | Selecting Frequencies</title>
  <meta name="description" content="{{PAGE_DESCRIPTION}}" />
  <style>
    :root {
      --bg: #081014;
      --bg-soft: #101c22;
      --panel: rgba(255, 255, 255, 0.07);
      --text: #eef7f6;
      --muted: #a9b8b5;
      --accent: #7ddfc8;
      --accent-2: #bfa3ff;
      --border: rgba(255, 255, 255, 0.14);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: Inter, Arial, sans-serif;
      background:
        radial-gradient(circle at 15% 15%, rgba(125, 223, 200, 0.28), transparent 32%),
        radial-gradient(circle at 85% 10%, rgba(191, 163, 255, 0.24), transparent 34%),
        radial-gradient(circle at 50% 90%, rgba(68, 132, 255, 0.16), transparent 38%),
        linear-gradient(135deg, #05090c 0%, #081014 45%, #102027 100%);
      color: var(--text);
      min-height: 100vh;
      line-height: 1.6;
    }

    header {
      position: sticky;
      top: 0;
      z-index: 10;
      backdrop-filter: blur(18px);
      background: rgba(8, 16, 20, 0.78);
      border-bottom: 1px solid var(--border);
    }

    .nav {
      max-width: 1150px;
      margin: 0 auto;
      padding: 18px 24px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 24px;
    }

    .logo {
      font-size: 1.15rem;
      font-weight: 700;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: var(--text);
    }

    .logo-link {
      color: inherit;
      text-decoration: none;
    }

    .tabs {
      display: flex;
      gap: 10px;
      flex-wrap: wrap;
    }

    .tab-button {
      background: transparent;
      color: var(--muted);
      border: 1px solid transparent;
      padding: 10px 14px;
      border-radius: 999px;
      cursor: pointer;
      font: 400 0.95rem/normal Arial, sans-serif;
      text-decoration: none;
      transition: 0.2s ease;
    }

    .tab-button:hover,
    .tab-button:focus-visible {
      color: var(--text);
      border-color: var(--border);
      background: var(--panel);
    }

    main {
      max-width: 1150px;
      margin: 0 auto;
      padding: 70px 24px;
    }

    .hero {
      position: relative;
      min-height: 620px;
      display: flex;
      align-items: center;
      padding: 70px;
      border-radius: 36px;
      overflow: hidden;
      border: 1px solid var(--border);
      background:
        linear-gradient(
          90deg,
          rgba(8, 16, 20, 0.94) 0%,
          rgba(8, 16, 20, 0.82) 38%,
          rgba(8, 16, 20, 0.35) 100%
        ),
        url("{{SITE_ROOT}}images/sf-background.png");
      background-size: cover;
      background-position: center;
      box-shadow: 0 0 90px rgba(125, 223, 200, 0.12);
    }

    .hero > div:first-child {
      max-width: 620px;
      position: relative;
      z-index: 2;
    }

    .eyebrow {
      color: var(--accent);
      text-transform: uppercase;
      letter-spacing: 0.16em;
      font-size: 0.8rem;
      margin-bottom: 18px;
      font-weight: 700;
    }

    h1 {
      font-size: clamp(2.6rem, 7vw, 5.6rem);
      line-height: 0.95;
      letter-spacing: -0.06em;
      margin-bottom: 24px;
    }

    h2 {
      font-size: clamp(2rem, 5vw, 3.6rem);
      line-height: 1;
      letter-spacing: -0.04em;
      margin-bottom: 24px;
    }

    p {
      color: var(--muted);
      font-size: 1.05rem;
      max-width: 680px;
      margin-bottom: 22px;
    }

    .buttons {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      margin-top: 32px;
    }

    .button {
      display: inline-block;
      text-decoration: none;
      padding: 13px 20px;
      border-radius: 999px;
      font-weight: 700;
      transition: 0.2s ease;
    }

    .button.primary {
      background: var(--accent);
      color: #06110f;
    }

    .button.secondary {
      color: var(--text);
      border: 1px solid var(--border);
      background: var(--panel);
    }

    .button:hover {
      transform: translateY(-2px);
    }

    .home-button-visual {
      margin-top: 42px;
      border-radius: 24px;
      overflow: hidden;
      border: 1px solid var(--border);
      background: var(--panel);
      box-shadow: 0 0 70px rgba(125, 223, 200, 0.10);
    }

    .home-button-visual img {
      display: block;
      width: 100%;
      height: auto;
    }

    .section {
      max-width: 780px;
    }

    .section h3 {
      margin-top: 28px;
      margin-bottom: 8px;
      color: var(--accent);
      font-size: 0.82rem;
      letter-spacing: 0.14em;
      text-transform: uppercase;
    }

    .about-intro-card,
    .about-info-card {
      padding: 28px;
      border-radius: 28px;
      border: 1px solid var(--border);
      background: rgba(255, 255, 255, 0.035);
      box-shadow: 0 0 60px rgba(125, 223, 200, 0.08);
    }

    .about-intro-card {
      display: flex;
      flex-direction: column;
      justify-content: center;
    }

    .about-intro-card h2 {
      margin-bottom: 18px;
      color: var(--accent);
      font-size: 0.95rem;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      line-height: 1.35;
    }

    .about-columns {
      margin-top: 24px;
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 24px;
    }

    .about-info-card h3 {
      margin-top: 0;
      margin-bottom: 10px;
      color: var(--accent);
      font-size: 0.85rem;
      letter-spacing: 0.14em;
      text-transform: uppercase;
    }

    .about-info-card p {
      color: var(--muted);
      margin-bottom: 0;
    }

    .site-footer {
      max-width: 1150px;
      margin: 0 auto;
      padding: 30px 24px 50px;
      color: var(--muted);
      border-top: 1px solid var(--border);
      font-size: 0.9rem;

      display: flex;
      justify-content: space-between;
      align-items: flex-end;
      gap: 24px;
    }

    .site-footer p {
      margin: 0;
      max-width: none;
      font-size: 0.9rem;
      line-height: 1;
    }

    .footer-logo-link {
      display: block;
      line-height: 0;
    }

    .site-footer .support-note {
      margin-top: 16px;
      line-height: 1.5;
    }

    .support-note a {
      color: var(--accent);
    }

    .footer-logo {
      width: 58px;
      height: auto;
      opacity: 0.42;
      display: block;
      transform: translateY(2px);
      filter: drop-shadow(0 0 14px rgba(125, 223, 200, 0.12));
    }


    .footer-socials {
      display: flex;
      gap: 14px;
      margin-top: 12px;
      align-items: center;
    }

    .footer-socials a {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 38px;
      height: 38px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--panel);
      color: var(--muted);
      transition: 0.2s ease;
      text-decoration: none;
    }

    .footer-socials a:hover {
      color: var(--accent);
      border-color: var(--accent);
      transform: translateY(-2px);
    }

    .footer-socials svg {
      width: 18px;
      height: 18px;
      fill: currentColor;
    }

    @media (max-width: 800px) {
      .nav {
        align-items: flex-start;
        flex-direction: column;
      }

      .hero {
        min-height: 520px;
        padding: 36px 24px;
        background-position: center;
      }


      .about-intro-card,
      .about-info-card {
        padding: 22px;
        border-radius: 22px;
      }

      .about-columns {
        grid-template-columns: 1fr;
        margin-top: 24px;
      }

      .site-footer {
        align-items: flex-start;
        flex-direction: column;
      }

      .footer-logo {
        width: 64px;
      }
    }
  </style>
</head>
<body>
  <header>
    <nav class="nav">
      <div class="logo">Selecting Frequencies</div>

      <div class="tabs">
        <a class="tab-button" href="/#home">Home</a>
        <a class="tab-button" href="/#about">About</a>
        <a class="tab-button" href="/#music">Music</a>
        <a class="tab-button" href="/#contact">Contact</a>
      </div>
    </nav>
  </header>

  <main>
    <section class="hero">
      <div>
        <h1>{{PAGE_TITLE}}</h1>
        <p>{{PAGE_INTRO}}</p>
      </div>
    </section>

    <!-- Add page-specific content here. -->
  </main>

  <footer class="site-footer">
    <div>
      <p>© 2026 Selecting Frequencies. Human-made ambient music and binaural soundscapes.</p>
      <p class="support-note">
        Enjoying {{PAGE_TITLE}}? Support my work by listening to my music at
        <a href="https://selectingfrequencies.com/music">Selecting Frequencies</a>.
        Thank you, good human. 💚
      </p>

      <div class="footer-socials">
        <a href="https://www.tiktok.com/@selecting.frequen" target="_blank" rel="noopener" aria-label="TikTok">
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path d="M19.59 6.69a4.83 4.83 0 0 1-3.77-4.38V2h-3.1v13.33a2.75 2.75 0 1 1-2.75-2.75c.26 0 .51.04.75.1V9.52a5.86 5.86 0 1 0 5.86 5.86V8.8a7.9 7.9 0 0 0 4.62 1.48V7.18c-.56 0-1.11-.17-1.61-.49z"/>
          </svg>
        </a>

        <a href="https://www.instagram.com/selectingfrequencies" target="_blank" rel="noopener" aria-label="Instagram">
          <svg viewBox="0 0 24 24" aria-hidden="true">
            <path d="M7 2h10a5 5 0 0 1 5 5v10a5 5 0 0 1-5 5H7a5 5 0 0 1-5-5V7a5 5 0 0 1 5-5zm0 2A3 3 0 0 0 4 7v10a3 3 0 0 0 3 3h10a3 3 0 0 0 3-3V7a3 3 0 0 0-3-3H7zm5 3.5A5.5 5.5 0 1 1 6.5 13 5.5 5.5 0 0 1 12 7.5zm0 2A3.5 3.5 0 1 0 15.5 13 3.5 3.5 0 0 0 12 9.5zm6-3.25a1.25 1.25 0 1 1-1.25 1.25A1.25 1.25 0 0 1 18 6.25z"/>
          </svg>
        </a>
      </div>
    </div>

    <img
      class="footer-logo"
      src="{{SITE_ROOT}}images/SF-logo-tsp.png"
      alt="Selecting Frequencies logo"
    >
  </footer>
</body>
</html>
```
