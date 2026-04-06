<div align="center">

```
 ██╗  ██╗ █████╗ ██████╗ ███████╗██╗  ██╗    ██████╗ ██╗  ██╗ █████╗ ████████╗████████╗
 ██║  ██║██╔══██╗██╔══██╗██╔════╝██║  ██║    ██╔══██╗██║  ██║██╔══██╗╚══██╔══╝╚══██╔══╝
 ███████║███████║██████╔╝███████╗███████║    ██████╔╝███████║███████║   ██║      ██║   
 ██╔══██║██╔══██║██╔══██╗╚════██║██╔══██║    ██╔══██╗██╔══██║██╔══██║   ██║      ██║   
 ██║  ██║██║  ██║██║  ██║███████║██║  ██║    ██████╔╝██║  ██║██║  ██║   ██║      ██║   
 ╚═╝  ╚═╝╚═╝  ╚═╝╚═╝  ╚═╝╚══════╝╚═╝  ╚═╝    ╚═════╝ ╚═╝  ╚═╝╚═╝  ╚═╝   ╚═╝      ╚═╝   
```

### `AI Researcher` · `Robotics Builder` · `Full-Stack Dev` · `Final Year @ LDRP-ITR, KSV University`

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/harshbhatt-in)
[![Email](https://img.shields.io/badge/Gmail-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:harshbhattd@gmail.com)
[![Location](https://img.shields.io/badge/📍_Ahmedabad,_India-FF6B35?style=for-the-badge)](https://maps.google.com/?q=Ahmedabad)

</div>

---

## 🧠 `whoami`

```python
harsh = {
    "role"        : ["AI Researcher", "Robotics Engineer", "Full-Stack Developer"],
    "focus"       : ["Federated Learning", "LLM Safety", "Semantic Navigation", "NLP"],
    "supervisor"  : "Dr. Avani Dadhania @ LDRP-ITR",
    "publishing"  : ["IEEE (x2 papers under review)"],
    "motto"       : "Build things that think. Ship things that work.",
    "currently"   : "Teaching robots to navigate the world 🤖 + predicting LLM hallucinations 🧪"
}
```

---

## 🔬 Ongoing Research

### 🤖 OmniVision — Semantic Navigation Robot with Dual-Level Federated Learning
> *Co-authored with Dr. Avani Dadhania · Under preparation for IEEE submission*

A low-cost robot that understands plain English commands and navigates real environments using edge inference on Raspberry Pi 4. The novel twist? **A dual-level Federated Learning architecture** where each sensor (camera, IMU, ultrasonic) is treated as an independent FL client — achieving navigation accuracy within **4.2% of centralised training** while reducing data transmission by **91%**.

`Raspberry Pi 4` `YOLOv8` `FedAvg` `Sensor Fusion` `MQTT` `OpenCV`

---

### 🧪 Pre-Inference Hallucination Risk Prediction in LLMs
> *Co-authored with Dr. Avani Dadhania · Under preparation for IEEE submission*

A DeBERTa-v3 classifier that **predicts hallucination risk from a prompt before any LLM even runs** — enabling proactive query routing. Trained on ~100,000 prompts labeled by GPT-4 + Gemini 1.5 Pro + Claude consensus. Evolved into **DARF** (Difficulty & Domain-Aware Routing Framework) that routes hard prompts to stronger models, slashing hallucination rates while cutting inference cost.

> Achieved **81.3% accuracy · 0.84 precision · 0.88 recall** on high-risk class

`DeBERTa-v3` `HuggingFace` `PyTorch` `GPT-4` `Gemini` `Claude APIs` `Multi-task Learning`

---

## 🚀 Key Projects

<details>
<summary><b>🛒 CommerceAI — Intelligent E-Commerce Recommendation Engine (2024)</b></summary>

> Hybrid ML engine combining collaborative filtering, content-based filtering (TF-IDF), and a **two-tower neural network** on purchase sequences. Delivered **23% higher CTR** vs baseline. Sub-100ms latency for 50K+ product catalogues via Redis caching.

`Python` `FastAPI` `TensorFlow` `React` `PostgreSQL` `Recharts`
</details>

<details>
<summary><b>🔍 LLM-Based Code Reviewer (2024)</b></summary>

> AI-powered code review tool with **RAG pipeline** (LangChain + ChromaDB). GitHub API integration for diff-focused reviews. Chain-of-thought prompting reduced hallucinated bug reports by **~40%** vs naive approaches. Supports Llama 3 70B & Mixtral 8x7B via Groq.

`Python` `LangChain` `ChromaDB` `Groq` `GitHub API` `RAG`
</details>

<details>
<summary><b>📸 InstaGuard — Instagram Spam Detection (2023)</b></summary>

> End-to-end NLP pipeline fine-tuning BERT & ALBERT on 45K scraped comments. ALBERT hit **94.3% precision · 91.7% recall** — 2.1% better than BERT with **40% fewer parameters**. Deployed as a FastAPI microservice processing comments in **under 80ms**.

`Python` `BERT` `ALBERT` `HuggingFace` `FastAPI` `Instagram Graph API`
</details>

<details>
<summary><b>✏️ AutoFixer — Context-Aware Autocorrect (2023)</b></summary>

> Two-stage system catching real-word errors that rule-based checkers miss. Stage 1: TextBlob for phonetic candidate generation. Stage 2: BERT MLM for contextual re-ranking. Achieved **87.4% accuracy** vs 61.2% for TextBlob alone on 2,000 injected real-word error sentences.

`Python` `BERT` `TextBlob` `NLTK` `Flask`
</details>

<details>
<summary><b>🎓 LearnForge — AI-Powered Learning Material Generator (2023)</b></summary>

> Web app generating structured educational content (quizzes, flashcards, summaries) using few-shot prompting, prompt chaining, and chain-of-thought. Model-agnostic via OpenRouter — GPT-4 for STEM, Claude for essays, Mixtral for bulk generation.

`Python` `Flask` `OpenRouter` `GPT-4` `Claude` `Prompt Engineering`
</details>

<details>
<summary><b>🚨 Emergency SOS — Collision & Tow Detection System (2022)</b></summary>

> Smart embedded safety device for two-wheelers. MPU-6050 detects collisions; GPS (NEO-6M) pins location; GSM (SIM800L) fires SMS alerts instantly. Tow detection logic: **<2% false positive rate** in field testing. Runs on 9V backup even when vehicle power is cut.

> 🏆 **Regional & State Finalist — Azadi ka Amrit Mahotsav National Hackathon**

`Arduino Uno` `Embedded C++` `GSM SIM800L` `GPS NEO-6M` `MPU-6050`
</details>

---

## 🛠️ Tech Arsenal

```
┌─────────────────────────────────────────────────────────────────┐
│  AI / ML       PyTorch · TensorFlow · HuggingFace · LangChain  │
│                BERT · DeBERTa-v3 · ALBERT · YOLOv8             │
│                                                                 │
│  Robotics      Raspberry Pi 4 · Arduino · Sensor Fusion        │
│                IMU · GPS · Ultrasonic · RGB · MQTT · ROS       │
│                                                                 │
│  Languages     Python · C++ · JavaScript · Java · PHP · SQL    │
│                                                                 │
│  Web & APIs    React · Node.js · FastAPI · Flask · Express.js  │
│                                                                 │
│  Infra         Docker · Git · Redis · ChromaDB · PostgreSQL    │
│                MongoDB · Groq API · OpenRouter                  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 💼 Experience

| Role | Company | Duration | Highlight |
|------|---------|----------|-----------|
| Full Stack Developer Intern | JSTECHNO Solutions, Ahmedabad | 3 months | Built 2 AI-integrated full-stack apps; GPT-powered support + LLM doc summariser |
| Software Dev & QA Intern | Tanish Info Services, Ahmedabad | 6 months | Built WFM system for GUVNL managing 10K+ meter records; **35% bug reduction** via Selenium |

---

## 🏆 Wins & Certifications

```
🥇  1st Place — College Fest, IoT Category (Smart Bumbershoot System)
🏅  State Finalist — Azadi ka Amrit Mahotsav Hackathon (Crash Detection SOS)
📜  Columbia University — Prompt Engineering & Programming with OpenAI API
📜  NVIDIA / Coursera — AI Infrastructure and Operations Fundamentals
📜  Stanford / Coursera — Supervised ML: Regression & Classification
📜  Stanford / Coursera — Advanced Learning Algorithms (Neural Networks & Trees)
📜  Forage — AWS Solutions Architecture Job Simulation
📜  NPTEL — Fundamentals of Operating Systems
```

---

## 📊 GitHub Stats

<div align="center">

![Harsh's GitHub Stats](https://github-readme-stats.vercel.app/api?username=harshbhatt-in&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=58A6FF&text_color=C9D1D9&icon_color=F78166)

![Top Languages](https://github-readme-stats.vercel.app/api/top-langs/?username=harshbhatt-in&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=58A6FF&text_color=C9D1D9)

</div>

---

<div align="center">

*"The best robots don't just follow instructions — they understand intent."*

**Let's build something that thinks.** → [harshbhattd@gmail.com](mailto:harshbhattd@gmail.com)

</div>
