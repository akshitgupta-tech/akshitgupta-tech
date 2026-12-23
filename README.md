# Hi there 👋, I'm Akshit Gupta!

###  Data Scientist & Generative AI Enthusiast | M.Tech CSE @ Thapar Institute

I am a computer science professional with a unique background bridging data-driven business operations and advanced Artificial Intelligence. Currently, I am deeply focused on building and benchmarking **Large Language Models (LLMs)**, **RAG pipelines**, **Agentic Workflows**, **multimodal deep learning**, and **leakage-free production ML systems**.

###  About Me
-  Pursuing my **M.Tech in Computer Science & Engineering** at Thapar Institute of Engineering and Technology (2025 - 2027).
-  Previously worked as a Data Analyst/Sales Coordinator, building automated Looker dashboards and transforming raw market data into structured insights.
-  Actively looking for AI/ML Internships where I can contribute to building autonomous tool-calling pipelines, RAG systems, and production-grade intelligent solutions.

---

###  Tech Stack & Tools

**Languages:**  
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=java&logoColor=white)

**GenAI, LLMs & Retrieval:**  
![Groq](https://img.shields.io/badge/Groq-F55036?style=for-the-badge)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![FAISS](https://img.shields.io/badge/FAISS-0467DF?style=for-the-badge&logo=meta&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F61?style=for-the-badge)

**Deep Learning, ML & Data Science:**  
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=for-the-badge)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

**Backend, Apps & Engineering:**  
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

**Core Focus Areas:** `LLMs` `RAG (Retrieval-Augmented Generation)` `Agentic Workflows` `RAGAS Evaluation` `Vector Databases (FAISS, ChromaDB)` `Multimodal Deep Learning (CNN + GNN)` `Time-Series Forecasting` `Leakage-Free ML & Testing` `Exploratory Data Analysis (EDA)`

---

###  Featured Projects

#### [RAG vs Agentic AI: Customer Support Benchmark](https://github.com/akshitgupta-tech/Rag-vs-Agentic-Bot)
Modular comparative benchmark (Python package, CLI, notebooks, and `pytest` suite) evaluating a **dual FAISS** (`IndexFlatIP` Q&A + Policies, `all-MiniLM-L6-v2`) RAG bot against a **two-pass native tool-calling Agentic bot** (6 backend support tools) on **Groq** (`qwen/qwen3.8-27b`) with **continuous RAGAS evaluation** on a 30-query held-out benchmark. The Agentic bot leads on **RAGAS Faithfulness (0.808 vs. 0.737)**, lower **Unsupported Claim Rate (19.2% vs. 26.3%)**, and **Multi-step Quality (0.599 vs. 0.518)** (`0.533` Tool Call F1), while RAG leads on **Context Precision@3 (0.983)**, **Answer Relevancy (0.510 vs. 0.368)**, **Answer Correctness (0.556 vs. 0.397)**, and **unthrottled latency (0.743s vs. 0.902s)**.

#### [ArXiv Omni-Research (GenAI Research Analyzer)](https://github.com/akshitgupta-tech/research_analyzer_genai)
Modular multi-paper RAG web application built with **Streamlit**, **Groq** (`llama-3.3-70b-versatile`), **ChromaDB**, **Sentence-Transformers**, and **PyMuPDF**, backed by a `pytest` suite. Supports local PDF uploads and direct ArXiv ID/URL ingestion, page-aware semantic retrieval with inline citations, deterministic local response heuristics (**Lexical Grounding**, **Query-Answer Similarity**, **Context Precision AP@k**), side-by-side multi-paper comparison, and session query history.

#### [Facial Paralysis Detection (Multimodal Deep Learning)](https://github.com/akshitgupta-tech/Facial_Paralysis)
Modular **PyTorch** and **PyTorch Geometric** framework fusing visual features from **MobileNetV3-Small + CBAM** with 68-point facial landmark graphs (`dlib`) via a **Graph Convolutional Network (GCNN)**, **per-sample multi-head cross-modal attention**, and an auxiliary **bilateral facial asymmetry** regression head. Achieved **98.99% accuracy** and **0.9835 F1-score** (5-fold CV on **FIASNAS**, 3,749 images), alongside leak-free ResNet50/CNN baselines, a **Streamlit** Keras inference web app, and `pytest` coverage.

#### [India Hourly Energy Demand Forecasting](https://github.com/akshitgupta-tech/Energy-Demand-Prediction)
Modular, **leakage-free** time-series forecasting package, CLI, and **FastAPI** (Pydantic v2) inference service on 46,008 hourly records across India's national and 5 regional power grids. Features 38 strictly causal features verified by future-perturbation invariance tests (`pytest`), `LagDeltaRegressor` for tree trend extrapolation (**XGBoost**, **HistGradientBoosting**, **RandomForest**), validation-selected ensembling (`SLSQP` blend & stacking), recursive hourly/multi-day rollouts, and optional causal VMD & Keras LSTM modules—achieving **0.49% Test MAPE** (`R² = 0.9967`) on the National Grid (`0.57%–1.45%` across regional grids).

#### [Aviation TCAS Resolution Advisory: EDA & Leakage-Free ML](https://github.com/akshitgupta-tech/aviation-tcas-data-visualization-and-prediction)
End-to-end exploratory analysis and leakage audit on **ADS-B / ACAS (TCAS II)** Resolution Advisory flight telemetry (`3,405` clean airborne packets across `112` aircraft). Demonstrates how encounter-level leakage inflates naive random-CV tree accuracy to `~90%` by memorizing `(Lat, Lon, Hour)` clusters—collapsing by **45–50 percentage points** under aircraft-grouped `StratifiedGroupKFold`—and shows how location-free **causal own-ship kinematics** lift out-of-aircraft **Macro F1 from 33.4% → 46.9%** (`53.9%` accuracy with Random Forest).

---

<!--
**akshitgupta-tech/akshitgupta-tech** is a ✨ _special_ ✨ repository because its `README.md` (this file) appears on your GitHub profile.

Here are some ideas to get you started:

- 🔭 I’m currently working on ...
- 🌱 I’m currently learning ...
- 👯 I’m looking to collaborate on ...
- 🤔 I’m looking for help with ...
- 💬 Ask me about ...
- 📫 How to reach me: ...
- 😄 Pronouns: ...
- ⚡ Fun fact: ...
-->
