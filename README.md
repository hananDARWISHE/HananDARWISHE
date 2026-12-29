<div align="center">

# 👋 Hi, I'm Hanan Darwishe

**Ph.D. | Senior Researcher & AI/GIS Developer — University of Lille (LGCgE Laboratory), France**

*15+ years bridging Geographic Information Science (GIScience), Environmental & Hydrological Modeling, and Generative / Agentic Artificial Intelligence.*

[![ORCID](https://img.shields.io/badge/ORCID-0000--0001--7408--5025-A6CE39?style=for-the-badge&logo=orcid&logoColor=white)](https://orcid.org/0000-0001-7408-5025)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-Publications-4285F4?style=for-the-badge&logo=googlescholar&logoColor=white)](https://scholar.google.com/citations?user=ZLbrEmEAAAAJ&hl=en&oi=ao)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Hanan_Darwishe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/hanan-darwishe-a6a51220/)
[![Email](https://img.shields.io/badge/Email-University_of_Lille-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:hanan.darwishe@univ-lille.fr)

</div>

---

### 🚀 What I Do:
* **Geospatial & Environmental Modeling:** Remote Sensing, UAV/Drone imagery processing, flood risk modeling, and spatial statistical analysis.
* **Spatial AI & Conversational GIS:** Building conversational GIS tools and integrating Large Language Models (LLMs) with geospatial databases and spatial analysis pipelines.
* **AI Agents & EdTech:** Designing and deploying intelligent AI Agents and interactive multi-agent workflows tailored for educational technologies and automated learning platforms.

---

### 💻 Tech Stack & Tools
* **Languages:** Python, SQL, JavaScript, HTML5/CSS3
* **AI & Machine Learning:** Multi-Agent LLMs, LangChain, Groq, Prompt Engineering, RAG, scikit-learn (Random Forest, ANN/MLP, SVR), TensorFlow
* **GIS, Remote Sensing & Hydrology:** PostgreSQL/PostGIS, GeoAlchemy2, GeoPandas, Shapely, GDAL, Leaflet.js, ArcGIS Pro, QGIS, Google Earth Engine, ENVI, SWMM, HEC-HMS
* **Web & Deployment:** Flask, Streamlit, Chart.js, Docker, Render, Supabase

---

## 🌟 Featured Projects

### 1. 🗺️ Conversational GIS — Multi-Agent LLM Platform for Geospatial Analysis
[![Live App](https://img.shields.io/badge/Live_Demo-Render-46E3B7?style=flat-square&logo=render&logoColor=black)](https://conversational-gis-web.onrender.com/)
[![Repository](https://img.shields.io/badge/Code_%26_Benchmarks-GitHub-181717?style=flat-square&logo=github)](https://github.com/hananDARWISHE/Conversational-GIS-Supplementary)

* **Overview:** A web-native, multi-tenant Conversational GIS platform powered by a cooperative **seven-agent LLM pipeline** (*Dispatcher, Clarification, Spatial, Statistical, Route, Heatmap Planners,* and *Semantic Analyst*) strictly decoupling natural-language reasoning from deterministic PostGIS execution inside a hardened read-only sandbox. Supports dynamic schema & UTM projection inference on user-uploaded GeoJSON, Zipped Shapefile, and CSV layers.
* **Key Highlights:** Achieved **91.93%** mean accuracy across 384 repeat benchmark runs (`96.67% vs. 73.33%` over a monolithic single-agent baseline, McNemar's `p = 0.0156`), plus live external validation on international **GeoAnalystBench** vector workflows.
* **Tech Stack:** Python, Flask, PostgreSQL/PostGIS, SQLAlchemy/GeoAlchemy2, GeoPandas, Leaflet.js, Chart.js, OSRM, Docker, Groq (GPT-OSS-120B).

<table>
  <tr>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/bb70be7d-66fe-4681-b033-4c5de6aa31ce" alt="Conversational GIS Multi-Agent Outputs" />
      <p align="center"><sub><i>Multi-criteria suitability, statistical dashboards, density heatmaps & OSRM routing</i></sub></p>
    </td>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/412e80b4-8a4a-41a4-b445-cfafbdcd52ea" alt="GeoAnalystBench External Validation" />
      <p align="center"><sub><i>Zero-shot generalization across international GeoAnalystBench vector datasets</i></sub></p>
    </td>
  </tr>
</table>

---

### 2. 🌊 ETAGEP — Digital Twin & AI Hydrodynamic Decision-Support Platform (LGCgE / MEL)
[![Live App](https://img.shields.io/badge/Live_Demo-Explore_ETAGEP-00A8E8?style=flat-square&logo=render&logoColor=white)](https://etagep.onrender.com/)
![Private Repo](https://img.shields.io/badge/Research_Code-Private_Repository-6c757d?style=flat-square&logo=github)

* **Overview:** An operational **Digital Twin & In-Situ Observatory Web-GIS** developed within the **Université de Lille / LGCgE / MEL / Agence de l'Eau / Région Hauts-de-France** partnership to monitor stormwater infiltration in silty soils across **12 instrumented experimental bioswales (*noues*)**. Combines 10-minute telemetered rainfall and TDR soil-moisture time series, a **Random Forest hydrodynamic surrogate model** trained on **2,200 SWMM / Green-Ampt scenarios** (*R² = 0.9999*, integrating Nature-Based Solutions vegetation synergy & earthworm bioturbation), an **ERT petrophysical Archie's-law module** (electrical resistivity to water content & permeability), and automated **Groq LLM (`GPT-OSS-120B`) hydrodynamic expertise reports**.
* **Tech Stack:** Python, Flask, Web-GIS (Leaflet.js), SWMM / Green-Ampt Modeling, Random Forest (scikit-learn), ERT Petrophysics, Time-Series Telemetry, Groq LLM (`GPT-OSS-120B`).

<table>
  <tr>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/ca0d7aaa-4ec6-4a55-b3b0-91abc65056f0" alt="ETAGEP In-Situ GIS Observatory" />
      <p align="center"><sub><i>In-Situ GIS Observatory (12 instrumented bioswales & 10-min hydrograph telemetry)</i></sub></p>
    </td>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/60b72ef5-33d2-4b36-a62d-08765cd775ae" alt="ETAGEP Predictive AI Simulator & ERT Model" />
      <p align="center"><sub><i>Predictive Random Forest Surrogate Simulator (SWMM/Green-Ampt) & ERT Petrophysical Model</i></sub></p>
    </td>
  </tr>
</table>

---

### 3. 🌧️ GeoPluviale IA — Rainwater Infiltration Feasibility & Spatial AI
[![Live App](https://img.shields.io/badge/Live_Demo-Explore_GeoPluviale_IA-0077B5?style=flat-square&logo=render&logoColor=white)](https://geopluviale-ia.onrender.com/)
![Private Repo](https://img.shields.io/badge/Research_Code-Private_Repository-6c757d?style=flat-square&logo=github)

* **Overview:** An interactive Web-GIS decision-support platform designed to evaluate stormwater and rainwater infiltration feasibility using multi-criteria spatial analysis — integrating **Hydrogeology**, **Topography/DEM**, and **Drinking Water Protection Perimeters (AEP)** — coupled with automated AI-generated diagnostic reports.
* **Tech Stack:** Python, Flask, Generative AI (LLM Diagnostic Reporting), Interactive Web Mapping (Leaflet.js).

<p align="center">
  <img width="92%" alt="GeoPluviale IA Interface" src="https://github.com/user-attachments/assets/88b57f11-c879-4bfb-9eda-d70222bec483" />
  <br />
  <sub><i>Multi-criteria rainwater infiltration Web-GIS & automated LLM diagnostic reporting</i></sub>
</p>

---

### 4. 💧 HydroMaster — AI-Powered Hydrology Course & HEC-HMS Lab (University of Lille)
[![Live App](https://img.shields.io/badge/Live_Platform-HydroMaster_Univ_Lille-46E3B7?style=flat-square&logo=render&logoColor=black)](https://hydrologie.onrender.com/)
[![Course Platform](https://img.shields.io/badge/Source_Code-Hydrologie-181717?style=flat-square&logo=github)](https://github.com/hananDARWISHE/Hydrologie)
[![HEC-HMS Lab](https://img.shields.io/badge/Practical_Evaluation-HEC--HMS_Quiz-28A745?style=flat-square&logo=github)](https://github.com/hananDARWISHE/Quiz)

* **Overview:** An interactive 12-session higher-education learning platform (*Hydrologie de surface, Gestion Pluviale & Risques*) built for Master's students in Civil Engineering & Water Sciences at the University of Lille. Combines structured lectures (CM), LaTeX/MathJax hydraulic sizing formulas, worked exercises (TD), detailed solutions, and a **24/7 context-aware Groq AI Pedagogical Tutor**, complemented by an interactive **HEC-HMS** practical evaluation module.
* **Tech Stack:** Python, Flask, Groq LLM API, Bootstrap, MathJax/LaTeX, HTML/CSS/JS.

<table>
  <tr>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/f8f57f6e-87b7-4e26-9444-ff24c6979358" alt="HydroMaster AI Pedagogical Tutor & Session View" />
      <p align="center"><sub><i>Interactive Session View (CM/TD/Solutions, LaTeX Equations & Groq AI Tutor)</i></sub></p>
    </td>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/10b61d39-caa3-459f-9652-7850986dde00" alt="HydroMaster 12-Session Curriculum Dashboard" />
      <p align="center"><sub><i>12-Session Master Curriculum Dashboard (University of Lille)</i></sub></p>
    </td>
  </tr>
</table>

---

### 5. 🎓 AI Course Generator & Google Earth Engine Learning Studio
[![Live App](https://img.shields.io/badge/Live_Platform-Course_AI_Studio-7C3AED?style=flat-square&logo=render&logoColor=white)](https://course-ai-generation.onrender.com/)
![Private Repo](https://img.shields.io/badge/Research_Code-Private_Repository-6c757d?style=flat-square&logo=github)

* **Overview:** A full-stack, multilingual (**English, French, Arabic**) AI-powered Learning Management & Course Generation platform combining automated syllabus-to-course synthesis (`PDF` / table-of-contents ingestion via `pypdf`) with an embedded **Google Earth Engine (GEE) Remote Sensing Lab**. For any topic, the platform generates structured **summaries, flashcards, auto-graded quizzes, exercises, mind maps, custom prompt-driven study modules**, and **AI presentation slides**, while enabling live **Landsat-8** and **Sentinel-2** multi-band satellite composite exploration (*True Color, False Color, SWIR, Agriculture,* or custom RGB band combinations) for any geocoded location worldwide, backed by a teacher analytics dashboard and approval workflow.
* **Tech Stack:** Python, Flask, PostgreSQL (SQLAlchemy), Google Earth Engine API (`ee`), Groq LLM API, Hugging Face, `pypdf`, Geopy/Nominatim, Docker, Render.

<table>
  <tr>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/88d68926-2083-456d-9540-a2ac7b3e757d" alt="AI Course Generator Studio Interface" />
      <p align="center"><sub><i>Multilingual AI Course Generation & Study Modules</i></sub></p>
    </td>
    <td width="50%">
      <img src="https://github.com/user-attachments/assets/fe33ab88-5a72-4563-a23f-1c45f4e20235" alt="Interactive Quizzes, Flashcards & Mind Maps" />
      <p align="center"><sub><i>Automated Summaries, Quizzes, Flashcards & Mind Maps</i></sub></p>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <img width="55%" src="https://github.com/user-attachments/assets/ea9b2b9f-158d-4077-8734-48bcfcf8273a" alt="Google Earth Engine Remote Sensing Lab" />
      <p align="center"><sub><i>Embedded Google Earth Engine (Landsat-8 / Sentinel-2) Remote Sensing Lab</i></sub></p>
    </td>
  </tr>
</table>

---

### 6. 🧠 DadoORange — Personalized AI Student Support System (EdTech)
[![Repository](https://img.shields.io/badge/Source_Code-DadoORange_EdTech-181717?style=flat-square&logo=github)](https://github.com/hananDARWISHE/site-web-synapse)

* **Overview:** A personalized educational web platform built around the vision *"Every Student is a School"*, integrating an **AI Tutor** with adaptive **smart study scheduling** to deliver individualized academic support and learning pathways.
* **Tech Stack:** Python, Flask, Tailwind CSS, AI Tutoring & Scheduling UI.

<table>
  <tr>
    <td width="50%">
      <img src="https://raw.githubusercontent.com/hananDARWISHE/site-web-synapse/main/static/images/ai-tutor.png" alt="DadoORange AI Tutor" />
      <p align="center"><sub><i>Personalized AI Tutor Interface</i></sub></p>
    </td>
    <td width="50%">
      <img src="https://raw.githubusercontent.com/hananDARWISHE/site-web-synapse/main/static/images/schedule.png" alt="DadoORange Smart Schedule" />
      <p align="center"><sub><i>Adaptive Study Scheduling</i></sub></p>
    </td>
  </tr>
</table>

---

### 🌐 Let's Connect
* **ORCID:** [0000-0001-7408-5025](https://orcid.org/0000-0001-7408-5025)
* **Google Scholar:** [Publications Profile](https://scholar.google.com/citations?user=ZLbrEmEAAAAJ&hl=en&oi=ao)
* **LinkedIn:** [Hanan Darwishe](https://www.linkedin.com/in/hanan-darwishe-a6a51220/)
* **Email:** hanan.darwishe@univ-lille.fr | hanan.darwishe@gmail.com
