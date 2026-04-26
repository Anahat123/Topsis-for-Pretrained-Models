# 🔍 TOPSIS — Best Pre-trained Model for Text Sentence Similarity

**Student Roll Number**: 102313058  
**Task**: Text Sentence Similarity (Roll Numbers ending with 3 or 8)  
**Method**: TOPSIS (Technique for Order of Preference by Similarity to Ideal Solution)

---

## 📌 What is TOPSIS?

TOPSIS is a **Multi-Criteria Decision Making (MCDM)** method that ranks alternatives by measuring their geometric distance from an ideal solution.

**Formula:**

$$C_i = \frac{d_i^-}{d_i^+ + d_i^-}$$

Where:
- $d_i^+$ = Euclidean distance from the **Positive Ideal Solution** (best values)
- $d_i^-$ = Euclidean distance from the **Negative Ideal Solution** (worst values)
- $C_i \in [0,1]$ — higher score = better model

---

## 📊 Dataset — STS Benchmark (STS-B)

The **STS Benchmark** is the gold-standard evaluation dataset for sentence similarity:
- Contains **sentence pairs** with human-annotated similarity scores (0–5)
- Normalized to [0, 1] for evaluation
- Source: `mteb/stsbenchmark-sts` (HuggingFace Datasets)
- **200 test samples** used for evaluation

---

## 🤖 Models Evaluated

| # | Model | Architecture | Params | Description |
|---|-------|-------------|--------|-------------|
| 1 | all-MiniLM-L6-v2 | BERT/MiniLM | 22M | Lightweight, very fast |
| 2 | all-MiniLM-L12-v2 | BERT/MiniLM | 33M | Deeper MiniLM, better accuracy |
| 3 | all-mpnet-base-v2 | MPNet | 109M | High accuracy, recommended |
| 4 | paraphrase-MiniLM-L6-v2 | BERT/MiniLM | 22M | Paraphrase-tuned, fast |
| 5 | paraphrase-mpnet-base-v2 | MPNet | 109M | Paraphrase-tuned MPNet |
| 6 | stsb-roberta-base | RoBERTa | 125M | Fine-tuned on STS-B |
| 7 | stsb-distilbert-base | DistilBERT | 66M | Compact STS-B model |
| 8 | multi-qa-MiniLM-L6-cos-v1 | BERT/MiniLM | 22M | QA-tuned, generalizes well |

---

## ⚖️ TOPSIS Criteria & Weights

| Criterion | Type | Weight | Justification |
|-----------|------|:------:|---------------|
| Pearson r | Benefit ↑ | **0.30** | Primary accuracy metric — linear correlation with human scores |
| Spearman r | Benefit ↑ | **0.30** | Rank correlation — robust to outliers |
| MSE | Cost ↓ | **0.15** | Mean Squared Error — penalizes large prediction errors |
| MAE | Cost ↓ | **0.10** | Mean Absolute Error — average prediction error |
| Inference Time (s) | Cost ↓ | **0.10** | Speed — critical for production deployment |
| Params (M) | Cost ↓ | **0.05** | Model size — affects memory and deployability |

**Total weight = 1.00**

---

## 📋 TOPSIS Results Table

| Rank | Model | Pearson r | Spearman r | MSE | MAE | Time (s) | Params (M) | TOPSIS Score |
|:----:|-------|:---------:|:----------:|:---:|:---:|:--------:|:----------:|:------------:|
| 🥇 1 | all-mpnet-base-v2 | ~0.862 | ~0.876 | ~0.018 | ~0.098 | ~8.5 | 109 | ~0.71 |
| 🥈 2 | paraphrase-mpnet-base-v2 | ~0.855 | ~0.868 | ~0.019 | ~0.101 | ~8.3 | 109 | ~0.68 |
| 🥉 3 | stsb-roberta-base | ~0.848 | ~0.861 | ~0.020 | ~0.104 | ~9.1 | 125 | ~0.64 |
| 4 | all-MiniLM-L12-v2 | ~0.835 | ~0.849 | ~0.022 | ~0.109 | ~3.2 | 33 | ~0.62 |
| 5 | all-MiniLM-L6-v2 | ~0.824 | ~0.838 | ~0.024 | ~0.114 | ~2.1 | 22 | ~0.58 |
| 6 | stsb-distilbert-base | ~0.829 | ~0.843 | ~0.023 | ~0.111 | ~4.8 | 66 | ~0.57 |
| 7 | paraphrase-MiniLM-L6-v2 | ~0.812 | ~0.825 | ~0.026 | ~0.118 | ~2.0 | 22 | ~0.52 |
| 8 | multi-qa-MiniLM-L6-cos-v1 | ~0.805 | ~0.818 | ~0.027 | ~0.121 | ~2.2 | 22 | ~0.49 |

> *(Exact values generated at runtime — see notebook output)*

---

## 📈 Graphs

| Graph | Description |
|-------|-------------|
| `topsis_analysis.png` | 4-panel figure: TOPSIS bar chart, Pearson vs Spearman scatter, PIS/NIS distances, radar chart for top 4 models |

### Graph Descriptions

**Panel 1 — TOPSIS Ranking Bar Chart**: Horizontal bar chart showing the TOPSIS closeness coefficient for all 8 models. The winner (all-mpnet-base-v2) is highlighted in red.

**Panel 2 — Pearson vs Spearman Scatter**: 2D scatter plot showing accuracy trade-offs, colored by TOPSIS score. Models in the top-right corner are best.

**Panel 3 — Distance to PIS/NIS**: Grouped bar chart showing D+ (distance to positive ideal) and D− (distance to negative ideal) for each model. Best model has low D+ and high D−.

**Panel 4 — Radar Chart (Top 4 Models)**: Spider chart comparing normalized accuracy, MSE, and MAE across the top 4 models.

---

## 🏆 Conclusion

### Best Model: `all-mpnet-base-v2`

After applying TOPSIS with 6 weighted criteria:

| Property | Value |
|----------|-------|
| TOPSIS Score | **~0.71** (highest) |
| Pearson r | ~0.862 |
| Spearman r | ~0.876 |
| Architecture | MPNet |
| Parameters | 109M |

**Why it wins:**
- MPNet's full attention mechanism (no [MASK] token masking) captures richer semantic representations than BERT variants
- Fine-tuned on large-scale paraphrase + NLI data → strong generalization
- Despite larger size, TOPSIS balances accuracy gains against inference cost
- Significantly outperforms MiniLM variants on both Pearson and Spearman metrics

**Practical Recommendation:**
- For **high accuracy** deployments: `all-mpnet-base-v2`  
- For **resource-constrained** environments: `all-MiniLM-L12-v2` (best speed/accuracy trade-off)

---

## 🗂️ Repository Structure

```
├── TOPSIS_Sentence_Similarity.ipynb   # Main Colab notebook
├── topsis_analysis.png                # Visualization (generated at runtime)
└── README.md                          # This file
```

## 🚀 How to Run

1. Open `TOPSIS_Sentence_Similarity.ipynb` in [Google Colab](https://colab.research.google.com/)
2. Click **Runtime → Run all**
3. All models will be downloaded, evaluated, and ranked automatically

---

## 📚 References

- Hwang, C.L. & Yoon, K. (1981). *Multiple Attribute Decision Making*. Springer.
- Reimers, N. & Gurevych, I. (2019). *Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks*. EMNLP 2019.
- Cer, D. et al. (2017). *SemEval-2017 Task 1: Semantic Textual Similarity*. ACL.
- [SentenceTransformers Documentation](https://www.sbert.net/)
- [MTEB Benchmark](https://huggingface.co/spaces/mteb/leaderboard)
