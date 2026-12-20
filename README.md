# No One Left Behind: EquiSet-TFM dashboard

A static GitHub Pages site with four pages:

- **Home**: priority map of 11 countries (Priority, Verify, Served, Unbanked, Coverage), a country profile panel and a ranking.
- **Calculator**: financial-inclusion status for 1,680 profile combinations × 11 countries, taken directly from the final model output (probabilities, threshold q̂(x), prediction set, category and a what-if analysis).
- **Public Guide**: practical steps for each situation, fraud warning signs, OJK contacts, the LPS deposit guarantee and a short quiz.
- **About**: method summary, limitations and links.

Advanced Data Analysis final project, Department of Statistics, ITS.
Agustina Dwi Hartati & Ayuning Maretania Qurbani.

## Structure

```
index.html
assets/style.css
assets/app.js
data/sim.js         # SIM_DATA: probabilities, thresholds and prediction sets (from kalkulator_prediksi.csv)
data/countries.js   # per-country summary
.nojekyll
```

## Publishing on GitHub Pages

1. Create a new public repository on GitHub, for example `equiset-tfm`.
2. Click **Add file → Upload files** and drag in **the contents** of this folder (not the folder itself), so that `index.html` sits at the repository root. Click **Commit changes**.
3. Open **Settings → Pages**. Under *Build and deployment*, choose **Source: Deploy from a branch**, **Branch: main**, folder **/ (root)**, then **Save**.
4. Wait 1–2 minutes. The site will be live at `https://<username>.github.io/equiset-tfm/`.

`.nojekyll` starts with a dot, so it is sometimes hidden; make sure it is uploaded too (or create an empty file named `.nojekyll` via **Add file → Create new file**).

The map needs an internet connection because D3, TopoJSON and the country boundaries (world-atlas) load from jsDelivr. The calculator and guide work without the map.

## Updating the data

If the model is re-run, rebuild `data/sim.js` from `kalkulator_prediksi.csv` in the same format, and update the figures in `data/countries.js` and the summary cards in `index.html`.
