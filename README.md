# First Click Product Recommendations for New Visitors

UC San Diego · CSE 158/258 · Assignment 2

Most visitors to this store appear in only one session (87.1%), so their first product view is often all we know about them. We use that first view in a visitor’s first observed session to predict the next distinct product they view. In the retrospective evaluation window, symmetrized M2 achieved 35.42% HR@10, compared with 33.48% for directed M2.

[Notebook with code and results](workbook.ipynb) · [HTML export](workbook.html)

1. [Predictive task](#1-predictive-task)
2. [Exploratory analysis, data collection, and preprocessing](#2-exploratory-analysis-data-collection-and-preprocessing)
3. [Modeling](#3-modeling)
4. [Evaluation](#4-evaluation)
5. [Discussion of related work](#5-discussion-of-related-work)

## 1. Predictive task

Given the first viewed item and its category when known, return ten other items from the fitted catalog. For the view sequence `A, A, B, C`, the input is `A` and the target is `B`. The first view and the target must both take place within the same evaluation window. A session with a first view and no valid target still counts toward coverage and the commerce funnel.

## 2. Exploratory analysis, data collection, and preprocessing

We use [Retailrocket](https://www.kaggle.com/datasets/retailrocket/ecommerce-dataset), an anonymized event log from one retailer. In the full log, 85.1% of sessions with a product view contain one distinct product. Among viewed products, 63.9% appear in fewer than five sessions. Short visits and sparse item histories motivate the first-view task and its fallbacks.

We split sessions after more than 30 minutes of inactivity and collapse consecutive duplicate product views. For each fit, we use view sessions whose final event occurred more than 30 minutes before the cutoff. We exclude fit sessions with more than 50 distinct products and use the latest category record strictly before the cutoff.

### Download the data

Download the archive from the [Kaggle dataset page](https://www.kaggle.com/datasets/retailrocket/ecommerce-dataset) and extract it into `data/retailrocket/` from the repository root. With the [Kaggle CLI](https://github.com/Kaggle/kaggle-cli) configured, you can run:

```bash
mkdir -p data/retailrocket
kaggle datasets download retailrocket/ecommerce-dataset -p data/retailrocket --unzip
```

| File | Use |
| --- | --- |
| `events.csv` | Timestamped views, adds, and transactions for sessions, labels, and the SQL funnel |
| `item_properties_part1.csv`, `item_properties_part2.csv` | Product categories as of each fit cutoff |
| `category_tree.csv` | Parent categories for the low-support fallback ablation |

### Run the notebook

From the repository root, run:

```bash
python -m pip install numpy pandas scipy matplotlib torch ipykernel nbconvert
python -m nbconvert --to notebook --execute --ExecutePreprocessor.timeout=1500 --inplace workbook.ipynb
python -m nbconvert --to html workbook.ipynb
```

The execute command refreshes the saved outputs. The saved outputs come from a CUDA run (Python 3.10, PyTorch 2.13). The notebook also runs on CPU: count-based results are identical, while FMC (M3) scores can differ by a few tenths of a percentage point. Set `RETAILROCKET_DATA` to use a different data directory. The SQL funnel uses Python’s built-in SQLite module.

## 3. Modeling

| Policy | How it ranks products |
| --- | --- |
| B0, B1, B2 | Global popularity, lifetime category popularity, and recent category popularity, based on counts of viewing sessions |
| M1 | Item Jaccard similarity over sessions that viewed the products |
| M2 | Distance-weighted transitions within each session. The matched symmetric variant pools forward and reverse counts with the same weights and fallback. |
| M3 | Factorized Markov chain (FMC) with optional item-category embeddings |
| M4 | Directed M2 first, then Jaccard, category popularity, and global popularity. The parent-category variant adds a fallback for queries with fewer than five fit sessions. |

We use sparse matrices for Jaccard and transition counts. FMC learns embeddings and scores the catalog in batches. The FMC validation runs compare BPR and sampled softmax with matched negatives. A separate in-batch softmax run estimates the sampling correction from training destination frequencies.

## 4. Evaluation

We selected settings on earlier UTC validation windows and refit on eligible history before September 4, 2015. The final evaluation window ran from September 4 to September 18, 2015 (UTC, end date exclusive). This window was inspected in an earlier project iteration, so we report its results as retrospective comparisons. Validation selected a transition window of three retained views, a 14-day popularity lookback, and five epochs of in-batch softmax for FMC.

HR@10 measures whether the observed target is in the top ten. MRR@10 gives more weight to hits near the top. We score **16,325** labeled cases out of **127,535** first sessions with an in-window view (**12.80%** coverage). The **729** targets outside the fitted catalog count as misses.

| Policy | HR@10 | MRR@10 |
| --- | ---: | ---: |
| B0 Global popularity | 0.43% | 0.0008 |
| B1 Category popularity | 18.39% | 0.0725 |
| B2 Recent category popularity | 19.65% | 0.0781 |
| M1 Item Jaccard | 31.82% | 0.1588 |
| M2 Directed | 33.48% | 0.1761 |
| **M2 Symmetrized** | **35.42%** | **0.1821** |
| M3 FMC | 29.40% | 0.1378 |
| M3 FMC without category | 28.14% | 0.1389 |
| M4 Back-off | 33.98% | 0.1787 |
| M4 Back-off + parent category | 33.98% | 0.1787 |

- **Direction.** Symmetrized M2 led directed M2 by **1.94 percentage points** (paired 95% CI **[1.57, 2.33]**).
- **Back-off.** M4 led B1 by **15.60 pp** (paired 95% CI **[14.92, 16.26]**). Relative to directed M2, the fallback added 175 hits and displaced 93, for a net gain of 82.
- **Sparse queries.** For queries with zero to four fit sessions, recent popularity was down 0.11 pp versus lifetime category popularity. Parent-category fallback left HR@10 unchanged. Adding category embeddings to FMC raised its HR@10 by 7.05 pp in this group.

The ordered SQL funnel shows **127,535** first sessions with a view, **2,059** with a later add to cart, and **477** with a transaction after that add. These counts describe historical behavior. 

## 5. Discussion of related work

The strongest counting policy scored above the tested FMC in our one-view setup. That is consistent with the strong neighborhood results on Retail Rocket in Ludewig et al. Maher et al. also found competitive neighborhood methods, alongside strong neural results under a different evaluation protocol. We compare those patterns qualitatively because the tasks and evaluation populations differ.

- [Ludewig et al. (2021), Empirical Analysis of Session-Based Recommendation Algorithms](https://doi.org/10.1007/s11257-020-09277-1)
- [Maher et al. (2022), Comprehensive Empirical Evaluation of Deep Learning Approaches for Session-Based Recommendation in E-Commerce](https://doi.org/10.3390/e24111575)
- [Ji et al. (2023), A Critical Study on Data Leakage in Recommender System Offline Evaluation](https://arxiv.org/abs/2010.11060)
- [Rendle et al. (2010), Factorizing Personalized Markov Chains for Next-Basket Recommendation](https://doi.org/10.1145/1772690.1772773)
- [Yi et al. (2019), Sampling-Bias-Corrected Neural Modeling for Large Corpus Item Recommendations](https://doi.org/10.1145/3298689.3346996)
