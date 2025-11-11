Some notes on finally getting a monolithic (though laser-generic only) PDF of the docs as an input to JENNER-IC.

**Note: THIS WAS HARD.**

# Solution that finally worked

- Sphinx! We couldn't get a mkdocs-based solution to build and render correctly, but it seems we can convert (human-authored) MD files on the fly to RST and then do an RST-based Sphinx build, including autogeneration of API reference from static files, and conversion of notebooks to RST.

- We are not including laser-core docs in this build. This makes some intractable problems go away. It's easy to include the laser-core PDF doc build as its own additional input to the JENNER-IC Custom GPT.

- We use a Docker image (which we build, by extending an off-the-shelf sphinx image) to get a working build environment for Sphinx PDF builds.

- Sphinx really really really wants to import packages whether they are installed or not and it's super-annoying. Right now we get a PDF build output with some errors. We might have to live with the errors.

- Docs for AI are not the same as docs for humans.

## Quick Details

Branch: https://github.com/InstituteforDiseaseModeling/laser-generic/tree/portable_doc_build_for_jenner

# Things that didn't work.

## MkDocs

### mkdocs-combine

```
uv pip install mkdocs-combine

Using Python 3.12.11 environment at: /Users/jonathanbloedow/.venvs/lg-unifiedns
  × No solution found when resolving dependencies:
  ╰─▶ Because mkdocs-combine was not found in the package registry and you require mkdocs-combine, we can conclude that your requirements are unsatisfiable.
```

`mkdocs-combine` actually seems to be a real but obscure third party package. Continuing to see if it can be used as advertised and if it works for what we want. It seems like it's specifically oriented towards building a single portable doc not just merging doc sets. Spent a few hours trying to get this to work. Seems like it gets really close, but no cigar. Looks like it stopped being maintained back in 2016.

Nope. 

### Save-as-HTML (or Export as PDF)

- This only seems to generate a file for the page in the browser. At least in Safari. Does Firefox really have a plugin/extension which turns the entire page with all the links into a single file???

### Zip It

- Tried just zipping up site and uploading it to JENNER-IC. It claims it can unbundle it and parse everything, but it was clear it was going to behave differently and the responses to basic laser-generic prompts produced results that suggested it actually couldn't grok the docs.

### WeazyPrint PDF

Trying again with custom docker image...


***

Wall of Text of GPT suggestions below.

***


<head></head><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">✅ You are absolutely right — MkDocs Material + mkdocstrings produces a<span class="Apple-converted-space"> </span><strong>beautiful dynamic site</strong>, but by default it builds a<span class="Apple-converted-space"> </span><em>multi-page static site</em>, not a single self-contained artifact.</p><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Let’s clarify what’s possible and how far you can go 👇</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🧭 What you<span class="Apple-converted-space"> </span><em>can</em><span class="Apple-converted-space"> </span>and<span class="Apple-converted-space"> </span><em>can’t</em><span class="Apple-converted-space"> </span>do</h2>
Output type | Supported directly by MkDocs? | Notes
-- | -- | --
Multi-page static site(site/ folder) | ✅ Yes (mkdocs build) | This is the normal deployment mode (served on GitHub Pages).
Single self-contained HTML file | ⚠️ Not supported natively | You can bundle the site into one HTML with extra tools.
PDF | ⚠️ Partial (requires a plugin or external tool) | Possible using weasyprint, wkhtmltopdf, or a MkDocs plugin, but not officially built into MkDocs Material.

<hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">💡 Option 1 — Create a single HTML file (self-contained bundle)</h2><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🪶 Approach A: Use<span class="Apple-converted-space"> </span><code inline="">mkdocs-monorepo-plugin</code>’s “zip” mode or<span class="Apple-converted-space"> </span><code inline="">mkdocs-combine</code></h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">There’s a third-party plugin<span class="Apple-converted-space"> </span><a href="https://pypi.org/project/mkdocs-combine/"><code inline="">mkdocs-combine</code></a><span class="Apple-converted-space"> </span>that merges your entire MkDocs site into one long HTML file.</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-bash">uv pip install mkdocs-combine
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Then run:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-bash">mkdocs build
mkdocs-combine --site-dir site --output-file site/laser-generic.html
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">✅<span class="Apple-converted-space"> </span><strong>Result:</strong><span class="Apple-converted-space"> </span><code inline="">site/laser-generic.html</code><br>– one single HTML document with all pages concatenated (still styled with Material’s CSS).<br>– search and navigation won’t work offline, but the content is portable.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🪶 Approach B: Use a browser-based bundler (e.g.,<span class="Apple-converted-space"> </span><code inline="">SingleFile</code><span class="Apple-converted-space"> </span>Chrome extension)</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">If you just want one file for offline use, open your built site (<code inline="">mkdocs serve</code><span class="Apple-converted-space"> </span>→<span class="Apple-converted-space"> </span><code inline="">http://127.0.0.1:8000/</code>), then:</p><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p>Install the<span class="Apple-converted-space"> </span><strong><a href="https://github.com/gildas-lormeau/SingleFile">SingleFile</a></strong><span class="Apple-converted-space"> </span>browser extension (Chrome/Edge/Firefox).</p></li><li><p>In your browser, choose<span class="Apple-converted-space"> </span><strong>“Save page as single HTML file”</strong>.</p></li><li><p>You’ll get a perfect portable<span class="Apple-converted-space"> </span><code inline="">.html</code><span class="Apple-converted-space"> </span>including CSS, JS, fonts, and images.</p></li></ol><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">✅<span class="Apple-converted-space"> </span><strong>Pros:</strong><span class="Apple-converted-space"> </span>visually identical to your docs.<br>❌<span class="Apple-converted-space"> </span><strong>Cons:</strong><span class="Apple-converted-space"> </span>manual step (but automatable with Puppeteer/Playwright).</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">📄 Option 2 — Generate a PDF</h2><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">MkDocs doesn’t have first-class PDF export, but there are good workarounds:</p><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🧰 Plugin approach</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Install<span class="Apple-converted-space"> </span><a href="https://pypi.org/project/mkdocs-pdf-export-plugin/"><code inline="">mkdocs-pdf-export-plugin</code></a>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-bash">uv pip install mkdocs-pdf-export-plugin weasyprint
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Then add to your<span class="Apple-converted-space"> </span><code inline="">mkdocs.yml</code>:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-yaml">plugins:
  - search
  - autorefs
  - include-markdown
  - mkdocs-jupyter
  - gen-files:
      scripts:
        - docs/customization/gen-files.py
  - literate-nav:
      tab_length: 2
  - mkdocstrings:
      handlers:
        python:
          paths: [src]
  - pdf-export:
      verbose: true
      combined: true    # combines all pages into one PDF
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Then build:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-bash">mkdocs build
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">✅ Output:<br>A file like<span class="Apple-converted-space"> </span><code inline="">site/pdf/LASER-generic.pdf</code><span class="Apple-converted-space"> </span>containing your whole doc tree.</p><blockquote style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><p>⚠️<span class="Apple-converted-space"> </span><em>WeasyPrint</em><span class="Apple-converted-space"> </span>works best with Chrome-compatible CSS, so some Material features (dark mode toggle, JS tabs) won’t render in print.</p></blockquote><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h3 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🧰 Headless Chrome approach</h3><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Alternatively, print the live docs to PDF:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code class="language-bash">mkdocs serve
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">then in Chrome:</p><pre style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><code>Ctrl+P → Destination: Save as PDF → Options: Background graphics ON
</code></pre><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">This preserves Material’s style and navigation (for one page at a time, or with the “print all” route above).</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">🏁 Recommended “portable build” workflow for LASER</h2><ol style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p><strong>Normal static build:</strong></p><pre><code class="language-bash">mkdocs build
</code></pre><p>→ gives you<span class="Apple-converted-space"> </span><code inline="">site/</code><span class="Apple-converted-space"> </span>(deploy to GitHub Pages).</p></li><li><p><strong>Single-file offline HTML (optional):</strong></p><pre><code class="language-bash">mkdocs-combine --site-dir site --output-file site/laser-generic.html
</code></pre></li><li><p><strong>Combined PDF (optional):</strong></p><pre><code class="language-bash">uv pip install mkdocs-pdf-export-plugin weasyprint
mkdocs build
</code></pre><p>→<span class="Apple-converted-space"> </span><code inline="">site/pdf/LASER-generic.pdf</code></p></li><li><p><strong>Archival bundle (ZIP):</strong></p><pre><code class="language-bash">zip -r site/laser-generic-site.zip site/
</code></pre></li></ol><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">This way, you get:</p><ul style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);"><li><p>a full online docs site,</p></li><li><p>a single HTML for offline viewing,</p></li><li><p>and a PDF for reports or distribution.</p></li></ul><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><p style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none; caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0);">Would you like me to give you an example<span class="Apple-converted-space"> </span><code inline="">mkdocs.yml</code><span class="Apple-converted-space"> </span>block that includes both<span class="Apple-converted-space"> </span><strong><code inline="">pdf-export</code></strong><span class="Apple-converted-space"> </span>and a post-build hook to automatically produce the single-HTML version?</p>✅ You are absolutely right — MkDocs Material + mkdocstrings produces a **beautiful dynamic site**, but by default it builds a *multi-page static site*, not a single self-contained artifact.

