# Microbiota analysis practical (course website)

Interactive companion for `BasicMicrobiotaAnalysis_annotated.sh` (Part 1) and
`sample-classifier_annotated.sh` (Part 2). Every command from the two scripts is
shown with a Run button; pressing it replays the real terminal output from the
rerun and reveals the result (interactive Plotly/D3 figures), how to read it,
what it tells us, and what could mislead us.

All numbers come from a full rerun of both scripts with QIIME 2 amplicon 2025.10.

## Folder contents

| Path | What it is |
|---|---|
| `index.html` | The whole site in one file (data, styles and code inline) |
| `vendor/` | Offline copies of Plotly 2.35.2 and D3 7.9.0 (used only if the CDN is unreachable) |
| `qzv/` | Every `.qzv` produced by the rerun, for opening in QIIME 2 View |
| `_source/` | Scripts and templates that rebuild the site, plus the run logs |

## Open it locally (no internet needed after the first load)

Double-click `index.html`. Fonts fall back to system fonts if offline; charts
fall back to `vendor/` copies.

## Publish on GitHub Pages (recommended for students)

1. On github.com, create a new **public** repository, e.g. `microbiota-practical`.
2. Click **Add file → Upload files** and drag in `index.html`, `vendor/` and `qzv/`
   (leave `_source/` out, or include it if you want the build scripts public).
3. **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save**.
4. After about a minute the site is live at `https://<your-user>.github.io/microbiota-practical/`.

On GitHub Pages, the `.qzv` file chips under each result turn into
"open in QIIME 2 View" links automatically, so students can also see the
original QIIME 2 visualizations (including the native Emperor plots).

With the command line instead of the web upload:

```bash
cd course-website
git init && git add index.html vendor qzv && git commit -m "Microbiota practical site"
git branch -M main
git remote add origin https://github.com/<your-user>/microbiota-practical.git
git push -u origin main
```

## Teaching controls

- `n` / `p` jump to the next / previous step, `r` runs the step in view.
- **Show all results** (top right) reveals everything, for students reviewing later.
- **Reset for a new class** (left rail) hides all results again.
- The camera icon on every chart downloads an SVG with editable text (Illustrator-ready).

## One extra analysis that is not in the course script

The taxonomy, bar plot and ANCOM steps add a **second opinion** from the
pre-trained SILVA 138 (99%, full-length) classifier, run on the same
`rep-seqs.qza`. The output sits in `_source/run/qiime2-moving-pictures-tutorial/extra-silva/`.
The GTDB r220 classifier used by the script calls the two most abundant gut ASVs
*Nonomuraea glycinis* (Actinomycetota), but SILVA calls them *Bacteroides*
(confidence 0.9995 or higher). The page flags this clearly and lets students
switch the bar plot between the two databases.

## Rebuild after changing the text

Edit `_source/src/content.js` (step text) or `_source/src/style.css`, then:

```bash
cd _source
python3 tools/build.py run data.json src ..
```

`run/` holds the full rerun of both scripts from 2 December 2026 (QIIME 2 amplicon
2025.10), minus the 200 MB GTDB classifier. To regenerate `data.json` from a new
run, activate the QIIME 2 environment first:

```bash
conda activate qiime2-amplicon-2025.10
python tools/extract.py run data.json
```
