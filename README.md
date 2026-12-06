# IndustryGPT-Specialized-LLM-Bot-Using-Pre-Trained-Model
<div align="center">

# 🏗️ IndustryGPT: Construction

**A domain-adapted small language model that helps engineers, contractors and architects choose sanitaryware, bath & kitchen fittings and plumbing products, answering with exact product codes, MRPs and catalogue pages.**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1UsNFFH9wVIl5jvuko-F4rOkdU80Ak75x?usp=sharing)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Transformers%20%7C%20PEFT-FFD21E)
![Model](https://img.shields.io/badge/Model-Qwen2.5--1.5B--Instruct-6A5ACD)
![Method](https://img.shields.io/badge/Fine--tuning-QLoRA%204--bit-2E8B57)
![GPU](https://img.shields.io/badge/GPU-Colab%20T4-F9AB00?logo=googlecolab&logoColor=white)
![Gradio](https://img.shields.io/badge/Demo-Gradio-FF7C00?logo=gradio&logoColor=white)

</div>

---

## 📑 Table of Contents

- [Overview](#-overview)
- [Results](#-results)
- [How It Works](#%EF%B8%8F-how-it-works)
- [Data](#-data)
- [Model & Training](#-model--training)
- [Live Demo](#-live-demo)
- [Quick Start](#-quick-start)
- [Project Structure](#-project-structure)
- [Adapting to Another Industry](#-adapting-to-another-industry)
- [Limitations & Roadmap](#-limitations--roadmap)
- [Data Sources & Licensing](#-data-sources--licensing)
- [Acknowledgements](#-acknowledgements)

---

## 📌 Overview

On a construction project, every bathroom and kitchen fitting has to be chosen, priced and listed in a bill of quantities, usually by hand from printed price catalogues of about 200 pages each. General-purpose chatbots don't solve this:

| Problem | What a generic chatbot does |
|---|---|
| ❌ **Doesn't know the catalogues** | Invents plausible prices: **79.5%** of answers in our baseline test |
| ❌ **Doesn't know the trade vocabulary** | Misses that an *exposed part* needs a separately sold *concealed body* |
| ❌ **Doesn't understand real queries** | Struggles with phrasing like *"chrome bib tap wall type 3k ke andar"* |

**IndustryGPT** combines two things:

1. 🎯 **Fine-tuning (QLoRA).** It teaches a small model the industry's vocabulary, how users phrase requests, the answer format, and when to say *"I couldn't find it"*.
2. 📚 **Retrieval.** At answer time it looks up the real catalogue rows and reference documents, so facts are never memorised and new price lists need **no retraining**.

> **Design principle:** *Train behaviour, not facts.* Prices change every edition. They live in the searchable data, not in the model weights.

---

## 📊 Results

Evaluated on held-out questions about **product families never seen during training** (150 parser questions, 150 answer questions, 83 price questions without context).

### Understanding the question (query → structured filters)

| Metric | Base model | Base + vocabulary in prompt | **IndustryGPT** |
|---|:---:|:---:|:---:|
| Exact match (whole JSON) | 0.0% | 0.0% | **96.7%** |
| Intent accuracy | 24.7% | 20.7% | **100%** |
| Filter F1 (catalogue terms) | 7.0% | 22.0% | **98.8%** |
| Price-limit accuracy | 64.7% | 62.7% | **100%** |
| Valid JSON | 100% | 87.3% | **100%** |

> 💡 Adding the full vocabulary to the prompt costs **868 extra tokens per query** and still scores 0% exact match. Fine-tuning is both more accurate and cheaper to run.

### Answering

| Metric | Base model | **IndustryGPT** |
|---|:---:|:---:|
| Correct code **and** price (with catalogue rows) | 10.0% | **98.7%** |
| Correct price only (lenient) | 88.0% | **98.7%** |
| **Made-up prices when no data is given** | **79.5%** | **0.0%** |
| Correctly says "not found" when no data is given | 20.5% | **100%** |

<details>
<summary><b>🔍 Example: the same question with no catalogue data</b></summary>

| Question | Base model | IndustryGPT | Actual |
|---|---|---|---|
| What is the MRP of 1063? | `25000` | I couldn't find 1063 in the loaded catalogues… | ₹801 |
| How much does 81616-79 cost? | `Rs. 2500.00` | I couldn't find 81616-79 in the loaded catalogues… | ₹6,942 |

With the catalogue rows retrieved, IndustryGPT answers: *"81616-79 is the JAL Kolab Single Lever Basin Mixer in Bright gold. Its MRP is ₹6,942 (JAL Catalogue 2025, p. 6)."*

</details>

---

## ⚙️ How It Works

```mermaid
flowchart LR
    Q([User question]) --> P[Fine-tuned parser<br/>question → JSON filters]
    P -->|offtopic| O[Polite redirect]
    P -->|explain| K[Search 1,216<br/>knowledge passages]
    K --> E[Answer from references]
    P -->|find / recommend| S[Search 2,347 products<br/>exact code · filters · semantic rank]
    S -->|search request| L[Product list<br/>written from catalogue rows]
    S -->|specific fact| G[Fine-tuned answerer<br/>grounded in retrieved rows]
    E --> R([Answer + sources])
    L --> R
    G --> R
    O --> R
```

| Route | Example | How the answer is produced |
|---|---|---|
| 🚫 **Off-topic** | *"what's the weather in Pune?"* | Fixed polite reply |
| 📋 **Product list** | *"chrome wall mounted bib tap under 3000"* | Written directly from matching catalogue rows, so codes and prices are always exact |
| 🎯 **Grounded fact** | *"What is the MRP of 82362?"* | Fine-tuned model answers **only** from the retrieved rows |
| 📚 **Knowledge** | *"how do I install a concealed stop cock?"* | Answers from retrieved document passages, with references |

Every answer shows the **catalogue rows** or **references** it used, so any price can be checked against the printed page.

---

## 🗂️ Data

### Product catalogues

| Catalogue | Rows |
|---|---:|
| JAL Catalogue 2025 | 1,690 |
| WATERTEC Polymer Bath Fittings Price List 2026 | 292 |
| JAL Sanitaryware Catalog 2026 | 216 |
| Jalaj PTMT Catalogue 2026 | 159 |
| JAL Wellness Catalog 2026 | 29 |
| **Total** | **2,386** |

The catalogues were extracted from print into structured JSON (code, name, category, type, range, finish, mounting, operation, MRP, page), each row checked against the printed page, using the [SpecFinder](https://github.com/DevByAsfiya/SpecFinder) catalogue pipeline.

### Preprocessing

- 🧹 **39 duplicate codes** removed (the same product printed on two pages, identical prices). This leaves **2,347 clean products** in **25 categories** and **888 product groups**.
- 🔤 Text normalised (Unicode NFKC, straight quotes, whitespace). Prices are **never modified**: MRP exactly as printed, from **₹8** to **₹27,22,500**.
- 🧾 Each product is rendered as one labelled line (`code | name | range | type | finish | … | MRP | page`), the format the model reads.
- 🚫 No stemming or stop-word removal, because sub-word tokenizers handle product names and codes like `82550RES25` better without them.

### Knowledge base: 1,216 passages

| Source | Publisher |
|---|---|
| Manual on Water Supply & Treatment, Ch. 15: Water Efficient Plumbing Fixtures | CPHEEO, Ministry of Housing & Urban Affairs |
| Model Building Bye-Laws 2016 | Town & Country Planning Organisation, GoI |
| Roadmap for Rating System for Water Efficient Fixtures | Centre for Science and Environment |
| Water Efficiency and Conservation: A Practitioner's Guide | CSE with MoHUA |
| Water Efficient Plumbing Products (draft standards note) | Bureau of Indian Standards |
| Installation guide: concealed body and exposed part kit | Manufacturer guide |
| Notes printed in the catalogues | JAL, Jalaj, WATERTEC |

### Instruction dataset: 6,104 examples

| Task | Kinds | Purpose |
|---|---|---|
| **A. Query parser** | find · recommend · explain · product code · general construction · off-topic (incl. Hinglish) | Question → structured JSON filters |
| **B. Grounded answering** | price by code / name · details · required part · cheapest / costliest · finishes · **not found** | CONTEXT + question → exact answer |

- ✅ **Correct by construction.** Answers are generated by code from the data, never by an LLM, and an automatic check confirms every code and price exists in its context: **0 problems**.
- 🧪 **Leak-free split by product group:** 5,284 train · 279 validation · 541 test.
- 🛡️ About **10% "not found" examples** teach the model to refuse instead of guessing.

---

## 🧠 Model & Training

| Setting | Value |
|---|---|
| Base model | [`Qwen/Qwen2.5-1.5B-Instruct`](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct) (Apache 2.0) |
| Quantisation | 4-bit NF4 (bitsandbytes), **1.1 GB** of GPU memory |
| Method | QLoRA, rank 16 · alpha 32 · dropout 0.05 · all attention + MLP projections |
| Trainable parameters | **18.5M / 1.56B (1.18%)** |
| Loss | Answer tokens only (prompt masked with `-100`) |
| Optimiser | Paged AdamW 8-bit · LR 2e-4 · cosine · 3% warm-up |
| Batch | 1 × 16 gradient accumulation (effective 16) |
| Precision | fp16 + gradient checkpointing |
| Epochs | 2 (course cap: 25), with early stopping on validation loss |
| Steps | about 660 · best validation loss **0.002** |
| Hardware | Google Colab **T4 (15.6 GB)**, free tier |
| Retrieval embeddings | [`BAAI/bge-small-en-v1.5`](https://huggingface.co/BAAI/bge-small-en-v1.5) |

> 🧩 **Why a small model?** It fits a free GPU, runs cheaply, keeps queries private, and once fine-tuned it outperforms the same model given the full vocabulary in its prompt.

---

## 🖥️ Live Demo

The notebook launches a **Gradio** app with a public `gradio.live` link:

| Tab | What it does |
|---|---|
| 💬 **Chat** | The full IndustryGPT bot, with six clickable example questions. Each answer lists the catalogue rows or references used |
| ⚖️ **Compare** | The same question answered by the base model and by IndustryGPT, side by side |

**Example interaction**

> **Q:** chrome wall mounted bib tap under 3000
>
> **A:** 117 products match. Top 6:
> - 3532: JAL Warna Bib Tap with foam flow without flange in Chrome, MRP ₹1,078 (JAL Catalogue 2025, p. 111)
> - 9032: JAL Hindon Bib Tap with foam flow without flange in Chrome, MRP ₹1,224 (JAL Catalogue 2025, p. 103)
> - …
>
> *Prices are MRP, before discounts and GST.*

> **Q:** price of Jaquar basin mixer?
>
> **A:** I couldn't find Jaquar products: only the JAL, Jalaj and WATERTEC catalogues are loaded, so I can't give Jaquar prices. I can show you a similar basin mixer from these catalogues instead.

---

## 🚀 Quick Start

### Run in Google Colab (recommended)

1. Upload the repository folder to **Google Drive** as `My Drive/IndustryGPT/`.
2. Open [`IndustryGPT_Construction.ipynb`](IndustryGPT_Construction.ipynb) with **Google Colaboratory**.
3. Choose **Runtime → Change runtime type → T4 GPU**.
4. Set the run mode in **Section 0**:

| Mode | `QUICK_RUN` | `SKIP_TRAINING` | `RERUN_EVAL` | Time |
|---|:---:|:---:|:---:|---|
| 🧪 Test run | `True` | `False` | `True` | about 30 min |
| 🏋️ Full training run | `False` | `False` | `False` | about 2–3 h |
| 🎬 Demo (load saved adapter) | `False` | `True` | `False` | about 10–15 min |

5. **Runtime → Run all**, then open the `gradio.live` link printed in Section 11.

All outputs (dataset, adapter, evaluation results, training log) are saved to `My Drive/IndustryGPT/outputs/`. If Colab disconnects, training resumes from the last checkpoint.

---

## 📁 Project Structure

```
IndustryGPT/
├── IndustryGPT_Construction.ipynb   # End-to-end notebook: data → training → evaluation → demo
├── README.md
├── VIDEO_SCRIPT.md                  # Presentation script
├── data/
│   ├── catalog/                     # Structured product catalogues (JSON) + taxonomy
│   ├── knowledge/
│   │   ├── pdfs/                    # Reference documents
│   │   ├── notes/                   # Own notes / survey summaries (.txt, .md)
│   │   ├── urls.txt                 # Web pages to scrape (cached on first run)
│   │   └── SOURCES.md               # Citation and link for every document
│   └── test_questions.csv           # Questions + expected answers for human evaluation
└── outputs/                         # Created by the notebook (git-ignored)
```

### Notebook sections

| # | Section | # | Section |
|---|---|---|---|
| 0 | Settings | 7 | Model selection & baseline |
| 1 | Setup | 8 | QLoRA fine-tuning |
| 2 | Know your data | 9 | Evaluation: base vs fine-tuned |
| 3 | Cleaning & preprocessing | 10 | Chatbot: retrieval + model |
| 4 | Exploratory data analysis | 11 | Live demo (Gradio) |
| 5 | Knowledge collection | 12–14 | Deployment, limitations, conclusion |
| 6 | Instruction dataset | | |

Every code cell has a plain-language note (🧩 what · ❓ why · 🔁 reuse), and every function has a comment explaining what it does and what it connects to.

---

## 🔁 Adapting to Another Industry

Training, evaluation, retrieval and the demo are industry-agnostic. To reuse the pipeline, change only:

| Where | What to change |
|---|---|
| Section 0 | Data folder and model ID |
| Section 2 | Load your data into one table |
| Section 3 | `product_line`: how one record becomes one line of text |
| Section 5 | Your industry's PDFs, links and notes |
| Section 6 | System prompts, synonyms, question templates, answer kinds |
| Section 10 | `FILTER_COLS`: your filter columns |

At scale, one shared base model can serve a small **LoRA adapter per industry or client**. New data only needs re-indexing, not retraining.

---

## 🚧 Limitations & Roadmap

**Current limitations**
- Covers five catalogues, mostly from one manufacturer group
- Single-turn: follow-ups like *"and in black?"* aren't yet supported
- Training questions are template-based
- Knowledge answers ("how / why") use the base model's reading ability and are less tightly verified than catalogue answers
- Prices are MRP; dealer discounts and GST are out of scope

**Roadmap**
- [ ] Conversation memory for follow-up questions
- [ ] Train and evaluate on real user queries from SpecFinder
- [ ] More brands, categories (electrical, tiles) and standards (NBC Part 9)
- [ ] Evaluation with practising engineers
- [ ] Deploy as an OpenAI-compatible endpoint inside SpecFinder (vLLM multi-LoRA / Hugging Face)

---

## ⚖️ Data Sources & Licensing

- **Product catalogues** are © their respective manufacturers (JAL / Jupiter Aqua Lines Ltd., Jalaj, WATERTEC) and are included **for academic, non-commercial research only**. Prices are MRPs as printed on the stated dates.
- **Reference documents** are public publications of their respective authors. See [`data/knowledge/SOURCES.md`](data/knowledge/SOURCES.md) for citations and original links.
- **Models:** Qwen2.5-1.5B-Instruct (Apache 2.0) and BGE-small-en-v1.5 (MIT), used under their respective licences.

---

## 🙏 Acknowledgements

- [Hugging Face](https://huggingface.co/): Transformers, PEFT, Datasets
- [bitsandbytes](https://github.com/bitsandbytes-foundation/bitsandbytes) for 4-bit quantisation
- [Sentence-Transformers](https://www.sbert.net/) for retrieval embeddings
- [Gradio](https://www.gradio.app/) for the demo interface
- Dettmers et al., *QLoRA: Efficient Finetuning of Quantized LLMs* (2023) · Hu et al., *LoRA* (2021) · Lewis et al., *Retrieval-Augmented Generation* (2020)

<div align="center">

---

Built as a Master's capstone project · Industry: **Construction & Real Estate**

</div>
