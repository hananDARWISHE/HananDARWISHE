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

### 🚀 Research & Engineering Focus
* **Spatial AI & Conversational GIS:** Architecting multi-agent Large Language Model (LLM) systems tightly coupled with PostgreSQL/PostGIS for schema-agnostic, natural-language geospatial analytics.
* **Geospatial & Environmental Modeling:** Remote sensing, UAV/Drone photogrammetry & 3D accuracy modeling, urban hydrology, stormwater infiltration feasibility, and flood risk assessment.
* **AI Agents & EdTech:** Designing domain-grounded AI tutors and interactive learning platforms tailored for higher education in civil engineering, hydrology, and GIScience.

---

### 💻 Tech Stack & Tools
* **Languages:** Python, SQL, JavaScript, HTML5/CSS3
* **AI & Machine Learning:** Multi-Agent LLMs, LangChain, Groq, Prompt Engineering, RAG, scikit-learn (Random Forest, ANN/MLP, SVR), TensorFlow
* **GIS & Remote Sensing:** PostgreSQL/PostGIS, GeoAlchemy2, GeoPandas, Shapely, GDAL, Leaflet.js, ArcGIS Pro, QGIS, Google Earth Engine, ENVI, HEC-HMS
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
      <img src="https://raw.githubusercontent.com/hananDARWISHE/Conversational-GIS-Supplementary/main/docs/images/fig3_platform_showcase.png" alt="Conversational GIS Multi-Agent Outputs" />
      <p align="center"><sub><i>Multi-criteria suitability, statistical dashboards, density heatmaps & OSRM routing</i></sub></p>
    </td>
    <td width="50%">
      <img src="https://raw.githubusercontent.com/hananDARWISHE/Conversational-GIS-Supplementary/main/docs/images/fig4_geoanalystbench.png" alt="GeoAnalystBench External Validation" />
      <p align="center"><sub><i>Zero-shot generalization across international GeoAnalystBench vector datasets</i></sub></p>
    </td>
  </tr>
</table>

---

### 2. 🌧️ GeoPluviale IA — Rainwater Infiltration Feasibility & Spatial AI
[![Live App](https://img.shields.io/badge/Live_Demo-Explore_GeoPluviale_IA-0077B5?style=flat-square&logo=render&logoColor=white)](https://geopluviale-ia.onrender.com/)

* **Overview:** An interactive Web-GIS decision-support platform designed to evaluate stormwater and rainwater infiltration feasibility using multi-criteria spatial analysis — integrating **Hydrogeology**, **Topography/DEM**, and **Drinking Water Protection Perimeters (AEP)** — coupled with automated AI-generated diagnostic reports.
* **Tech Stack:** Python, Flask, Generative AI (LLM Diagnostic Reporting), Interactive Web Mapping (Leaflet.js).

<p align="center">
  <img width="92%" alt="GeoPluviale IA Interface" src="https://github.com/user-attachments/assets/88b57f11-c879-4bfb-9eda-d70222bec483" />
</p>

---

### 3. 💧 Hydrologie AI Tutor & HEC-HMS Interactive Lab (University of Lille)
[![Course Platform](https://img.shields.io/badge/AI_Course_Platform-Hydrologie-181717?style=flat-square&logo=github)](https://github.com/hananDARWISHE/Hydrologie)
[![HEC-HMS Lab](https://img.shields.io/badge/Practical_Evaluation-HEC--HMS_Quiz-28A745?style=flat-square&logo=github)](https://github.com/hananDARWISHE/Quiz)

* **Overview:** An interactive higher-education teaching platform (*Hydrologie de surface, Gestion Pluviale & Risques*) designed for Master's students in Civil Engineering & Water Sciences at the University of Lille. Each session integrates structured lectures (CM), hydraulic sizing formulas, worked exercises (TD), official solutions, and a **24/7 context-aware Groq LLM Tutor**, paired with an interactive **HEC-HMS** practical evaluation module with LaTeX/MathJax rendering.
* **Tech Stack:** Python, Flask, Groq LLM API, Bootstrap, MathJax/LaTeX, HTML/CSS/JS.

<!-- Drag and drop a screenshot of Hydrologie here in the GitHub editor -->

---

### 4. 🚁 UAV Photogrammetry 3D Positional Error Predictor (RF, ANN & SVR)
[![Repository](https://img.shields.io/badge/Source_Code-UAV_ML-181717?style=flat-square&logo=github)](https://github.com/hananDARWISHE/UAV)

* **Overview:** A machine-learning web application that trains and benchmarks three multi-output regression architectures — **Random Forest Regressor**, **Artificial Neural Network (MLP)**, and **Support Vector Regression (SVR)** — to predict 3D photogrammetric positioning errors (`Error_X`, `Error_Y`, `Error_Z` in cm) from UAV flight planning parameters (elevation, flight altitude, GSD, speed, nadir angle, front/side overlap, terrain, and land cover).
* **Tech Stack:** Python, Flask, scikit-learn, Pandas, NumPy, HTML/CSS.

<!-- Drag and drop a screenshot of the UAV app here in the GitHub editor -->

---

### 5. 🧠 Synapse — Personalized AI Student Support System (EdTech)
[![Repository](https://img.shields.io/badge/Source_Code-Synapse_EdTech-181717?style=flat-square&logo=github)](https://github.com/hananDARWISHE/site-web-synapse)

* **Overview:** A personalized educational web platform built around the vision *"Every Student is a School"*, integrating an **AI Tutor** with adaptive **smart study scheduling** to deliver individualized academic support and learning pathways.
* **Tech Stack:** Python, Flask, Tailwind CSS, AI Tutoring & Scheduling UI.

<table>
  <tr>
    <td width="50%">
      <img src="https://raw.githubusercontent.com/hananDARWISHE/site-web-synapse/main/static/images/ai-tutor.png" alt="Synapse AI Tutor" />
      <p align="center"><sub><i>Personalized AI Tutor Interface</i></sub></p>
    </td>
    <td width="50%">
      <img src="https://raw.githubusercontent.com/hananDARWISHE/site-web-synapse/main/static/images/schedule.png" alt="Synapse Smart Schedule" />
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
