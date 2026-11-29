<h1 align="center">Totti Adithana Sunarto</h1>
<p align="center"><b>AI Researcher & Software Engineer</b> · Jakarta, Indonesia</p>

<p align="center">
  <a href="mailto:tottiadithana95@gmail.com"><img src="https://img.shields.io/badge/Email-tottiadithana95%40gmail.com-D14836?style=flat&logo=gmail&logoColor=white"/></a>
  <a href="https://doi.org/10.1007/978-981-95-0433-6_25"><img src="https://img.shields.io/badge/Springer-IEMTRONICS%202025-005A9C?style=flat&logo=springer&logoColor=white"/></a>
  <img src="https://img.shields.io/badge/Alibaba%20Cloud-Certified%20Associate-FF6A00?style=flat&logo=alibabacloud&logoColor=white"/>
</p>

## Summary

Master's student in Computer Science at Bina Nusantara University, working on deep learning for vision and sequence recognition, on-device inference for Android, and geospatial AI. I build research pipelines end to end: data collection and processing, model design, evaluation, and deployment on real devices.

Before moving into AI, I completed a Bachelor's in Game Application and Technology and worked as a Game Engineer at Hige Studio, building real-time systems in C# and Unity.

## Highlights

- First author, peer-reviewed Springer paper (IEMTRONICS 2025); second paper accepted, proceedings forthcoming
- M.Sc. Computer Science, GPA 3.95/4.00 · B.Sc. Game Application and Technology, GPA 3.79/4.00
- Alibaba Cloud Certified Associate: Cloud Engineer
- Industry experience as Game Engineer at Hige Studio (PT Imdisal Kreatif Indonesia)

## Current Work

- **Master's thesis:** real-time Indonesian Sign Language (BISINDO) recognition on Android, using MediaPipe hand landmarks and a CNN with self-attention and BiLSTM, benchmarked against MViTv2
- **GeoAI:** crop suitability mapping for Banten, combining satellite, soil, climate, and terrain data in a pipeline running on Spark and HDFS

---

## Featured Projects

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/TottAditS/GeoAI_Analytics_Dashboard"><img src="https://raw.githubusercontent.com/TottAditS/GeoSuitability_AI_Analytics/main/scripts/modeling/figures/m05_error_map.png" height="230"/></a>
      <br/><sub><b>GeoAI Dashboard</b>: crop suitability on a 1 km grid, Banten</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/TottAditS/CNN-LSTM_BISINDO_Android"><img src="https://raw.githubusercontent.com/TottAditS/CNN-LSTM_BISINDO_Android/main/FeatureExtraction/Output/charts/feature_extraction_landmarks.png" height="230"/></a>
      <br/><sub><b>BISINDO Recognition</b>: MediaPipe hand landmarks → CNN-BiLSTM-Attention</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://github.com/TottAditS/CNN-LSTM_BISINDO_Android"><img src="https://raw.githubusercontent.com/TottAditS/CNN-LSTM_BISINDO_Android/main/AndroidEvaluation/charts/fig3_latency_en.png" height="230"/></a>
      <br/><sub><b>On-device evaluation</b>: inference latency on real Android phones</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://github.com/TottAditS/GraphSQLHybrid_Router"><img src="https://raw.githubusercontent.com/TottAditS/GraphSQLHybrid_Router/main/docs/visualisasi/04_jaringan_user_demo.png" height="230"/></a>
      <br/><sub><b>GraphSQL Hybrid Router</b>: Neo4j friend-recommendation graph</sub>
    </td>
  </tr>
</table>

### Geospatial AI & Data Engineering

