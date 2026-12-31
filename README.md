<div align="center">

<h1>A Comparative Study of Vision-Based Detectors for Tumbleweeds as Safety-Critical Road Hazards in Assisted and Automated Driving</h1>

<p>
<b>Motaz Alfarraj</b><sup>1</sup> and <b>Alaa Khamis</b><sup>2</sup>
</p>

<p>
<sup>1</sup>Department of Electrical Engineering and SDAIA-KFUPM Joint Research Center for Artificial Intelligence <br>
<sup>2</sup> Department of Industrial and Systems Engineering and AI for Smart Mobility Lab, IRC for Smart Mobility and Logistics<br>
King Fahd University of Petroleum and Minerals (KFUPM), Dhahran, Saudi Arabia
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

This repository holds the interactive results dashboard for the paper. It compares 33 object detectors and vision-language models on detecting tumbleweeds in road images: frames from road videos, still photographs, synthetic scenes, and hard negatives (similar places without a tumbleweed).

## Interactive dashboard

> **[Open the dashboard](https://ai4smlab.github.io/Tumbleweeds/)** to explore every result in your browser. You can also jump straight to a section: [Ranking](https://ai4smlab.github.io/Tumbleweeds/#ranking) · [Table](https://ai4smlab.github.io/Tumbleweeds/#table) · [Image size](https://ai4smlab.github.io/Tumbleweeds/#size) · [Photos](https://ai4smlab.github.io/Tumbleweeds/#photos) · [Notes](https://ai4smlab.github.io/Tumbleweeds/#notes)

The page has five sections:

| Section | What it shows |
|---|---|
| **Ranking** | All 33 models ranked by Acc, AP50, FAR, FNR or mIoU, with the standard deviation over the folds, the value of each fold, or the value at a fixed threshold of 0.25. Side charts show the gain from training, misses against false boxes, and accuracy against GFLOPs, time and price. |
| **Table** | The scores, false alerts, cost and training scores of every model, sortable by any number, with a button that copies the table for Excel or Word. |
| **Image size** | How GFLOPs and time per image grow with the image size, from 320 × 320 to 1280 × 1280, and the size at which each local model's Acc was measured. |
| **Photos** | The boxes of every model on the four display photographs of the paper, for each of the three rounds. |
| **Notes** | How the data, measures, thresholds, timing and prices were defined. |

Click a model name in the Ranking section to jump to its row in the table. Links to a section work directly, for example `index.html#ranking`.

## Benchmark at a glance

- **Data:** 114 images with 239 labeled tumbleweeds (23 images have none): 56 frames from 8 videos, 28 still photographs, 20 synthetic scenes and 10 hard negatives.
- **Validation:** 3-fold. Every video stays inside one fold. Each round trains on two folds and is validated on the third.
- **Models:** 33 in three families: 9 local trained models (fine-tuned or LoRA), 3 local zero-shot models, and 21 hosted vision-language models called through an API, zero-shot.
- **Threshold:** picked for each round on images of the two folds that are not scored in it: all of them for a zero-shot model, local or hosted, and only the round's selection set (10 to 13 images, kept out of the training) for a trained model.
- **Measures:** a tumbleweed counts as found when a box overlaps it with an IoU of at least 0.5.
  - Acc = TP / (TP + FP + FN)
  - FAR = FP / (TP + FP)
  - FNR = FN / (TP + FN)
  - mIoU over the matched boxes, and AP50 as the mean of the 3 folds.
  - The number after ± is the standard deviation over the 3 folds.

### Headline results

| Result | Model | Value |
|---|---|---|
| Highest Acc and highest AP50 of all 33 | OWLv2 LoRA (local, trained) | Acc 0.839, AP50 0.973 |
| Highest Acc of the 21 hosted models | Claude Fable 5.2 | 0.835, at $20.98 per 1,000 images |
| Best Acc below 100 GFLOPs | YOLO11s fine-tuned | 0.635, at 21.4 GFLOPs for a 640 × 640 image (36.6 at the larger size used for Acc) |
| Low-cost hosted option | Claude Haiku 5.5 | 0.798, at $0.25 per 1,000 images |

The order at the top is not settled. The five most accurate models are only about 0.04 apart. With the threshold fixed at 0.25, Claude Fable 5.2 comes first (0.851) and OWLv2 LoRA is fifth (0.809). See the Notes section of the dashboard for the caveats.

## Repository layout

```
index.html              the dashboard: HTML, CSS, JavaScript and an embedded copy of the data
data/models.json        scores, standard deviations, folds, cost and threshold of every model, and its boxes on the four photos
hosted_vlm_prompts.md   the exact prompts of the 21 hosted models
photos/                 the four display photographs (for their licenses, see the section Images below)
LICENSE                 Apache 2.0; it does not cover the photos
```

In `data/models.json`, every model has `id`, `name`, `co` (company), `g` (family) and `m` (its measures). Each measure has `v` (value), `sd` (standard deviation over the 3 folds), `f` (the 3 folds) and, except AP50, `x` (value with the threshold fixed at 0.25); `s`, `i`, `fs` and `xs` are the same as text. `n` is TP, FP and FN; `fa` is the false alerts (images with a false box, of the 23 without a labeled tumbleweed); `thr` is the threshold of each round; `tr` holds mean and standard deviation on the training images; `sz` is the image size used for Acc. `gf` and `t` are GFLOPs and seconds per image at 640 × 640, `gfo` and `to` at the size used for Acc, and `usd` is the price per 1,000 images. `cells`, `gfs`, `gfos`, `ts`, `tos` and `us` are `tr`, `gf`, `gfo`, `t`, `to` and `usd` as text. Only trained models have `tr`, only local models have GFLOPs and times, and only hosted models have a company and a price.

The page needs no build step and no API key. It loads only the four photos in `photos/` and the Overpass font from Google Fonts.

## Viewing locally

Double-click `index.html`. The data is embedded in the page, so it works straight from disk; keep the `photos/` folder beside it. A local web server works too:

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

The 114 scored images are not included here, because we do not hold the rights to the photographs and videos.

The four photos in `photos/` are the display photographs of the paper. They come from the web and are not among the 114 images. They were not used for training, threshold selection or scoring. The LICENSE file does not cover them. Each keeps its own license:

| File | Photo | License |
|---|---|---|
| `web1.jpg` | ["Tumbleweeds"](https://www.flickr.com/photos/denise_rowlands/4262433471) (Dripping Springs Road, Las Cruces NM) by Denise Rowlands | [CC BY-NC 2.0](https://creativecommons.org/licenses/by-nc/2.0/) |
| `web2.jpg` | ["Tumbleweed on W Lone Mtn Rd"](https://commons.wikimedia.org/wiki/File:Tumbleweed_on_W_Lone_Mtn_Rd.jpg) by Noah Wulf, scaled down | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| `web3.jpg` | ["Dancing tumbleweed"](https://www.flickr.com/photos/schnoogg/32046768672) by schnoogg | [CC BY-NC-ND 2.0](https://creativecommons.org/licenses/by-nc-nd/2.0/) |
| `web4.jpg` | [Photo](https://unsplash.com/photos/tumbleweed-in-the-middle-of-the-road-between-field-during-day-ZiuL3lWgQiM) by Luismi Sánchez on Unsplash, scaled down | [Unsplash License](https://unsplash.com/license) |

In `data/models.json`, `photos` holds the boxes that reach the round's threshold, per round (0, 1, 2) and photo, each as `[score, x1, y1, x2, y2]` in pixels of these files. The models got larger copies of `web2.jpg` and `web4.jpg`.

## Citation

The paper is under review. Until it is published, please cite it as:

```bibtex
@unpublished{alfarraj_khamis_tumbleweed_2026,
  title  = {A Comparative Study of Vision-Based Detectors for Tumbleweeds as Safety-Critical Road Hazards in Assisted and Automated Driving},
  author = {Alfarraj, Motaz and Khamis, Alaa},
  year   = {2026},
  note   = {Submitted to IEEE Transactions on Intelligent Transportation Systems,
            Special Issue on Risk-Aware Perception and Scene Understanding for
            Safety-Critical Intelligent Transportation Systems}
}
```
