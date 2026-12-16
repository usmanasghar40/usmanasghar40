# Muhammad Usman Asgher

**Applied machine learning and AI engineer. NLP and LLMs. Lyon, France.**

I turn messy text and data into systems that can be measured: information extraction, retrieval and
LLM applications, and the APIs around them. I hold an MSc in Data and Intelligence for Smart Systems
from Université Claude Bernard Lyon 1, and I am open to **CDI and CDD roles in France**
(Lyon or Grenoble preferred).

[Portfolio website](https://usmanasghar40.github.io) · [LinkedIn](https://www.linkedin.com/in/muhammad-usman-asgher-830943187/) · [sidhujutt6568@gmail.com](mailto:sidhujutt6568@gmail.com)

## Master's thesis: structured data from allergy consultation notes

![Pipeline: note, de-identification, section detection, BiomedBERT and rules, RxNorm linking, structured record](assets/thesis-pipeline.svg)

- **Result:** macro F1 **0.531 → 0.777** against a terminology baseline, on the fields that baseline reported
- **Model:** BiomedBERT span model fine-tuned on 601 hand-labelled spans from 120 notes
- **Evaluation:** five-fold cross-validation, out-of-corpus notes and a leakage check
- **Engineering:** runs entirely locally with no cloud service, with 200+ automated tests

The code stays private under a data-use agreement. I am glad to walk through the design.

## Projects

| Project | What it is | Built with | Checks |
|---|---|---|---|
| [**LLM job agent**](https://github.com/usmanasghar40/llm-job-agent) | Scores job offers, drafts the letter and sends nothing without approval on Telegram | Python, OpenAI API, SQLite, Docker | [![tests](https://github.com/usmanasghar40/llm-job-agent/actions/workflows/tests.yml/badge.svg)](https://github.com/usmanasghar40/llm-job-agent/actions) |
| [**Word embeddings, EN and FR**](https://github.com/usmanasghar40/en-fr-word-embeddings) | Compares and aligns embeddings; language identification at 0.99 macro F1 | gensim, scikit-learn, NLTK | notebook |
| [**MetaOntoSync**](https://github.com/usmanasghar40/metaontosync) | Ontology registry that harvests public catalogues and tracks changes | FastAPI, SQLAlchemy, SPARQL | [![tests](https://github.com/usmanasghar40/metaontosync/actions/workflows/tests.yml/badge.svg)](https://github.com/usmanasghar40/metaontosync/actions) |
| [**Efficient CNN benchmark**](https://github.com/usmanasghar40/efficient-cnn-edge-benchmarking) | A small CNN about 7x faster and over 100x smaller than ResNet-18, for 3 points of accuracy | PyTorch | [![tests](https://github.com/usmanasghar40/efficient-cnn-edge-benchmarking/actions/workflows/tests.yml/badge.svg)](https://github.com/usmanasghar40/efficient-cnn-edge-benchmarking/actions) |
| [**OAI-PMH backend**](https://github.com/usmanasghar40/openaire-compliant-metadata-harvesting-backend) | Lets OpenAIRE and other harvesters collect a repository's metadata | Ruby on Rails, Docker | [![tests](https://github.com/usmanasghar40/openaire-compliant-metadata-harvesting-backend/actions/workflows/tests.yml/badge.svg)](https://github.com/usmanasghar40/openaire-compliant-metadata-harvesting-backend/actions) |
| [**Biotic resistance explorer**](https://usmanasghar40.github.io/ecoaire-biotic-resistance/) | How three ecology studies test one hypothesis, traced to page and figure | JavaScript | [live demo](https://usmanasghar40.github.io/ecoaire-biotic-resistance/) |
| [**Digital Marital Trust**](https://github.com/usmanasghar40/BlockChain-Marriage) | Two-person ETH vault with a timelock and a soulbound NFT, verified on Sepolia | Solidity, Hardhat, React | [![ci](https://github.com/usmanasghar40/BlockChain-Marriage/actions/workflows/ci.yml/badge.svg)](https://github.com/usmanasghar40/BlockChain-Marriage/actions) |

**More code**

- [Motion transfer](https://github.com/usmanasghar40/DeepAnimDance): pose-guided image generation with neural and GAN generators (team coursework, PyTorch)
- [Computer vision fundamentals](https://github.com/usmanasghar40/computer-vision-fundamentals): calibration, features, segmentation and video with OpenCV
- [Pose detection](https://github.com/usmanasghar40/pose-detection): 33 body landmarks on a photo with MediaPipe
- [Reward modelling](https://github.com/usmanasghar40/Preference-Based-Reward-Modeling-with-DistilRoBERTa): pairwise-preference training loop for a DistilRoBERTa scorer (academic)
- [ETH wallet dashboard](https://github.com/usmanasghar40/eth-wallet-dashboard): balance and transaction history on Sepolia with MetaMask
- [Data science coursework](https://github.com/usmanasghar40/data-science-coursework): stock analysis, house price prediction, SHAP
- [Real-time web exercises](https://github.com/usmanasghar40/realtime-web-exercises): chat apps and clients with Flask and Socket.IO

## Client work

Delivered through Upwork since 2021. The code belongs to the clients, so it is not published.

**AI and LLM applications**
- An AI application on the OpenAI API, extended with new features over almost two years
- AI app development for a founder over two years
- An LLM content module inside a hotel-operations SaaS, with two model providers and a token budget
- The backend behind an iOS and Android AI chatbot
- Large language models and agents inside a client's NLP product
- A custom AI assistant built around one company's content
- RAG applications and chatbots that connect language models to structured and unstructured knowledge bases
- A GPT-4 therapeutic assistant with controlled, careful responses
- AI agents deployed to the cloud with AWS, Docker and FastAPI
- An AI book writer that produces a full book from a title

**Data science and machine learning**
- Bayesian, multivariate and time-series statistics for a health-tracking app
- Time-series clustering, and a regression model tuned to lower its error

**Automation and data pipelines**
- Marketing workflows across Zapier, n8n and Klaviyo
- Healthcare market data collected, mined and analysed for a research client
- A Python ETL that turns Jira Service Desk data into reports

## Industry work: TVD IT Technology, Dubai, 2022 to 2024

Data scientist on more than 25 machine learning projects. The code belongs to the company.

- A data quality management system that improved consistency and accuracy by 27%
- Revenue forecasting and demand planning (Prophet, ARIMA, XGBoost)
- Risk scoring and decision support, explained with SHAP (scikit-learn, XGBoost)
- Fraud detection with anomaly detection
- Processing of high-volume streaming data with Apache Spark

## Bachelor's final-year project

**Online assisted sleeves for post-stroke and accident physiotherapy treatment**, Islamia University of Bahawalpur. Graded A+.

## Experience

- **Research intern, clinical NLP**, Integrative Immunity Health System (USA), 2026
- **Freelance AI developer**, Upwork, 2021 to 2025: 49 projects, Top Rated, 100% Job Success (RAG, chatbots, predictive analytics)
- **Data scientist**, TVD IT Technology, 2022 to 2024: forecasting, fraud detection and risk scoring

## Tools

**ML and NLP:** Python, PyTorch, Hugging Face Transformers, scikit-learn, XGBoost, RAG, LLM APIs  
**Engineering:** FastAPI, SQL, Spark, Docker, GitHub Actions, Azure
