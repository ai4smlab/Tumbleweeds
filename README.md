<div align="center">

<h1>Vision-based Tumbleweed Detection for Assisted and Automated Driving Systems</h1>

<p>
<b>Motaz Alfarraj</b><sup>1</sup> and <b>Alaa Khamis</b><sup>2</sup>
</p>

<p>
<sup>1</sup> IRC for Smart Mobility and Logistics and Department of Electrical Engineering<br>
<sup>2</sup> AI for Smart Mobility Lab, IRC for Smart Mobility and Logistics, and Department of Industrial and Systems Engineering<br>
King Fahd University of Petroleum and Minerals (KFUPM), Saudi Arabia
</p>

<p>
<i>Submitted to the IEEE Transactions on Intelligent Transportation Systems (T-ITS)<br>
Special Issue: Risk-Aware Perception and Scene Understanding for Safety-Critical Intelligent Transportation Systems, 2026</i>
</p>

<br>

<a href="https://ai4smlab.github.io/Tumbleweeds/"><img src="https://img.shields.io/badge/%F0%9F%93%8A%20Open%20the%20Interactive%20Dashboard-00629B?style=for-the-badge" alt="Open the Interactive Dashboard" height="44"></a>

<p><b><a href="https://ai4smlab.github.io/Tumbleweeds/">ai4smlab.github.io/Tumbleweeds</a></b></p>

</div>

---

This repository holds the interactive results dashboard for the paper. It compares 33 object detectors and vision-language models on detecting tumbleweeds on the road, from driving footage, still photos and AI-generated images.

## Interactive dashboard

> **[Open the dashboard](https://ai4smlab.github.io/Tumbleweeds/)** to explore every result in your browser. You can also jump straight to a section: [Ranking](https://ai4smlab.github.io/Tumbleweeds/#ranking) · [Table](https://ai4smlab.github.io/Tumbleweeds/#table) · [Image size](https://ai4smlab.github.io/Tumbleweeds/#size) · [Notes](https://ai4smlab.github.io/Tumbleweeds/#notes)

The page has four sections:

| Section | What it shows |
|---|---|
| **Ranking** | All 33 models ranked by Acc, AP50, FAR, FNR or mIoU, with 95% intervals, the three folds, or the four threshold rules. Side charts show the gain from training, misses against false boxes, and accuracy against GFLOPs, time and price. |
| **Table** | Every number, sortable by any column, with a button that copies the table for Excel or Word. |
| **Image size** | How GFLOPs and time per image grow with the image size, from 320 × 320 to 1280 × 1280, and the size at which each local model's Acc was measured. |
| **Notes** | How the data, measures, thresholds, timing and prices were defined. |

Click a model name in the Ranking section to jump to its row in the table. Links to a section work directly, for example `index.html#ranking`.

## Benchmark at a glance

- **Data:** 114 images with 239 labelled tumbleweeds (23 images have none). 20 of the images are AI-generated (Gemini and OpenAI).
- **Validation:** 3-fold. Every video stays inside one fold. Each round trains on two folds and is validated on the third.
- **Models:** 33 in three groups: 9 local models we trained (fine-tuned or LoRA), 3 local zero-shot models, and 21 hosted vision-language models called through an API, zero-shot.
- **Measures:** a tumbleweed counts as found when a box overlaps it with an IoU of at least 0.5.
  - Acc = TP / (TP + FP + FN)
  - FAR = FP / (TP + FP)
  - FNR = FN / (TP + FN)
  - mIoU over the matched boxes, and AP50 as the mean of the 3 folds.
  - The 95% intervals come from 2,000 bootstrap resamples.

### Headline results

| Result | Model | Value |
|---|---|---|
| Highest Acc overall | Claude Fable 5.2 (hosted) | 0.835, at $20.98 per 1,000 images |
| Highest Acc of the 12 local models | OWLv2 LoRA | 0.826 |
| Highest AP50 of all 33 | OWLv2 LoRA | 0.973 |
| Best Acc below 100 GFLOPs | YOLO11s fine-tuned | 0.660, at 36.6 GFLOPs on average (21.4 for a 640 × 640 image) |
| Low-cost hosted option | Claude Haiku 5.5 | 0.798, at $0.25 per 1,000 images |

The order at the top is not settled. The 95% intervals of 14 other models overlap the leader's, and under two of the four threshold rules OWLv2 LoRA comes first. See the Notes section of the dashboard for the caveats.

## Repository layout

```
index.html          the dashboard: HTML, CSS, JavaScript and an embedded copy of the data
data/models.json    scores, intervals, folds, cost and threshold of every model
.nojekyll           tells GitHub Pages to serve the files as they are
```

The page needs no build step and no API key. It loads only the Overpass font from Google Fonts.

## Viewing locally

Double-click `index.html`. The data is embedded in the page, so it works straight from disk. A local web server works too:

```powershell
python -m http.server 8000
```

Then open <http://localhost:8000>.

## Hosting on GitHub Pages

1. Push the contents of this folder to a GitHub repository.
2. In the repository, open **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, then select `main` and the `/ (root)` folder.
4. The dashboard is served at <https://ai4smlab.github.io/Tumbleweeds/>.

## Images

The 114 scored images are not included here, because most of them come from road videos and photos whose copyright does not allow redistribution.

## Citation

The paper is under review. Until it is published, please cite it as:

```bibtex
@unpublished{alfarraj_khamis_tumbleweed_2026,
  title  = {Vision-based Tumbleweed Detection for Assisted and Automated Driving Systems},
  author = {Alfarraj, Motaz and Khamis, Alaa},
  year   = {2026},
  note   = {Submitted to IEEE Transactions on Intelligent Transportation Systems,
            Special Issue on Risk-Aware Perception and Scene Understanding for
            Safety-Critical Intelligent Transportation Systems}
}
```
