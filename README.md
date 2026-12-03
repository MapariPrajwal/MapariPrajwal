<h1 align="center">Hi 👋, Prajwal here</h1>
<h3 align="center">AI Engineer — LLM agents, edge computer vision, explainable models</h3>

<p align="center">
  <a href="https://https://prajwalmapari.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-0e75b6?style=flat&logo=vercel&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/prajwalmapari/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://www.kaggle.com/mapariprajwalvilas"><img src="https://img.shields.io/badge/Kaggle-20BEFF?style=flat&logo=kaggle&logoColor=white" alt="Kaggle" /></a>
  <img src="https://komarev.com/ghpvc/?username=MapariPrajwal&label=Profile%20views&color=0e75b6&style=flat" alt="MapariPrajwal" />
</p>

---

## 🧠 About Me

I build AI systems that run in production rather than in a notebook — LLM agents that
automate security-compliance audits, and computer-vision pipelines that process 30 video
frames a second on hardware the size of a paperback.

- 🏢 **AI Engineer at Timus Consulting Services**, Pune — LLM agents that automate ISO/IEC 27001:2022 audits
- 👁️ Previously **Machine Vision Engineer at Sakar Robotics** — YOLOv11 + VLMs on NVIDIA Jetson
- 🔬 Former **Research Intern at Carleton University**, Ottawa — federated learning for IoT network security
- 🎓 B.Tech in Artificial Intelligence & Data Science, VIIT Pune (9.09 CGPA)
- 📄 Two papers published at peer-reviewed venues (IEEE, AIP)

---

## 📌 What I'm Working On

**Agentic compliance auditing.** Three LLM agents — access management, risk, and compliance —
read a company's evidence documents, match them against Annex A controls, write up findings,
and flag the controls they can't find evidence for. Duplicate findings are caught by comparing
BGE Large v2 embeddings in OpenSearch and Pinecone, across AWS and Oracle Cloud accounts.
Risks are ranked against ISO 27001, NIST, HIPAA and PCI DSS.

**Edge vision that doesn't need the cloud.** Converting PyTorch models to TensorRT at reduced
precision took one frame from ~45 ms to 7.8 ms — enough for a steady 30 FPS on a Jetson Orin
Nano with nothing behind it. 92.7% of licence plates read correctly from live streams, under
120 ms frame to result.

---

## 🚀 Featured Projects

### 🔹 [portfolio](https://github.com/MapariPrajwal/portfolio) · [live ↗](https://https://prajwalmapari.vercel.app/)
> Editorial-style personal site with a halftone portrait rendered live in WebGL

- Next.js 16 (App Router, Cache Components), React 19, TypeScript, Tailwind CSS v4
- Three.js via React Three Fiber — one mesh, one shader, no post-processing pass
- Repository data pulled from the GitHub API at build time and cached for a day
- Two colourways, WebGL capability gating, and a CSS fallback under `prefers-reduced-motion`

---

### 🔹 [cricketing-agents](https://github.com/MapariPrajwal/cricketing-agents)
> Agent pipeline that turns an unedited match video into timestamped events and commentary

- Four agents in sequence: video segmentation → score-timeline OCR → event reconstruction → video evidence
- A local VLM analyses the representative frames, then a generator writes the commentary
- Every stage runs standalone, so a failed segment is redone without reprocessing hours of footage

---

### 🔹 [medical_chatbot](https://github.com/MapariPrajwal/medical_chatbot)
> RAG chatbot that answers only from the medical documents you give it

- Documents chunked and indexed in FAISS — answers in under 300 ms across long PDFs
- Hold a printed page to the webcam instead of uploading: OpenCV captures, Tesseract reads it
- Streamlit interface, with answers translatable through the Google Translate API

---

### 🔹 [face_recognition](https://github.com/MapariPrajwal/face_recognition)
> Webcam attendance system that logs each person once per session

- Adding a new person means dropping one photo into a folder — nothing is retrained
- Capture, encoding, matching and logging are separate modules, so sources swap cleanly

---

### 🔹 [ChatNew](https://github.com/MapariPrajwal/ChatNew)
> Cross-platform voice assistant built once in Flutter for Android and iOS

- Sub-second replies, each sent with prior turns so follow-up questions make sense
- Speech recognition drives the whole interaction — reminders created without touching the screen
- Prompt assembly, context-window trimming and retries all handled in-app

---

## 🛠️ Technologies I Use

### Generative AI & Agents
`LangChain` `LangGraph` `LlamaIndex` `OpenAI SDK` `MCP` `RAG` `LLM Guardrails` `Fine-tuning`

### Vision & Edge AI
`YOLOv11` `SmolVLM` `VILA` `TensorRT` `PyTorch` `OpenCV` `EasyOCR` `Jetson Orin Nano` `RTSP`

### Backend & Data
`Python` `FastAPI` `PostgreSQL` `MongoDB` `MySQL` `PySpark` `Pinecone` `OpenSearch` `FAISS`

### Cloud & Platform
`AWS (EC2, S3)` `Azure ML` `Oracle Cloud` `Docker` `CI/CD` `Linux` `CloudQuery`

### Research & Explainability
`Explainable AI` `SHAP` `LIME` `Federated Learning` `Flower (flwr)` `Network Security`

---

## 📄 Publications

- **GenAI for Investment Recommendations using RSS Feed** — IEEE · [10.1109/ICCTDC64446.2025.11158817](https://doi.org/10.1109/ICCTDC64446.2025.11158817)
- **Enhanced Churn Prediction using XAI** — AIP Conference Proceedings · [10.1063/5.0227617](https://doi.org/10.1063/5.0227617)

---

## 📊 GitHub Stats

<p align="center">
  <table>
    <tr>
      <td><img src="https://github-readme-streak-stats.herokuapp.com/?user=MapariPrajwal&theme=radical&hide_border=true" /></td>
      <td><img src="https://github-readme-stats.vercel.app/api?username=MapariPrajwal&show_icons=true&theme=radical&hide_border=true&count_private=true" /></td>
      <td><img src="https://github-readme-stats.vercel.app/api/top-langs/?username=MapariPrajwal&layout=compact&theme=radical&hide_border=true" /></td>
    </tr>
  </table>
</p>

---

## 📫 Connect with Me

- 🌐 Portfolio: [portfolio-tawny-omega-47.vercel.app](https://https://prajwalmapari.vercel.app/)
- 🔗 LinkedIn: [prajwalmapari](https://www.linkedin.com/in/prajwalmapari/)
- 📊 Kaggle: [mapariprajwalvilas](https://www.kaggle.com/mapariprajwalvilas)
- 💬 Drop a star ⭐ if you found any repo helpful!

---

⭐️ *Thanks for stopping by!*
