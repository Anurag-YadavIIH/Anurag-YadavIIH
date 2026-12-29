<h1 align="center">Hi, I'm Anurag Yadav 👋</h1>
<h3 align="center">AI/ML Engineer focused on healthcare and medical imaging</h3>

<p align="center">
  <a href="https://ask-anurag.vercel.app"><img src="https://img.shields.io/badge/Portfolio-ask--anurag-000000?style=for-the-badge&logo=vercel&logoColor=white" /></a>
  <a href="https://linkedin.com/in/anurag-yadav-ai"><img src="https://img.shields.io/badge/LinkedIn-anurag--yadav--ai-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
</p>

---

### 🧑‍💻 About me

- 💼 Data Management Intern, R&D team at **Forus Health** (since Nov 2026), curating retinal fundus data collected from three clinical centres in Hyderabad
- 🎓 M.Tech in Ophthalmic Engineering, **IIT Hyderabad** (CGPA 9.18); B.E. in Civil Engineering, Bangalore Institute of Technology
- 🩺 I build AI for eye care: retinal image analysis, OCT segmentation, and clean, leak-free medical datasets
- 🤖 I also build LLM applications: RAG systems, multi-agent workflows, and tools for job seekers
- 🔬 M.Tech thesis: finite element analysis of suture misalignment in penetrating keratoplasty (Abaqus, Python)
- 🌱 Currently building: low-field brain MRI reconstruction with uncertainty checks; learning probability and statistics for ML
- 📍 Based in **Hyderabad**; open to AI/ML roles anywhere in India or remote

---

### 🚀 Featured projects