| Project | Description | Stack |
|---|---|---|
| [**GeoSuitability AI Analytics**](https://github.com/TottAditS/GeoSuitability_AI_Analytics) | Explainable multimodal GeoAI model for land suitability. Integrates satellite imagery, soil, climate, and topography. Includes 16 ML/DL experiments with spatially held-out validation, calibrated prediction intervals, and SHAP explanations. Spark on HDFS (Docker) is benchmarked against scikit-learn. | Python · PyTorch · Spark · HDFS · Docker · SHAP |
| [**GeoAI Analytics Dashboard**](https://github.com/TottAditS/GeoAI_Analytics_Dashboard) | Interactive Streamlit dashboard for crop suitability on a 1 km grid: suitability maps, ML experiment results, an AI Lab, and graph analytics. Has automated tests. | Python · Streamlit · Pytest |
| [**GraphSQL Hybrid Router**](https://github.com/TottAditS/GraphSQLHybrid_Router) | Research prototype that routes each query to SQLite or Neo4j based on query type. Built on an experimental comparison over the Pokec social-network dataset. | Python · SQLite · Neo4j |
| [**Student Performance Analytics**](https://github.com/TottAditS/Student-Performance-Analytics) | ETL pipeline for the UCI student dropout dataset (4,424 students), followed by a Power BI dashboard. | Python · Pandas · Power BI |

### Computer Vision & Mobile AI (BISINDO)

| Project | Description | Stack |
|---|---|---|
| [**CNN-LSTM BISINDO Android**](https://github.com/TottAditS/CNN-LSTM_BISINDO_Android) | Thesis research: dynamic BISINDO gesture recognition with a CNN, spatial attention, and LSTM-attention model. Benchmarked against MViTv2 on WL-BISINDO and evaluated on real Android devices for accuracy, latency, and model size. | Python · PyTorch · MediaPipe |
| [**BISINDO Android App**](https://github.com/TottAditS/BISINDO_ANDROID_APP) | Native Android app that recognizes BISINDO signs in real time with on-device inference. | Kotlin · Android · On-device ML |
| [**Sign Comparison CNN**](https://github.com/TottAditS/SignComparisonCNN) | Comparison of CNN-LSTM-Attention and MobileNet-Transformer for BISINDO recognition, with a focus on accuracy and efficiency for real-time use. | Python · PyTorch |

### Machine Learning & NLP

| Project | Description | Stack |
|---|---|---|
| [**Indonesian Economy Sentiment Analysis**](https://github.com/TottAditS/Q1_Indonesian_Economy_Sentiment_Analysis) | Comparison of classical ML and deep learning models for Indonesian sentiment analysis. IndoBERT performed best. Evaluates preprocessing, feature engineering, fine-tuning, and compute cost. | Python · Hugging Face · IndoBERT |
| [**CNN Watches Multi-Classifier**](https://github.com/TottAditS/CNN-Watches-Multi-Classifier) | End-to-end image classification with data augmentation and weighted sampling to handle class imbalance. | Python · PyTorch |
| [**Wine Quality Prediction**](https://github.com/TottAditS/WineQualityPredictionMachineLearning) | Comparison of several ML models for predicting wine quality. | Python · Scikit-learn |

---

## Publications

- **T. A. Sunarto** et al., research paper based on *Agent Zero*, a serious game on flood awareness. *IEMTRONICS 2025*, Springer. [DOI: 10.1007/978-981-95-0433-6_25](https://doi.org/10.1007/978-981-95-0433-6_25)
- Second paper accepted; proceedings forthcoming.

---

## Tech Stack

**AI / ML & Data**
<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white"/>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat&logo=opencv&logoColor=white"/>
<img src="https://img.shields.io/badge/MediaPipe-0097A7?style=flat&logo=google&logoColor=white"/>
<img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat&logo=huggingface&logoColor=black"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/Jupyter-F37626?style=flat&logo=jupyter&logoColor=white"/>
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white"/>
<img src="https://img.shields.io/badge/Power%20BI-F2C811?style=flat&logo=powerbi&logoColor=black"/>

**Big Data, Databases & Cloud**
<br/>
<img src="https://img.shields.io/badge/Apache%20Spark-E25A1C?style=flat&logo=apachespark&logoColor=white"/>
<img src="https://img.shields.io/badge/Hadoop%20HDFS-66CCFF?style=flat&logo=apachehadoop&logoColor=black"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Neo4j-4581C3?style=flat&logo=neo4j&logoColor=white"/>
<img src="https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white"/>
<img src="https://img.shields.io/badge/Alibaba%20Cloud-FF6A00?style=flat&logo=alibabacloud&logoColor=white"/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black"/>

**Software & Mobile**
<br/>
<img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white"/>
<img src="https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white"/>
<img src="https://img.shields.io/badge/C%23-512BD4?style=flat&logo=dotnet&logoColor=white"/>
<img src="https://img.shields.io/badge/Unity-000000?style=flat&logo=unity&logoColor=white"/>
<img src="https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white"/>

---

## Earlier Work: Game Development

During my Bachelor's and at Hige Studio, I built real-time systems in Unity and C#: AI agent behavior, NavMesh pathfinding, physics-based simulation, save/load persistence, and performance optimization.

<details>
<summary><b>Show game projects</b></summary>
<br/>

| Project | Highlights |
|---|---|
| [**Agent Zero**](https://github.com/TottAditS/AgentZero) | 2D serious game about flood awareness. Lead programmer. Produced a first-author Springer paper. · [itch.io](https://tottadits.itch.io/agent-zero) |
| [**Determined Path**](https://github.com/TottAditS/Determined-Path) | 3D bus-driving simulation with NPC behavior and capacity constraints. Shown at IGI Showcase and GameToday. · [itch.io](https://juan-xavier.itch.io/determined-path) |
| [**TaskForce**](https://github.com/TottAditS/TaskForce) | Physics-based flight simulator (drag, angular drag, force application). Built solo in 2 weeks. · [itch.io](https://tottadits.itch.io/taskforce) |
| [**TOADS-3D**](https://github.com/TottAditS/TOADS-3D) | 3D tank battle prototype with NavMesh-based enemy AI. · [itch.io](https://tottadits.itch.io/toads) |
| [**Karantin**](https://github.com/TottAditS/Karantin) | FPS prototype for testing the New Input System, URP post-processing, optimization, and Netcode for GameObjects. |

</details>
