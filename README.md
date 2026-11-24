# Cold-Start Product Recommendations for First-Time Shoppers

UC San Diego · CSE 158/258 · Assignment 2

Can a shopper’s first product view help us recommend the next product they will browse? We compare three ranking policies on anonymized e-commerce logs and use a SQL funnel to describe what shoppers do during their first observed visit.

## Download the dataset

Download the original [Retailrocket Recommender System Dataset](https://www.kaggle.com/datasets/retailrocket/ecommerce-dataset) from Kaggle. From the repository root, extract the four CSV files into the suggested local folder `data/retailrocket/`. Keep the raw files out of version control.

If you already have the [Kaggle CLI](https://github.com/Kaggle/kaggle-cli) configured, run:

```bash
mkdir -p data/retailrocket
kaggle datasets download retailrocket/ecommerce-dataset -p data/retailrocket --unzip
```

| File | Use |
| --- | --- |
| `events.csv` | Timestamped product views, add-to-cart events and transactions. We use visitor IDs and event order to reconstruct sessions. |
| `item_properties_1.csv` and `item_properties_2.csv` | Timestamped product properties. We combine both files and use the latest category recorded before each model fit cutoff. |
| `category_tree.csv` | Parent–child relationships for product categories. |

## Prediction task

At the first product view in a visitor ID’s first observed session, return up to 10 ranked product IDs, excluding the product already viewed. The target is the first later view of a different product in the same session. For example, for the view sequence `A → A → B`, the input item is `A` and the target is `B`.

We start a new session after more than 30 minutes of inactivity. “First-time” refers to the first session visible in the dataset.

## Ranking policies

| Policy | Ranking rule |
| --- | --- |
| **B0 · Global popularity** | Rank items by the number of historical sessions in which they were viewed. |
| **B1 · Category popularity** | Rank popular items in the category of the first viewed product. Fill remaining slots with globally popular items. |
| **M1 · Item Jaccard** | Rank items by how often they were viewed in the same historical sessions as the first product, normalized by the union of their session sets. Fill remaining slots using B1. |

## Offline evaluation

We split the logs chronologically. The final 14 complete UTC days form the test window, the preceding 14 complete days form the validation window, and earlier history is used for the initial fit. For the final test, we refit using sessions completed before the test cutoff and hold the rankings fixed throughout the test window.

All three policies use the same candidate catalog and labeled test sessions. **Hit Rate@10** is the share of first sessions with a distinct next view whose target appears in the top 10. Targets outside the fit catalog count as misses. The primary comparison is **M1 versus B1**, reported in percentage points with a paired 95% bootstrap confidence interval. We also report results by the first viewed product’s category and show what share of first sessions had a distinct next view.

## First-visit funnel and rollout decision

The SQL funnel counts first sessions with a product view, an add-to-cart after that view, and a transaction after the add-to-cart. Single-item visits stay in the funnel denominator. We use the offline results to identify where item similarity is worth piloting. A randomized online test would measure its effect on the share of assigned visitors who add to cart within 30 minutes.

## References

- Retailrocket. [Retailrocket Recommender System Dataset](https://www.kaggle.com/datasets/retailrocket/ecommerce-dataset).
- Ludewig et al. (2021). [Empirical Analysis of Session-Based Recommendation Algorithms](https://doi.org/10.1007/s11257-020-09277-1).
- Maher et al. (2022). [Comprehensive Empirical Evaluation of Deep Learning Approaches for Session-Based Recommendation in E-Commerce](https://doi.org/10.3390/e24111575).
- Ji et al. (2023). [A Critical Study on Data Leakage in Recommender System Offline Evaluation](https://arxiv.org/abs/2010.11060).
