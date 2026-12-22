# gctechnologyconsulting.com

The website for GC Technology Consulting LLC, served by GitHub Pages at
https://www.gctechnologyconsulting.com. It is plain HTML and CSS, with no build step.

## What's where

| File | What it holds |
|---|---|
| `index.html` | All the words: intro, track record, open source, skills, education, contact. Sections are marked with `<!-- ===== NAME ===== -->` comments. |
| `styles.css` | The look. Colours are set once at the top (light mode, then dark mode). |
| `assets/` | Images (the AnkusDrive icon, light and dark versions). |
| `CNAME` | The custom domain. Leave it alone. |
| `sitemap.xml`, `robots.txt` | Tell search engines what to index. |

## Editing

1. Clone once and open it in VS Code:
   ```
   git clone https://github.com/gchen19/gctechnologyconsulting.com.git
   code gctechnologyconsulting.com
   ```
2. Preview: open `index.html` in your browser (`open index.html` on a Mac) and refresh after each save.
   For automatic refresh, install the **Live Server** extension in VS Code, then right-click `index.html` and choose **Open with Live Server**.
3. Common edits in `index.html`:
   - **Add a job:** copy one `<div class="job"> ... </div>` block in the Track record section and change it. Newest goes first.
   - **Add a project:** copy one `<div class="proj"> ... </div>` block in the Open source section.
   - **Tags** (the small labels under a job) are `<span>` items inside `<div class="tags">`.
   - **Images:** put the file in `assets/` and point to it with `src="assets/your-file.png"`.
4. Publish: commit and push to `main`. The live site updates within a minute or two.
   ```
   git add -A
   git commit -m "Describe the change"
   git push
   ```
   If the site hasn't changed after a few minutes, open the repo's **Actions** tab. A "pages build and deployment" run that is stuck or failed can be re-run from its page (**Re-run all jobs**).

For a quick text fix without cloning, open the repo on github.com and press `.` to edit it in the browser version of VS Code, then commit from there.

## Search engines

- The page title, description and link-preview tags are at the top of `index.html`, in `<head>`.
- Just below them, a `application/ld+json` block tells Google who you are (name, role, LinkedIn, GitHub) and what the business does. If you change your role or location in the page text, change it there too.
- After a big content change, update the `<lastmod>` date in `sitemap.xml` so search engines look again.
- Google Search Console and Bing Webmaster Tools show whether the site is indexed and what people searched to find it.
