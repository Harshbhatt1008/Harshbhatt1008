<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f0c29,50:302b63,100:24243e&height=200&section=header&text=Harsh%20Bhatt&fontSize=60&fontColor=ffffff&fontAlignY=38&desc=AI%20Researcher%20%C2%B7%20Robotics%20Builder%20%C2%B7%20Full-Stack%20Dev&descAlignY=60&descSize=18&animation=fadeIn" width="100%"/>

<br/>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=58A6FF&center=true&vCenter=true&width=700&lines=Teaching+robots+to+think+%F0%9F%A4%96;Predicting+LLM+hallucinations+before+they+happen+%F0%9F%A7%AA;Building+full-stack+AI+products+that+ship+%F0%9F%9A%80;2x+IEEE+papers+under+review+%F0%9F%93%84)](https://git.io/typing-svg)

<br/>

<a href="https://linkedin.com/in/harshbhatt-in">
  <img src="https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white"/>
</a>
<a href="mailto:harshbhattd@gmail.com">
  <img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white"/>
</a>
<img src="https://img.shields.io/badge/📍_Ahmedabad,_India-302b63?style=for-the-badge"/>
<img src="https://img.shields.io/badge/Open_to_Opportunities-00C851?style=for-the-badge&logo=checkmarx&logoColor=white"/>

</div>

<br/>

---

<img align="right" src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/People/Technologist.png" width="120px"/>

### `> whoami`

```python
harsh = {
    "currently"  : "Final Year B.E. Computer Engineering @ LDRP-ITR, KSV University",
    "researching": ["Federated Learning for Robotics", "LLM Hallucination Prediction"],
    "building"   : "Things that think, perceive, and adapt",
    "papers"     : "2x under IEEE review",
    "motto"      : "If it doesn't ship, it doesn't exist.",
}
```

<br clear="right"/>

---

## ⚗️ Research Lab

<table>
<tr>
<td width="50%" valign="top">

### 🤖 OmniVision
**Semantic Navigation Robot · Dual-Level Federated Learning**

A low-cost robot that understands plain English and navigates real environments via edge inference on Raspberry Pi 4.

**The novel bit →** Each sensor (camera, IMU, ultrasonic) is an independent FL client. Multiple robots collaborate without sharing raw data.

```
✦ 4.2% of centralised training accuracy
✦ 91% reduction in data transmission  
✦ Full IEEE paper drafted
```

![Raspberry Pi](https://img.shields.io/badge/-Raspberry_Pi-C51A4A?style=flat-square&logo=Raspberry-Pi)
![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=Python&logoColor=white)
![OpenCV](https://img.shields.io/badge/-OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![YOLOv8](https://img.shields.io/badge/-YOLOv8-00FFFF?style=flat-square&logoColor=black)

</td>
<td width="50%" valign="top">

### 🧪 Hallucination Predictor
**Pre-Inference Risk Classification for LLMs**

DeBERTa-v3 that flags hallucination risk **before** any LLM runs — enabling smart query routing.

Trained on ~100K prompts via GPT-4 + Gemini + Claude consensus labeling. Extended into **DARF** — a dual-axis routing framework that routes hard prompts to stronger models.

```
✦ 81.3% accuracy on high-risk class
✦ 0.84 precision · 0.88 recall
✦ Full IEEE paper drafted
```

![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![HuggingFace](https://img.shields.io/badge/-HuggingFace-FFD21E?style=flat-square&logo=huggingface&logoColor=black)
![DeBERTa](https://img.shields.io/badge/-DeBERTa--v3-7C3AED?style=flat-square)

</td>
</tr>
</table>

---

## 🛠️ Projects

<details>
<summary><b>🛒 CommerceAI &nbsp;—&nbsp; Intelligent Recommendation Engine &nbsp;<code>2024</code></b></summary>
<br/>

Hybrid recommendation engine: collaborative filtering + TF-IDF content filtering + two-tower neural network on purchase sequences. Redis-cached embeddings for sub-100ms latency on 50K+ product catalogues.

> **23% higher CTR** vs baseline collaborative filtering

`Python` `FastAPI` `TensorFlow` `React` `PostgreSQL` `Redis` `Recharts`

</details>

<details>
<summary><b>🔍 LLM Code Reviewer &nbsp;—&nbsp; RAG-Powered Code Analysis &nbsp;<code>2024</code></b></summary>
<br/>

Accepts a GitHub repo URL → RAG pipeline (LangChain + ChromaDB) → structured review covering bugs, security, style, refactoring. Chain-of-thought prompting cut hallucinated bug reports by **~40%**.

`Python` `LangChain` `ChromaDB` `Groq (Llama 3)` `GitHub API` `RAG`

</details>

<details>
<summary><b>📸 InstaGuard &nbsp;—&nbsp; Instagram Spam Detection &nbsp;<code>2023</code></b></summary>
<br/>

Fine-tuned BERT & ALBERT on 45K scraped comments across 12 categories. ALBERT: **94.3% precision · 91.7% recall** — 2.1% better than BERT, 40% fewer parameters. FastAPI microservice: **<80ms** per comment.

`Python` `BERT` `ALBERT` `HuggingFace` `FastAPI` `Instagram Graph API`

</details>

<details>
<summary><b>✏️ AutoFixer &nbsp;—&nbsp; Context-Aware Autocorrect &nbsp;<code>2023</code></b></summary>
<br/>

Two-stage pipeline catching real-word errors (their/there, affect/effect). TextBlob generates candidates → BERT MLM re-ranks in full sentence context. **87.4% accuracy** vs 61.2% for TextBlob alone.

`Python` `BERT` `TextBlob` `NLTK` `Flask`

</details>

<details>
<summary><b>🎓 LearnForge &nbsp;—&nbsp; AI Learning Material Generator &nbsp;<code>2023</code></b></summary>
<br/>

Generates quizzes, flashcards, summaries, and worked examples across any topic. Few-shot + chain-of-thought prompting. OpenRouter makes it model-agnostic: GPT-4 for STEM, Claude for essays, Mixtral for bulk.

`Python` `Flask` `OpenRouter` `GPT-4` `Claude` `Prompt Engineering`

</details>

<details>
<summary><b>🗺️ TaskRabbit Clone &nbsp;—&nbsp; Community Task Exchange Platform &nbsp;<code>2023</code></b></summary>
<br/>

Location-aware full-stack platform for local task posting and discovery. Google Maps API for radius-based matching, Socket.io real-time chat, algorithmic trust scoring for contributor visibility.

`React.js` `Node.js` `Express.js` `MongoDB` `Socket.io` `Google Maps API` `JWT`

</details>

<details>
<summary><b>🚨 Emergency SOS System &nbsp;—&nbsp; Collision & Tow Detection &nbsp;<code>2022</code></b></summary>
<br/>

Smart embedded device for two-wheelers. MPU-6050 detects collisions → GPS pins exact location → GSM fires SMS alerts. Tow detection: <2% false positive rate in field testing. Runs on 9V backup if vehicle power is cut.

> 🏅 **State Finalist — Azadi ka Amrit Mahotsav National Hackathon**

`Arduino Uno` `Embedded C++` `GSM SIM800L` `GPS NEO-6M` `MPU-6050`

</details>

---

## ⚙️ Tech Stack

<div align="center">

**AI / ML**

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![HuggingFace](https://img.shields.io/badge/HuggingFace-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white)

**Web & Backend**

![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)

**Databases**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=for-the-badge&logo=redis&logoColor=white)

**Robotics / Edge**

![Raspberry Pi](https://img.shields.io/badge/Raspberry_Pi-C51A4A?style=for-the-badge&logo=raspberry-pi&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)

</div>

---

## 📈 GitHub Stats

<div align="center">

<img height="180em" src="https://github-readme-stats.vercel.app/api?username=YOUR_GITHUB_USERNAME&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=58A6FF&text_color=C9D1D9&icon_color=F78166&count_private=true"/>
<img height="180em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=YOUR_GITHUB_USERNAME&layout=compact&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=58A6FF&text_color=C9D1D9&langs_count=8"/>

<br/>

![GitHub Streak](https://streak-stats.demolab.com?user=YOUR_GITHUB_USERNAME&theme=tokyonight&hide_border=true&background=0D1117&stroke=58A6FF&ring=F78166&fire=F78166&currStreakLabel=58A6FF)

</div>

---

## 🏆 Recognition

```
🥇  1st Place  ·  College Fest IoT Category  ·  Smart Bumbershoot System
🏅  State Finalist  ·  Azadi ka Amrit Mahotsav National Hackathon
📜  Columbia University  ·  Prompt Engineering & Programming with OpenAI API
📜  NVIDIA / Coursera  ·  AI Infrastructure and Operations Fundamentals
📜  Stanford / Coursera  ·  Supervised ML: Regression & Classification
📜  Stanford / Coursera  ·  Advanced Learning Algorithms (Neural Networks & Trees)
📜  Forage  ·  AWS Solutions Architecture Job Simulation
📜  NPTEL  ·  Fundamentals of Operating Systems
```

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:24243e,50:302b63,100:0f0c29&height=120&section=footer&animation=fadeIn" width="100%"/>

*"The best interface is no interface. The best model is one that already knows what you need."*

</div>