Let’s clarify what’s possible and how far you can go 👇

---

## 🧭 What you *can* and *can’t* do

| Output type                                 | Supported directly by MkDocs?                   | Notes                                                                                                          |
| ------------------------------------------- | ----------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| **Multi-page static site** (`site/` folder) | ✅ Yes (`mkdocs build`)                          | This is the normal deployment mode (served on GitHub Pages).                                                   |
| **Single self-contained HTML file**         | ⚠️ Not supported natively                       | You can *bundle* the site into one HTML with extra tools.                                                      |
| **PDF**                                     | ⚠️ Partial (requires a plugin or external tool) | Possible using `weasyprint`, `wkhtmltopdf`, or a MkDocs plugin, but not officially built into MkDocs Material. |

---

## 💡 Option 1 — Create a single HTML file (self-contained bundle)

### 🪶 Approach A: Use `mkdocs-monorepo-plugin`’s “zip” mode or `[mkdocs-combine](https://pypi.org/project/mkdocs-combine/)`

There’s a third-party plugin [`mkdocs-combine`](https://pypi.org/project/mkdocs-combine/) that merges your entire MkDocs site into one long HTML file.

```bash
uv pip install mkdocs-combine
```

Then run:

```bash
mkdocs build
mkdocs-combine --site-dir site --output-file site/laser-generic.html
```

✅ **Result:** `site/laser-generic.html`
– one single HTML document with all pages concatenated (still styled with Material’s CSS).
– search and navigation won’t work offline, but the content is portable.

---

### 🪶 Approach B: Use a browser-based bundler (e.g., `[SingleFile](https://github.com/gildas-lormeau/SingleFile)` Chrome extension)

If you just want one file for offline use, open your built site (`mkdocs serve` → `http://127.0.0.1:8000/`), then:

1. Install the **[SingleFile](https://github.com/gildas-lormeau/SingleFile)** browser extension (Chrome/Edge/Firefox).
2. In your browser, choose **“Save page as single HTML file”**.
3. You’ll get a perfect portable `.html` including CSS, JS, fonts, and images.

✅ **Pros:** visually identical to your docs.
❌ **Cons:** manual step (but automatable with Puppeteer/Playwright).

---

## 📄 Option 2 — Generate a PDF

MkDocs doesn’t have first-class PDF export, but there are good workarounds:

### 🧰 Plugin approach

Install [`[mkdocs-pdf-export-plugin](https://pypi.org/project/mkdocs-pdf-export-plugin/)`](https://pypi.org/project/mkdocs-pdf-export-plugin/):

```bash
uv pip install mkdocs-pdf-export-plugin weasyprint
```

Then add to your `mkdocs.yml`:

```yaml
plugins:
  - search
  - autorefs
  - include-markdown
  - mkdocs-jupyter
  - gen-files:
      scripts:
        - docs/customization/gen-files.py
  - literate-nav:
      tab_length: 2
  - mkdocstrings:
      handlers:
        python:
          paths: [src]
  - pdf-export:
      verbose: true
      combined: true    # combines all pages into one PDF
```

Then build:

```bash
mkdocs build
```

✅ Output:
A file like `site/pdf/LASER-generic.pdf` containing your whole doc tree.

> ⚠️ *WeasyPrint* works best with Chrome-compatible CSS, so some Material features (dark mode toggle, JS tabs) won’t render in print.

---

### 🧰 Headless Chrome approach

Alternatively, print the live docs to PDF:

```bash
mkdocs serve
```

then in Chrome:

```
Ctrl+P → Destination: Save as PDF → Options: Background graphics ON
```

This preserves Material’s style and navigation (for one page at a time, or with the “print all” route above).

---

## 🏁 Recommended “portable build” workflow for LASER

1. **Normal static build:**

   ```bash
   mkdocs build
   ```

   → gives you `site/` (deploy to GitHub Pages).

2. **Single-file offline HTML (optional):**

   ```bash
   mkdocs-combine --site-dir site --output-file site/laser-generic.html
   ```

3. **Combined PDF (optional):**

   ```bash
   uv pip install mkdocs-pdf-export-plugin weasyprint
   mkdocs build
   ```

   → `site/pdf/LASER-generic.pdf`

4. **Archival bundle (ZIP):**

   ```bash
   zip -r site/laser-generic-site.zip site/
   ```

This way, you get:

* a full online docs site,
* a single HTML for offline viewing,
* and a PDF for reports or distribution.

---

Would you like me to give you an example `mkdocs.yml` block that includes both **`pdf-export`** and a post-build hook to automatically produce the single-HTML version?