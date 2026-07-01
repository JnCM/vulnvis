# VulnVis

**VulnVis** is an interactive, graph-based visual analytics framework engineered to decode and map low-level Ethereum Virtual Machine (EVM) execution traces. It uses advanced cognitive mapping principles to transform dense, multi-layered JSON call trees into clear, actionable threat intelligence graph layouts, drastically reducing cognitive load during post-mortem reentrancy exploit forensics.

---

## 🚀 Key Features

* **Deterministic Stack-History Parsing:** Recursively processes complex execution trees while securely isolating actual reentrant loops from benign multi-call layers.
* **Gestalt-Driven Taxonomy:** Automatically maps transaction parameters to pre-attentive human visual perspective (e.g., massive crimson drop-shadow halos for compromised target contracts, purple diamonds for attack vectors).
* **Proportional Scale Fluidity:** Dynamic edge thickness calculation maps capital velocity directly to the width of the graph connections ($W_{edge} = 1.5 + \min(V_{ETH} \cdot 5, 10)$).
* **Force-Directed Graph Manipulation:** Real-time drag-and-drop physics allows auditors to separate heavily clustered multi-protocol execution web frames manually.

---

## 🛠️ Installation & Prerequisites

### 1. Requirements
* Python 3.8+
* An archive node or provider RPC URL that supports the `debug_traceTransaction` namespace (e.g., QuickNode, Dwellir, or Premium Alchemy).

### 2. Dependencies
Install the required packages using `pip`:

```bash
pip install networkx pyvis requests ipython
```

---

## 💻 Usage

1. Open the script file and update the configuration variables with your premium/unlocked RPC provider endpoint and target transaction hash:

```python
YOUR_UNLOCKED_RPC_URL = "[https://eth-mainnet.g.alchemy.com/v2/YOUR_KEY](https://eth-mainnet.g.alchemy.com/v2/YOUR_KEY)" 
TARGET_TX_HASH = "0x8fc90a6c3ee3001cdcbbb685b4fbe67b1fa2bec575b15b0395fea5540d0901ae"

```

2. Execute the python pipeline in Jupyter Notebook, or create a python file and run:

```bash
python vulnvis_map.py

```

3. The pipeline generates a standalone, portable HTML distribution artifact named `TX_HASH.html`. If executed inside a Jupyter Notebook or Google Colab interface, it will render automatically within the execution cell output.

---

## 📊 Visual Legend Directory

| Visual Component | Structural Representation | Psychological Encoding Role |
| --- | --- | --- |
| **Large Crimson Sphere (`#EF4444`) with Glow** | Targeted Victim Address | High-Priority Security Fault Center |
| **Purple Diamond (`#A855F7`) with Shadow** | Exploit Trigger / Attacker Address | Malicious Interceptor Actor Identification |
| **Muted Slate Gray Node (`#64748B`)** | External Component Router / EOA | Standard Infrastructure Element |
| **Dynamic Vector Width Layer** | Size of Ether Capital Value Transfer | Proportional Financial Velocity Scale |

---

## 🛠️ Future Work Trajectory

* **Timeline Scrubbing:** Integrating time-series slider interfaces to replay transaction steps step-by-step.
* **Verified Source Mapping:** Linking node entities directly to target verified code panes from block explorers.
* **Vulnerability Schema Expansion:** Appending algorithmic rulesets to highlight Oracle manipulation frames and malicious `DELEGATECALL` structural hijacks.