| Project | What it is | Built with |
|---|---|---|
| [**OcuVal**](https://github.com/Anurag-YadavIIH/retinal-oct-fluid-segmentation) | Retinal OCT fluid segmentation on 70 RETOUCH volumes, tested on scanner brands the model never saw, documented like medical device software (IEC 62304, ISO 14971). [Project report](https://anurag-yadaviih.github.io/retinal-oct-fluid-segmentation) | PyTorch, MONAI, DICOM |
| [**RetinaPrep**](https://github.com/Anurag-YadavIIH/retinal-dataset-audit) | Curation and data-leakage audit pipeline for retinal fundus datasets (ODIR-5K, EyePACS). [View the reports](https://anurag-yadaviih.github.io/retinal-dataset-audit) | Python, pandas, PyTorch |
| [**fundus-quality-mlops**](https://github.com/Anurag-YadavIIH/fundus-quality-mlops) | Retinal photo quality model run as a monitored service on AWS: drift alerts, retraining, promotion and a rollback drill. Retraining lifted macro F1 on a new photo group from 0.799 to 0.867. | PyTorch, ONNX Runtime, FastAPI, MLflow, AWS Lambda, Terraform |
| [**SonoSeg**](https://github.com/Anurag-YadavIIH/breast-ultrasound-segmentation) | Pre-registered 60-run U-Net study on breast ultrasound: classical speckle filters changed Dice by less than 0.02. Includes a C++ SRAD filter and a plane-wave beamformer. [Report](https://anurag-yadaviih.github.io/breast-ultrasound-segmentation/) | PyTorch, MONAI, ONNX, C++17 |
| [**Clinical Trial LLM**](https://github.com/Anurag-YadavIIH/clinical-trial-llm-finetuning) | QLoRA fine-tune of Qwen3-1.7B that extracts PICO data from trial abstracts: field F1 0.602 against 0.478 for few-shot prompting, on 183 expert-labelled abstracts. | QLoRA, Qwen3, Kaggle, Ollama |
| [**RetinaVasc**](https://github.com/Anurag-YadavIIH/retinal-cardiovascular-risk) | In progress: hypertension signs from retinal photos with vessel biomarkers and a fine-tuned EfficientNet-B0, explained with Grad-CAM and SHAP. | PyTorch, scikit-learn, SHAP |
| [**ConsultRAG**](https://github.com/Anurag-YadavIIH/consulting-rag-assistant) | Security-first RAG assistant: redacts personal data before indexing, isolates each client's documents, answers with citations. Deployed and tested on AWS with Terraform. | FastAPI, pgvector, Ollama, Next.js, AWS |
| [**Medical Research Agent**](https://github.com/Anurag-YadavIIH/medical-research-agent) | Multi-agent assistant that searches PubMed, grades evidence and writes referenced summaries, with checks against made-up citations. | LangGraph, FastAPI, PostgreSQL, Redis |
| [**token-thrift**](https://github.com/Anurag-YadavIIH/token-thrift) | Sends each LLM task to the cheapest model that passes rule-based checks, with a hard budget and a cost ledger. Cut the cost of a research report by 82%. | Python, OpenAI, Groq, Ollama |
| [**AI Resume Tailor**](https://github.com/Anurag-YadavIIH/ai-resume-tailor) | Tailors a resume to a job description with match scoring and PDF export. [Live demo](https://ai-resume-tailor-rho.vercel.app) | Java, Spring Boot, React, PostgreSQL |
| [**Agentic Job Copilot**](https://github.com/Anurag-YadavIIH/agentic-job-copilot) | Multi-agent assistant for the job application workflow, with a human approval step. | LangGraph, FastAPI, React, TypeScript |
| [**Retina AI Detection**](https://github.com/Anurag-YadavIIH/retina-ai-detection) | Grades diabetic retinopathy from a fundus photo (quadratic kappa 0.887 on 392 held-out patients) and marks hard exudates (Dice 0.68). [Live demo](https://retina-ai-detection.vercel.app) | PyTorch, ResNet18, Flask |
| [**MedTrace**](https://github.com/Anurag-YadavIIH/medtrace) | In progress, built for Idea Clinics: signed QR stickers for medicine packs, phone scanning, and batch recalls traced to patients. | FastAPI, PostgreSQL, SQLAlchemy |
| [**Gradient Express**](https://github.com/Anurag-YadavIIH/gradient-express) | Free, mobile-first game for learning AI/ML, medical imaging and DSA: 95 lessons, 293 tested questions and 8 labs. [Play it](https://gradient-express.vercel.app) | React, TypeScript, Vite, Vercel |
| [**Saree Design Matching**](https://github.com/Anurag-YadavIIH/saree-design-matching) | Colour-invariant design retrieval with a fine-tuned DINOv2 and contrastive loss: Rank-1 0.989 on 95 unseen designs. | PyTorch, DINOv2 |

---

### 🛠️ Tech stack

**Languages**
<br>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" />
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white" />
<img src="https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white" />

**Machine learning and computer vision**
<br>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/MONAI-00A3E0?style=flat&logoColor=white" />
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat&logo=tensorflow&logoColor=white" />
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white" />
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white" />
<img src="https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white" />
<img src="https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white" />

**LLMs and GenAI**
<br>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white" />
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langchain&logoColor=white" />
<img src="https://img.shields.io/badge/OpenAI_API-412991?style=flat&logo=openai&logoColor=white" />
<img src="https://img.shields.io/badge/Ollama-000000?style=flat&logo=ollama&logoColor=white" />
<img src="https://img.shields.io/badge/RAG-pgvector-336791?style=flat&logo=postgresql&logoColor=white" />

**Backend, cloud and deployment**
<br>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white" />
<img src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat&logo=springboot&logoColor=white" />
<img src="https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat&logo=redis&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/AWS-232F3E?style=flat&logo=amazonwebservices&logoColor=white" />
<img src="https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white" />
<img src="https://img.shields.io/badge/Vercel-000000?style=flat&logo=vercel&logoColor=white" />
<img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white" />

**Data and BI**
<br>
<img src="https://img.shields.io/badge/Power_BI-F2C811?style=flat&logo=powerbi&logoColor=black" />
<img src="https://img.shields.io/badge/Tableau-E97627?style=flat&logo=tableau&logoColor=white" />
<img src="https://img.shields.io/badge/Excel-217346?style=flat&logo=microsoftexcel&logoColor=white" />

**Engineering simulation**
<br>
<img src="https://img.shields.io/badge/Abaqus_FEA-005386?style=flat&logo=dassaultsystemes&logoColor=white" />

---

### 📊 GitHub activity

<p align="center">
  <img src="https://streak-stats.demolab.com?user=Anurag-YadavIIH&theme=github-dark-blue&hide_border=true" height="160" />
</p>

---

<p align="center">📫 Open to AI/ML, medical imaging and ocular biomechanics research roles. Let's connect on <a href="https://linkedin.com/in/anurag-yadav-ai">LinkedIn</a>.</p>
