# 🔍 Cluster Feature Selector — Random Forest + TreeSHAP

> Given any tabular dataset with cluster labels, this tool identifies the **top-3 features** that best distinguish a target cluster from all others — using a one-vs-all Random Forest classifier explained by TreeSHAP.

---

## 📋 Table of Contents

- [What It Does](#-what-it-does)
- [Toponymy Integration](#-toponymy-integration)
- [MITRE ATT&CK Integration](#-mitre-attck-integration)
- [Requirements](#-requirements)
- [Installation](#-installation)
- [Prepare Your Dataset](#-prepare-your-dataset)
- [Quick Start](#-quick-start)
- [Usage as a Python Function](#-usage-as-a-python-function)
- [Usage from the Command Line](#-usage-from-the-command-line)
- [Function Reference](#-function-reference)
- [Understanding the Output](#-understanding-the-output)
- [Why TreeSHAP over Traditional SHAP?](#-why-treeshap-over-traditional-shap)
- [How It Works](#-how-it-works)
- [Troubleshooting](#-troubleshooting)

---

## 🎯 What It Does

`top-cluster-features-selector-using-treeshap.py` trains a **one-vs-all binary Random Forest** to separate a chosen cluster from all others, then runs **TreeSHAP** to rank every feature by how much it influences that prediction. The result is the **top-K feature names** (default: 3) that most strongly characterise the target cluster.

```
Your CSV  ──►  Binary RF (cluster N vs. rest)  ──►  TreeSHAP  ──►  ["feat_a", "feat_b", "feat_c"]
```

---

## 🗺️ Toponymy Integration

This tool plugs directly into a **Toponymy pipeline** — the process of automatically assigning meaningful, human-readable names to machine-generated clusters.

Once the top-3 discriminating features are extracted, they can be passed to any LLM to generate a descriptive cluster name:

```python
from top_cluster_features_selector_using_treeshap import get_top_features
import anthropic

# Step 1 — extract the top features for the target cluster
top3 = get_top_features("your_data.csv", cluster_id=0, verbose=False)

# Step 2 — ask an LLM to name the cluster based on those features
client  = anthropic.Anthropic()
prompt  = (
    f"I have a cluster of network events characterised by these three "
    f"discriminating features: {top3}. "
    f"Suggest a concise, descriptive name for this cluster that captures "
    f"its behaviour or threat profile."
)
message = client.messages.create(
    model      = "claude-opus-4-6",
    max_tokens = 256,
    messages   = [{"role": "user", "content": prompt}]
)
print(f"Suggested cluster name: {message.content[0].text}")
```

The full four-stage Toponymy pipeline:

| Stage | Step | Description |
|:---:|---|---|
| **1** | Represent | Vectorise raw telemetry (TF-IDF, embeddings, …) |
| **2** | Cluster | Group samples (K-Means, HDBSCAN, …) |
| **3** | Characterise | **[THIS TOOL]** Extract top-3 TreeSHAP features per cluster |
| **4** | Name | Pass features to an LLM → human-readable cluster label |

> **Why only 3 features?**  
> LLMs produce sharper, more grounded names when given a small set of highly discriminating signals rather than a long undifferentiated list. Three features strike the right balance between specificity and conciseness.

---

## ⚔️ MITRE ATT&CK Integration

> [!WARNING]
> In cybersecurity datasets (such as DARPA OpTC process-tree telemetry), the top-3 features returned by TreeSHAP are often **low-level technical fields** — e.g. `parent_pid`, `image_load_count`, `registry_write_count`. Feeding these directly to an LLM may produce cluster names that are technically accurate but **not meaningful** to threat analysts.

**Recommended solution: ground the features in MITRE ATT&CK before naming.**

```
top-3 features
      │
      ▼
MITRE ATT&CK lookup
(feature value → Technique ID + Tactic)
      │
      ▼
LLM prompt enriched with ATT&CK context
      │
      ▼
Cluster name grounded in threat intelligence
(e.g. "Credential Access via LSASS Memory Dumping")
```

### Example enriched prompt

```python
from top_cluster_features_selector_using_treeshap import get_top_features

top3 = get_top_features("your_data.csv", cluster_id=0, verbose=False)

attack_context = {
    "registry_write_count": "T1112 — Modify Registry (Defense Evasion)",
    "image_load_count":     "T1129 — Shared Modules (Execution)",
    "parent_process_name":  "T1059 — Command and Scripting Interpreter (Execution)",
}

enriched = [
    f"{feat}  →  {attack_context.get(feat, 'unknown technique')}"
    for feat in top3
]

prompt = (
    "I have a cluster of process-tree events. "
    "The most discriminating features and their MITRE ATT&CK mappings are:\n"
    + "\n".join(f"  • {e}" for e in enriched)
    + "\nSuggest a concise threat-actor behaviour name for this cluster."
)
```

### Automating ATT&CK lookups

```bash
pip install attackcti
```

```python
from attackcti import attack_client

client     = attack_client()
techniques = client.get_techniques()
# filter by keyword matching your feature names / values
```

### When to use ATT&CK enrichment

| Situation | Recommendation |
|---|---|
| Features are **semantic** (e.g. `attack_type`, `protocol`, `service`) | Raw features → LLM is usually sufficient |
| Features are **low-level numeric** (e.g. `pid`, `byte_count`, `load_count`) | Always enrich with ATT&CK before naming |
| Dataset is **network flow** or **process-tree telemetry** | Strongly recommended |
| Dataset is **non-security** (e.g. finance, healthcare) | ATT&CK not applicable; use a domain ontology instead |

---

## 📦 Requirements

| Package | Version |
|---|---|
| Python | `>= 3.9` |
| scikit-learn | `>= 1.2` |
| shap | `>= 0.41` |
| pandas | `>= 1.5` |
| numpy | `>= 1.23` |

---

## ⚙️ Installation

**Clone or download**

```bash
# Option A — clone the whole repo
git clone https://github.com/your-username/your-repo.git
cd your-repo

# Option B — download just the script
curl -O https://raw.githubusercontent.com/your-username/your-repo/main/top-cluster-features-selector-using-treeshap.py
```

**Install dependencies**

```bash
pip install scikit-learn shap pandas numpy
```

> [!TIP]
> Using a virtual environment is recommended:
> ```bash
> python -m venv .venv
> source .venv/bin/activate        # Windows: .venv\Scripts\activate
> pip install scikit-learn shap pandas numpy
> ```

---

## 🗂️ Prepare Your Dataset

Your CSV (or DataFrame) must follow two rules:

| Rule | Detail |
|---|---|
| **Cluster column** | One column must hold integer cluster IDs. Supported names (auto-detected): `cluster`, `Cluster`, `cluster_id`, `ClusterID`, `cluster_label`, `label`, `Label`, `y` |
| **Feature columns** | All other columns are treated as features. Numeric and categorical columns are both supported — categoricals are encoded automatically |

**Minimal example**

```
feature_1, feature_2, feature_3, cluster
0.12,      5,         "tcp",     0
0.98,      2,         "udp",     1
0.45,      8,         "tcp",     0
```

> **Missing values** are filled with `0` automatically.  
> **Constant columns** are dropped automatically.

---

## 🚀 Quick Start

```bash
python top-cluster-features-selector-using-treeshap.py --dataset your_data.csv --cluster 0
```

```
=================================================================
  TOP 3 FEATURES — Cluster 0
=================================================================
  #1  duration
  #2  src_bytes
  #3  dst_bytes
=================================================================

Result: ['duration', 'src_bytes', 'dst_bytes']
```

---

## 🐍 Usage as a Python Function

**Basic call**

```python
from cluster_shap_rf import get_top_features

top3 = get_top_features("your_data.csv", cluster_id=0)
# ['duration', 'src_bytes', 'dst_bytes']
```

**Pass an already-loaded DataFrame**

```python
import pandas as pd
from cluster_shap_rf import get_top_features

df   = pd.read_csv("your_data.csv")
top3 = get_top_features(df, cluster_id=0)
```

**Retrieve more (or fewer) top features**

```python
top5 = get_top_features("your_data.csv", cluster_id=0, top_k=5)
```

**Silent mode** — useful inside a larger pipeline

```python
top3 = get_top_features("your_data.csv", cluster_id=0, verbose=False)
```

**Loop over all clusters**

```python
import pandas as pd
from cluster_shap_rf import get_top_features

df       = pd.read_csv("your_data.csv")
clusters = sorted(df["cluster"].unique())

results = {}
for cid in clusters:
    results[cid] = get_top_features(df, cluster_id=cid, verbose=False)
    print(f"Cluster {cid}: {results[cid]}")
```

---

## 💻 Usage from the Command Line

```bash
# Default — cluster 0, top 3 features
python top-cluster-features-selector-using-treeshap.py

# Specify dataset path
python top-cluster-features-selector-using-treeshap.py --dataset /path/to/your_data.csv

# Target a different cluster
python top-cluster-features-selector-using-treeshap.py --dataset your_data.csv --cluster 2

# Return top 5 features
python top-cluster-features-selector-using-treeshap.py --dataset your_data.csv --cluster 0 --top-k 5

# Suppress all output except the final result
python top-cluster-features-selector-using-treeshap.py --dataset your_data.csv --cluster 0 --quiet
```

**All CLI flags**

| Flag | Type | Default | Description |
|---|---|---|---|
| `--dataset` | `string` | `DARPA_OpTC_50k_ProcessTree-2.csv` | Path to the CSV file |
| `--cluster` | `int` | `0` | Target cluster ID |
| `--top-k` | `int` | `3` | Number of top features to return |
| `--quiet` | flag | off | Suppress verbose output |

---

## 📖 Function Reference

```python
get_top_features(
    dataset    : str | Path | pd.DataFrame,
    cluster_id : int  = 0,
    top_k      : int  = 3,
    verbose    : bool = True,
) -> list[str]
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `dataset` | `str`, `Path`, or `pd.DataFrame` | — | CSV file path or a DataFrame already in memory |
| `cluster_id` | `int` | `0` | The cluster whose features you want to explain |
| `top_k` | `int` | `3` | How many top features to return |
| `verbose` | `bool` | `True` | Print step-by-step progress and evaluation metrics |

**Returns** `list[str]` — feature names ordered from most to least discriminating.

**Raises**
- `FileNotFoundError` — if the given file path does not exist.
- `ValueError` — if `cluster_id` is not present in the cluster column.

---

## 📊 Understanding the Output

**Full verbose log**

```
=================================================================
  get_top_features | cluster_id=0 | top_k=3
=================================================================
  Dataset shape  : (50000, 24)
  Cluster column : 'cluster'

  Cluster distribution:
  0    18200
  1     9400
  2    22400

  Target         : Cluster 0
  In-cluster     : 18200 samples  (label = 1)
  Out-of-cluster : 31800 samples  (label = 0)
  Features : 23  |  Train : 40000  |  Test : 10000

  Training Random Forest (Cluster 0 vs. Rest) ...
  Done — 300 trees built.

  Evaluation:
  ROC-AUC : 0.9741

                  precision  recall  f1-score  support
  Other Clusters   0.9600    0.9712    0.9656     6360
  Cluster 0        0.9401    0.9198    0.9298     3640

  TreeSHAP feature ranking:
  Rank   Feature                                    Mean |SHAP|
  ──────────────────────────────────────────────────────────────
  1      duration                                      0.043210  ◄
  2      src_bytes                                     0.031874  ◄
  3      dst_bytes                                     0.028901  ◄
  4      protocol_type                                 0.017233

=================================================================
  TOP 3 FEATURES — Cluster 0
=================================================================
  #1  duration
  #2  src_bytes
  #3  dst_bytes
=================================================================
```

**Key metrics**

| Term | Meaning |
|---|---|
| **ROC-AUC** | How well the model separates the target cluster from the rest. Closer to `1.0` is better. |
| **Mean \|SHAP\|** | Average absolute Shapley value across all test samples. Higher = more influential for distinguishing this cluster. |

---

## ⚡ Why TreeSHAP over Traditional SHAP?

This tool uses `shap.TreeExplainer` — the **TreeSHAP** algorithm — rather than the general-purpose SHAP estimators (`KernelSHAP`, `PermutationExplainer`, etc.). The choice is deliberate and has meaningful consequences for both runtime and correctness.

### The problem with traditional SHAP

KernelSHAP estimates Shapley values by sampling feature coalitions and fitting a weighted linear model around each prediction. This makes it:

- **Model-agnostic** — it treats the classifier as a black box and queries it repeatedly
- **Slow at scale** — requires O(2^d) coalition evaluations per sample, or a large number of Monte Carlo samples to approximate them
- **Approximate** — because the coalition space is sampled rather than exhausted, results can vary across runs and are sensitive to the number of background samples chosen

For a Random Forest with tens of thousands of test samples and dozens of features — exactly the regime this tool operates in — KernelSHAP can take **hours** and still produce noisy rankings.

### What TreeSHAP does differently

TreeSHAP (Lundberg et al., 2018) exploits the **internal structure of tree-based models** to compute exact Shapley values in polynomial time. Instead of querying the model as a black box, it traverses each decision tree analytically, tracking how each feature contributes to the prediction as data flows through the branches.

| Property | KernelSHAP | TreeSHAP |
|---|:---:|:---:|
| **Exactness** | Approximate (sampled) | ✅ Exact (analytic) |
| **Complexity per sample** | O(TL · 2^d) | ✅ O(TLD²) |
| **Speed on Random Forest** | Hours | ✅ Seconds to minutes |
| **Variance across runs** | Yes (sampling noise) | ✅ None (deterministic) |
| **Handles feature interactions** | No | ✅ Yes (TreeSHAP-Interactions) |
| **Background data required** | Large sample needed | ✅ Minimal |

*T = number of trees · L = max leaves · D = max depth*

### Concrete impact for this pipeline

With the one-vs-all Random Forest used here (300 trees, up to 50 k samples):

| Method | Runtime (10k samples, 23 features) | Ranking stability |
|---|---|---|
| KernelSHAP | 20 – 60 minutes | May shift between runs |
| **TreeSHAP** | **< 60 seconds** | **Identical across runs** |

Beyond speed, exactness matters directly for the downstream Toponymy step. When top-3 features are passed to an LLM for cluster naming, even small ranking instabilities — feature A versus feature B at position 2 — can produce meaningfully different cluster names. TreeSHAP eliminates that source of noise entirely.

### Why not use Random Forest's built-in feature importance?

Scikit-learn's `feature_importances_` (Mean Decrease in Impurity, MDI) is fast but carries two well-documented biases:

- **Overestimates high-cardinality features** (e.g. `pid`, `port_number`) because they offer more candidate split points
- **Does not distinguish cluster-specific contributions** — it reports average impurity reduction across all trees and all classes, not the contribution specific to the target cluster

TreeSHAP values are computed **per sample and per class**, then averaged. The ranking therefore reflects how each feature drives the one-vs-all binary decision for the target cluster specifically — not a diluted global average.

### Summary

TreeSHAP is the right choice here because it is the only method that is simultaneously:

| Criterion | Why it matters here |
|---|---|
| **Fast** | Practical in a pipeline looping over many clusters |
| **Exact** | Cluster characterisation is reproducible run-to-run |
| **Cluster-specific** | Shapley values are computed for the binary one-vs-all target |
| **Unbiased** | No cardinality bias for the high-cardinality numeric features common in endpoint telemetry |

> **Reference:** Lundberg, S. M., Erion, G., Chen, H., et al. (2020). From local explanations to global understanding with explainable AI for trees. *Nature Machine Intelligence*, 2, 56–67. https://doi.org/10.1038/s42256-019-0138-9

---

## 🔧 How It Works

```
Step 1 — Load & Preprocess
         Detect cluster column → build binary label (1 = target, 0 = rest)
         Label-encode categoricals → fill NaN with 0 → 80/20 stratified split

Step 2 — Train Random Forest
         300 trees · balanced class weights (handles imbalanced clusters)
         Trained on 80% of the data

Step 3 — Evaluate
         ROC-AUC + classification report on the held-out 20% test set

Step 4 — TreeSHAP
         shap.TreeExplainer computes exact Shapley values for every test
         sample → features ranked by mean absolute SHAP value

Step 5 — Return top-K
         The K feature names with the highest mean |SHAP| are returned
```

---

## 🛠️ Troubleshooting

**`FileNotFoundError: Dataset not found`**

Use an absolute path:
```python
get_top_features("/absolute/path/to/your_data.csv", cluster_id=0)
```

**`ValueError: Cluster 5 not found`**

Check which cluster IDs actually exist:
```python
import pandas as pd
df = pd.read_csv("your_data.csv")
print(df["cluster"].unique())
```

**`No cluster column found — using last column`**

Rename the cluster column to one of the supported names before calling the function:
```python
df = df.rename(columns={"my_custom_cluster_col": "cluster"})
get_top_features(df, cluster_id=0)
```

---

<div align="center">

Made for the [Toponymy](https://github.com/your-username/toponymy) pipeline · Powered by [SHAP](https://github.com/shap/shap) + [scikit-learn](https://scikit-learn.org)

</div>
