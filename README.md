# Muhammad Usman Asgher

**Applied machine learning and AI engineer. NLP and LLMs. Lyon, France.**

I turn messy text and data into systems that can be measured: information extraction, retrieval and
LLM applications, and the APIs around them. I hold an MSc in Data and Intelligence for Smart Systems
from Université Claude Bernard Lyon 1, and I am open to **CDI and CDD roles in France**
(Lyon or Grenoble preferred).

[LinkedIn](https://www.linkedin.com/in/muhammad-usman-asgher-830943187/) · [sidhujutt6568@gmail.com](mailto:sidhujutt6568@gmail.com)

## Master's thesis: structured data from allergy consultation notes

```mermaid
flowchart LR
    N[Consultation<br/>note] --> D[De-identification] --> S[Section<br/>detection] --> E[Fine-tuned BiomedBERT<br/>+ rules] --> L[RxNorm<br/>linking] --> J[Symptoms, triggers,<br/>treatments, advice,<br/>seasonality] --> A[FastAPI]
```

| | |
|---|---|
| Result | macro F1 **0.531 → 0.777** against a terminology baseline, on the fields that baseline reported |
| Data | BiomedBERT span model fine-tuned on 601 hand-labelled spans from 120 notes |
| Evaluation | five-fold cross-validation, out-of-corpus notes and a leakage check |
| Engineering | runs entirely locally with no cloud service; 200+ automated tests |

The code stays private under a data-use agreement. I am glad to walk through the design.

## Projects

| Project | What it is | Built with | Checks |
|---|---|---|---|
| [**MetaOntoSync**](https://github.com/usmanasghar40/metaontosync) | Ontology registry: harvests public catalogues, tracks changes between runs, serves an API and search page | Python, FastAPI, SQLAlchemy, SPARQL | [![tests](https://github.com/usmanasghar40/metaontosync/actions/workflows/tests.yml/badge.svg)](https://github.com/usmanasghar40/metaontosync/actions) |
| [**OAI-PMH backend**](https://github.com/usmanasghar40/openaire-compliant-metadata-harvesting-backend) | Lets OpenAIRE and other harvesters collect a repository's metadata | Ruby on Rails, XML, Docker | [![tests](https://github.com/usmanasghar40/openaire-compliant-metadata-harvesting-backend/actions/workflows/tests.yml/badge.svg)](https://github.com/usmanasghar40/openaire-compliant-metadata-harvesting-backend/actions) |
| [**Efficient CNN benchmark**](https://github.com/usmanasghar40/efficient-cnn-edge-benchmarking) | A small CNN about 7x faster and over 100x smaller than ResNet-18, for 3 points of accuracy | PyTorch | [![tests](https://github.com/usmanasghar40/efficient-cnn-edge-benchmarking/actions/workflows/tests.yml/badge.svg)](https://github.com/usmanasghar40/efficient-cnn-edge-benchmarking/actions) |
| [**Biotic resistance explorer**](https://usmanasghar40.github.io/ecoaire-biotic-resistance/) | Live comparison of how three ecology studies test one hypothesis, traced to page and figure | JavaScript | [live demo](https://usmanasghar40.github.io/ecoaire-biotic-resistance/) |
| [**Digital Marital Trust**](https://github.com/usmanasghar40/BlockChain-Marriage) | Two-person ETH vault with a timelock and a soulbound NFT, verified on Sepolia | Solidity, Hardhat, React, TypeScript | [![ci](https://github.com/usmanasghar40/BlockChain-Marriage/actions/workflows/ci.yml/badge.svg)](https://github.com/usmanasghar40/BlockChain-Marriage/actions) |

## Experience

- **Research intern, clinical NLP**, Integrative Immunity Health System (USA), 2026
- **Freelance AI developer**, Upwork, 2021 to 2025: 49 projects, Top Rated, 100% Job Success (RAG, chatbots, predictive analytics)
- **Data scientist**, TVD IT Technology, 2022 to 2024: forecasting, fraud detection and risk scoring

## Tools

**ML and NLP:** Python, PyTorch, Hugging Face Transformers, scikit-learn, XGBoost, RAG, LLM APIs  
**Engineering:** FastAPI, SQL, Spark, Docker, GitHub Actions, Azure
