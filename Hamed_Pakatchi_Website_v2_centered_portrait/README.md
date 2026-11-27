# Hamed Pakatchi - personal academic website

First release, November 2026. This is the public website bundle only. Private research files and manuscript sources are deliberately excluded.

## Preview locally

Extract the ZIP, then double-click `index.html`. Keep all folders and files together. The website uses relative links and includes MathJax locally, so the main pages, PDF downloads and mathematical typesetting do not need a CDN. Online profile links require internet access.

## Deploy on GitHub Pages

1. In the `hamedpakatchi` GitHub account, create a public repository named **hamedpakatchi.github.io** (https://github.com/new). Initializing it with a README is fine.
2. In the repository, choose **Add file > Upload files**. Drag the contents of the extracted site folder, including its folders, into the upload area. `index.html` must be at the repository root, not inside an extra folder. Commit the files to `main`.
3. Go to **Settings > Pages**. Under Build and deployment, select **Deploy from a branch**, then `main` and `/(root)`, and save.
4. When GitHub reports a successful deployment, visit https://hamedpakatchi.github.io/ and open the lecture PDF from the library page. Check the page from a phone or another browser too.

Direct lecture landing page: https://hamedpakatchi.github.io/library/riemann-surfaces-in-physics/

If the web uploader does not preserve nested folders, use GitHub Desktop: clone the repository, copy the extracted site contents into the local repository folder, commit and push, then enable Pages as above. Keep `.nojekyll` in the root so Pages serves these static files as-is.

## Updating the site

- `index.html` is the homepage; `library/index.html`, `research/index.html`, and `about/index.html` are the principal sections.
- Each publication or note has its own `index.html` in a dedicated directory. Use the current lecture page as a template.
- `downloads/` contains PDFs, `assets/` contains shared styling, scripts, images and local MathJax.
- For each new work, update the library listing, the sitemap and RSS feed, and use a stable landing-page URL. Keep old dated PDFs for citation if appropriate.
- Add only approved public materials. Clearly label evolving drafts and check figure permissions. Do not upload private LaTeX archives or the original private CV.
- For a custom domain, update the canonical URLs, citation URLs, structured data, sitemap, RSS, robots.txt, and the 404 page, then configure the domain in GitHub Pages settings.

MathJax 3.2.1 is distributed under Apache License 2.0; see `assets/mathjax/LICENSE.txt`. The permission statement on the About page concerns original mathematical content, not third-party software.

## Expanded release

Three older manuscripts are included as working drafts. The FQH Polynomials manuscript has a missing corollary environment repaired; citations are still incomplete. Three FQH figures and one Kauffman illustration in the anyons notes have been withheld pending licence review. The combinatorics book and original LaTeX manuscript archives are not included.
