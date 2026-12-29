# PipRank Open Backgammon Reference Dataset (CC BY 4.0)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25697883.svg)](https://doi.org/10.5281/zenodo.25697883)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Kaggle Dataset](https://img.shields.io/badge/Kaggle-Dataset-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/oreldm/piprank-open-backgammon-reference-dataset)
[![Hugging Face Dataset](https://img.shields.io/badge/HuggingFace-Dataset-FFD21E?logo=huggingface&logoColor=black)](https://huggingface.co/datasets/oreldm/backgammon-open-data)


Deterministic mathematical reference tables for Backgammon probability, opening theory, match equity, and Elo rating calculations, maintained by [PipRank: Backgammon Online](https://piprank.com/).

## Included Tables

1. **`backgammon_openings_15.csv`** - All 15 non-double opening rolls with optimal moves, nicknames, strategic summaries, and links to SVG move breakdowns on [PipRank Openings](https://piprank.com/openings).
2. **`dice_hit_probabilities_1_24.csv`** - Exact hitting combinations out of 36 rolls and percentages for blot distances 1 through 24 (verified interactively in the [PipRank Dice Calculator](https://piprank.com/dice-calculator)).
3. **`kazaross_xg2_met_1_to_9.csv`** - Standard Kazaross-XG2 Match Equity Table from 1-away to 9-away ([Interactive Match Equity & Take Point Tool](https://piprank.com/match-equity-table)).
4. **`piprank_elo_titles.csv`** - K=32 Elo rating ladder from Novice to Super Grandmaster ([Interactive Elo Calculator](https://piprank.com/elo-calculator)).

## Quick Reference: All 15 Backgammon Opening Rolls

| Roll | Optimal Move | Nickname | Interactive Visual Guide |
| :--- | :--- | :--- | :--- |
| `3-1` | `8/5 6/5` | The Golden 5-Point | [SVG Guide](https://piprank.com/openings/3-1) |
| `6-1` | `13/7 8/7` | The Bar Point | [SVG Guide](https://piprank.com/openings/6-1) |
| `4-2` | `8/4 6/4` | The 4-Point Lock | [SVG Guide](https://piprank.com/openings/4-2) |
| `5-3` | `8/3 6/3` | The 3-Point Builder | [SVG Guide](https://piprank.com/openings/5-3) |
| `6-5` | `24/13` | Lover's Leap | [SVG Guide](https://piprank.com/openings/6-5) |
| `6-4` | `24/14` | The Safe Runner | [SVG Guide](https://piprank.com/openings/6-4) |
| `6-3` | `24/15` | The Split or Run | [SVG Guide](https://piprank.com/openings/6-3) |
| `6-2` | `24/18 13/11` | The High Bar Split | [SVG Guide](https://piprank.com/openings/6-2) |
| `5-4` | `13/8 13/9` | Double Outer Builders | [SVG Guide](https://piprank.com/openings/5-4) |
| `5-2` | `13/8 13/11` | Safe & Flexible Builders | [SVG Guide](https://piprank.com/openings/5-2) |
| `4-3` | `13/9 13/10` | The Classic Double Builder | [SVG Guide](https://piprank.com/openings/4-3) |
| `3-2` | `13/10 13/11` | Smooth Builders | [SVG Guide](https://piprank.com/openings/3-2) |
| `5-1` | `13/8 24/23` | The 23-Point Split | [SVG Guide](https://piprank.com/openings/5-1) |
| `4-1` | `13/9 24/23` | Builder & Clean Split | [SVG Guide](https://piprank.com/openings/4-1) |
| `2-1` | `13/11 24/23` | Flexible Split or Slot | [SVG Guide](https://piprank.com/openings/2-1) |

## Interactive Browser Tools & Strategy Guides

- [Play Backgammon & Mahbusa Online Free (Web)](https://piprank.com/)
- [Backgammon Pip Count & Race Calculator (Keith / Kleinman / Thorp)](https://piprank.com/pip-calculator)
- [Backgammon Dice & Hit Probability Calculator](https://piprank.com/dice-calculator)
- [Backgammon Doubling Cube Equity Calculator](https://piprank.com/cube-calculator)
- [Kazaross-XG2 Match Equity Table & Take Points](https://piprank.com/match-equity-table)
- [Backgammon Elo Rating Calculator](https://piprank.com/elo-calculator)
- [Backgammon Variant Comparisons (Mahbusa, Long Nardy, Tavla, Fevga)](https://piprank.com/compare)
- [How to Play Mahbusa / Plakoto / Tapa](https://piprank.com/mahbusa)

## Mobile Apps

- [PipRank on Apple App Store (iOS & iPadOS)](https://apps.apple.com/app/id6830004627)
- [PipRank on Google Play (Android)](https://play.google.com/store/apps/details?id=com.oreldm.backgammon)


## Mirrors & Archival Citations

- **Zenodo (CERN Permanent DOI):** [https://doi.org/10.5281/zenodo.25697883](https://zenodo.org/records/25697883) (Concept DOI: `10.5281/zenodo.25697882`)
- **Kaggle Public Dataset:** [https://www.kaggle.com/datasets/oreldm/piprank-open-backgammon-reference-dataset](https://www.kaggle.com/datasets/oreldm/piprank-open-backgammon-reference-dataset)
- **Hugging Face Dataset:** [https://huggingface.co/datasets/oreldm/backgammon-open-data](https://huggingface.co/datasets/oreldm/backgammon-open-data)
- **GitHub Repository:** [https://github.com/Oreldm/backgammon-open-data](https://github.com/Oreldm/backgammon-open-data)
- **GitHub Gist Quick Sheet:** [https://gist.github.com/Oreldm/5069bc714047172a8c57842439f40f87](https://gist.github.com/Oreldm/5069bc714047172a8c57842439f40f87)
- **Official Website & Calculators:** [https://piprank.com/](https://piprank.com/)

## Citation

```bibtex
@dataset{piprank_backgammon_open_data_2026,
  author       = {PipRank Research},
  title        = {PipRank Open Backgammon Reference Dataset: Opening Rolls, 36-Roll Hit Probabilities, Match Equity Table & Elo Ladder},
  year         = {2026},
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.25697883},
  url          = {https://piprank.com/}
}
```

## License

Released under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. Attribution: `PipRank (https://piprank.com/)`.

## Companion Open-Source Tools, Spaces & Datasets (PipRank)

- **Play Free Online (Zero Forced Ads):** [piprank.com](https://piprank.com/) | [No-Ads Backgammon](https://piprank.com/backgammon-no-ads) | [Watch Live Games](https://piprank.com/watch-live-backgammon)
- **Interactive Calculators:** [Fair CSPRNG Dice Roller](https://piprank.com/backgammon-dice-roller) | [Pip & Keith Count](https://piprank.com/pip-calculator) | [36-Roll Hit Odds](https://piprank.com/dice-calculator) | [Doubling Cube Equity](https://piprank.com/cube-calculator) | [Elo Calculator](https://piprank.com/elo-calculator)
- **Mahbusa / Plakoto / Tapa Rules Engine:** [GitHub](https://github.com/Oreldm/mahbusa-plakoto-engine) | [Docs](https://oreldm.github.io/mahbusa-plakoto-engine/)
- **Interactive Hugging Face Space:** [huggingface.co/spaces/oreldm/backgammon-math-toolkit](https://huggingface.co/spaces/oreldm/backgammon-math-toolkit)
- **Open Datasets (CC BY 4.0):** [Kaggle Reference Dataset](https://www.kaggle.com/datasets/oreldm/piprank-open-backgammon-reference-dataset) | [Kaggle Mahbusa & Variants](https://www.kaggle.com/datasets/oreldm/mahbusa-plakoto-tapa-and-backgammon-variants-rules) | [Hugging Face Variants](https://huggingface.co/datasets/oreldm/mahbusa-plakoto-tapa-rules-dataset) | [Zenodo DOI](https://zenodo.org/records/25697883)
- **Engineering Write-Up (DEV.to):** [Eliminating Modulo Bias in Backgammon Dice (CSPRNG Rejection Sampling)](https://dev.to/oreldamari/eliminating-modulo-bias-in-backgammon-dice-csprng-rejection-sampling-live-spectating-in-webgl-oj3)
- **Cheat Sheet Gist:** [Doubling Cube, Keith Count & Crawford Rule](https://gist.github.com/Oreldm/707b3cd70151a317e315de74f465fc77)
