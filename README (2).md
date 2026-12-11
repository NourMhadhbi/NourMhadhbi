<div align="center">

<img src="assets/banner.svg" width="100%" alt="Nour Mhadhbi — Ingénierie des données et IA"/>

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-Visiter_le_site-C9637A?style=for-the-badge&logo=googlechrome&logoColor=white)](https://VOTRE-PORTFOLIO.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Nour_Mhadhbi-241621?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mhadhbi-nour-14a386253)
[![Email](https://img.shields.io/badge/Email-mhadhbinouur%40gmail.com-241621?style=for-the-badge&logo=gmail&logoColor=white)](mailto:mhadhbinouur@gmail.com)

<sub>🇫🇷 <a href="#francais"><b>Français</b></a> &nbsp;·&nbsp; 🇬🇧 <a href="#english"><b>English</b></a></sub>

</div>

<br/>

<a name="francais"></a>

<img src="assets/s01.svg" width="100%" alt="01 — À propos"/>

<table>
<tr>
<td width="190" valign="top" align="center">
<img src="nour-mhadhbi-pro.jpg" width="170" alt="Nour Mhadhbi"/>
</td>
<td valign="top">

Étudiante en 3ᵉ année du cycle ingénieur **Ingénierie des Données et Systèmes Décisionnels** à l'ENET'Com Sfax, diplômée en Informatique Appliquée à la Gestion (FSEGS Sfax) avec un double diplôme de l'**Université du Mans**.

Je transforme des données brutes en solutions **fiables, mesurables et prêtes pour la production**, de l'entrepôt de données au modèle déployé.

**Recherche un stage de fin d'études (PFE)** en Data Engineering, BI ou IA.

</td>
</tr>
</table>

| | |
|:--|:--|
| **Fondations** | Data Warehousing · ETL · Modélisation dimensionnelle · Spark · Kafka · Databricks |
| **IA appliquée** | Machine Learning · Deep Learning (GNN) · RAG · Évaluation de LLM |
| **Industrialisation** | MLflow · DagsHub · DVC · Docker · CI/CD (GitHub Actions) |
| **Développement** | Applications full-stack : Spring Boot · FastAPI · React · Flutter |

<img src="assets/stats.svg" width="100%" alt="Chiffres clés : 4 stages, 11 projets, 3 langues, 30+ technologies"/>

<br/>

<img src="assets/s02.svg" width="100%" alt="02 — Projets"/>

### Projets phares

<table>
<tr>
<td width="50%" valign="top">

#### 🧬 PubMed Data Warehouse
Entrepôt de données de bout en bout à partir de **4 036 fichiers XML PubMed** : nettoyage tracé, **schéma en étoile** avec tables de pont pondérées, chargement transactionnel, 14+ contrôles de validation et dashboard Grafana OLAP. Lancement en une commande avec Docker.

**14 tables · 12 vues SQL · ~88 000 lignes · 15 panneaux**

`Python` `pandas` `PostgreSQL` `Docker` `Grafana`

**[Voir le dépôt →](https://github.com/NourMhadhbi/pubmed-data-warehouse-analytics)**

</td>
<td width="50%" valign="top">

#### 🚚 Smart Food Chain · *projet d'équipe*
Surveillance **temps réel** de la chaîne du froid : Kafka → Spark Structured Streaming (fenêtres glissantes, sessions, watermark) → PostgreSQL → Grafana, avec alertes à 3 niveaux. Couplée à une plateforme **Databricks** en architecture Medallion (Bronze → Silver → Gold).

**4 camions · 3 topics Kafka · 2 faits, 5 dimensions**

`Kafka` `Spark` `Databricks` `Delta Lake` `PostgreSQL`

**[Voir le dépôt →](https://github.com/kchaou-mariem/smart_food_chain)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🛒 Retail Intelligence Platform
Plateforme d'analyse des données clients et transactionnelles : pipelines **Batch & Streaming**, dashboards Grafana, chaîne **MLOps** complète et chatbot RAG.

`Spark` `Kafka` `PostgreSQL` `MLflow` `DagsHub` `FastAPI` `n8n` `React`

**[Voir le dépôt →](https://github.com/ZeinebGhrab/HM-Retail-Intelligence-platform)**

</td>
<td width="50%" valign="top">

#### 📚 DocuMind · Assistant RAG
Assistant conversationnel qui interroge des documentations techniques en langage naturel avec réponses sourcées. Qualité évaluée avec **RAGAS**, expériences suivies avec MLflow.

`RAG` `ChromaDB` `FastAPI` `Docker` `DVC` `GitHub Actions`

**[Voir le dépôt →](https://github.com/NourMhadhbi/Documind)**

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🧠 NeuroScan ASD · Détection de l'autisme
Classification de sujets ABIDE I à partir de graphes de connectivité cérébrale avec un **Graph Attention Network (GAT-LI)**. Plateforme Flask d'analyse de fichiers IRMf.

`PyTorch` `GNN` `Scikit-learn` `Flask`

**[Voir le dépôt →](https://github.com/NourMhadhbi/Neuroscan-asd)**

</td>
<td width="50%" valign="top">

#### 🛍️ Shop Lifting · Anavid Smart Retail
Acheminement des alertes de détection de vol vers une application mobile : API REST sécurisée par token, cache Redis, déploiement Docker Compose.

`Django REST` `Ionic React` `Redis` `MySQL` `Docker`

**[Voir le dépôt →](https://github.com/nour-mhadhbi/anavid-shop-lifting)**

</td>
</tr>
</table>

<details>
<summary><b>Autres projets (5)</b></summary>

<br/>

| Projet | Description | Stack | Code |
|:--|:--|:--|:-:|
| **Gestionnaire de tâches intelligent** | Affectation selon compétences, charge et disponibilité · timeline Kanban · détection des projets à risque | Spring Boot · JPA · MySQL | [↗](https://github.com/nour-mhadhbi/smart-task-manager) |
| **EduAdmin (OnLearn)** | Gestion des présences, 3 rôles, pointage par reconnaissance faciale, exports Excel/PDF | PHP MVC · MySQL · DeepFace | [↗](https://github.com/NourMhadhbi/EduAdmin) |
| **Gestion de factures** | Suivi automatique du statut selon les règlements, factures PDF, rapports financiers | Flask · MySQL · Docker | [↗](https://github.com/nour-mhadhbi/invoice-manager-flask) |
| **Réservation municipale** | Gestion des demandes de réservation pour une municipalité | Spring Boot · Bootstrap | [↗](https://github.com/nour-mhadhbi/municipal-reservation) |
| **App mobile cosmétique** | Application multiplateforme avec authentification et données Firebase | Flutter · Firebase | [↗](https://github.com/nour-mhadhbi/cosmetics-mobile-app) |

</details>

<br/>

<img src="assets/s03.svg" width="100%" alt="03 — Expérience"/>

| Période | Poste | Entreprise | Réalisations |
|:--|:--|:--|:--|
| **Juin 2026** | Stagiaire, Retail Intelligence | **Anavid** · Sfax | Pipelines Kafka/Spark, feature engineering, MLOps (MLflow, DagsHub, CI/CD), dashboards Grafana, chatbot RAG |
| **Juil. 2025** | Stagiaire d'été, DomiService | **Azin** · Sfax | Plateforme de services à domicile : API Node/Express, interface React |
| **Juin – Oct. 2024** | Développeuse Full-Stack Web | **Advantry X** · Sfax | Maintenance et évolution d'une plateforme de suivi de production |
| **Jan. – Juin 2024** | Stage de fin d'études, GMAO | **Advantry X** · Sfax | Conception d'une plateforme GMAO · [code ↗](https://github.com/NourMhadhbi/ProjetGMAO) |

<br/>

<img src="assets/s04.svg" width="100%" alt="04 — Compétences"/>

| | |
|:--|:--|
| **Big Data & Streaming** | ![Apache Spark](https://img.shields.io/badge/Apache_Spark-241621?style=flat-square&logo=apachespark&logoColor=white) ![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-241621?style=flat-square&logo=apachekafka&logoColor=white) ![Databricks](https://img.shields.io/badge/Databricks-241621?style=flat-square&logo=databricks&logoColor=white) ![Delta Lake](https://img.shields.io/badge/Delta_Lake-241621?style=flat-square&logo=delta&logoColor=white) |
| **MLOps & Monitoring** | ![MLflow](https://img.shields.io/badge/MLflow-241621?style=flat-square&logo=mlflow&logoColor=white) ![DagsHub](https://img.shields.io/badge/DagsHub-241621?style=flat-square&logo=git&logoColor=white) ![DVC](https://img.shields.io/badge/DVC-241621?style=flat-square&logo=dvc&logoColor=white) ![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-241621?style=flat-square&logo=githubactions&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-241621?style=flat-square&logo=grafana&logoColor=white) ![n8n](https://img.shields.io/badge/n8n-241621?style=flat-square&logo=n8n&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-241621?style=flat-square&logo=docker&logoColor=white) |
| **Langages** | ![Python](https://img.shields.io/badge/Python-241621?style=flat-square&logo=python&logoColor=white) ![Java](https://img.shields.io/badge/Java-241621?style=flat-square&logo=openjdk&logoColor=white) ![Scala](https://img.shields.io/badge/Scala-241621?style=flat-square&logo=scala&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-241621?style=flat-square&logo=javascript&logoColor=white) ![PHP](https://img.shields.io/badge/PHP-241621?style=flat-square&logo=php&logoColor=white) ![C](https://img.shields.io/badge/C-241621?style=flat-square&logo=c&logoColor=white) ![C#](https://img.shields.io/badge/C#-241621?style=flat-square&logo=csharp&logoColor=white) ![Dart](https://img.shields.io/badge/Dart-241621?style=flat-square&logo=dart&logoColor=white) ![PL/SQL](https://img.shields.io/badge/PL/SQL-241621?style=flat-square&logo=oracle&logoColor=white) |
| **Frameworks** | ![Spring Boot](https://img.shields.io/badge/Spring_Boot-241621?style=flat-square&logo=springboot&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-241621?style=flat-square&logo=fastapi&logoColor=white) ![React](https://img.shields.io/badge/React-241621?style=flat-square&logo=react&logoColor=white) ![Express](https://img.shields.io/badge/Express-241621?style=flat-square&logo=express&logoColor=white) ![Symfony](https://img.shields.io/badge/Symfony-241621?style=flat-square&logo=symfony&logoColor=white) ![Laravel](https://img.shields.io/badge/Laravel-241621?style=flat-square&logo=laravel&logoColor=white) ![Flutter](https://img.shields.io/badge/Flutter-241621?style=flat-square&logo=flutter&logoColor=white) ![Ionic](https://img.shields.io/badge/Ionic-241621?style=flat-square&logo=ionic&logoColor=white) |
| **Bases de données** | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-241621?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-241621?style=flat-square&logo=mysql&logoColor=white) ![MongoDB](https://img.shields.io/badge/MongoDB-241621?style=flat-square&logo=mongodb&logoColor=white) |
| **Outils** | ![Git](https://img.shields.io/badge/Git-241621?style=flat-square&logo=git&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-241621?style=flat-square&logo=linux&logoColor=white) ![VS Code](https://img.shields.io/badge/VS_Code-241621?style=flat-square&logo=visualstudiocode&logoColor=white) ![IntelliJ IDEA](https://img.shields.io/badge/IntelliJ_IDEA-241621?style=flat-square&logo=intellijidea&logoColor=white) ![Node.js](https://img.shields.io/badge/Node.js-241621?style=flat-square&logo=nodedotjs&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-241621?style=flat-square&logo=jupyter&logoColor=white) ![Android Studio](https://img.shields.io/badge/Android_Studio-241621?style=flat-square&logo=androidstudio&logoColor=white) |

<br/>

<img src="assets/s05.svg" width="100%" alt="05 — Parcours"/>

| Période | Formation | Établissement |
|:--|:--|:--|
| 2024 – présent | Cycle ingénieur, Ingénierie des Données & Systèmes Décisionnels | ENET'Com, Sfax |
| 2021 – 2024 | Licence en Informatique Appliquée à la Gestion · double diplôme | FSEGS Sfax · Université du Mans |
| 2020 – 2021 | Baccalauréat, Sciences Expérimentales | Lycée 15 Novembre 1955, Sfax |

**Langues** · Arabe (langue maternelle) · Français (bon niveau) · Anglais (intermédiaire)
**Engagement** · Membre du Microsoft Tech Club, FSEGS
**Centres d'intérêt** · IA, Data Science, Machine Learning, Deep Learning, Industrie 4.0

<br/>

---

<a name="english"></a>

<details>
<summary><h2>🇬🇧 English version</h2></summary>

<br/>

### About

Third-year engineering student in **Data Engineering and Decision Support Systems** at ENET'Com Sfax, with a degree in Applied Computer Science to Management (FSEGS Sfax) and a dual degree from **Le Mans University**, France.

I turn raw data into **reliable, measurable, production-ready** solutions, from the data warehouse to the deployed model. **Looking for a final-year internship** in Data Engineering, BI or AI.

### Featured projects

| Project | Summary | Stack | Code |
|:--|:--|:--|:-:|
| **PubMed Data Warehouse** | End-to-end warehouse from 4,036 PubMed XML files: logged cleaning, star schema with weighted bridges, transactional load, 14+ validation checks, Grafana OLAP dashboard | Python · pandas · PostgreSQL · Docker · Grafana | [↗](https://github.com/NourMhadhbi/pubmed-data-warehouse-analytics) |
| **Smart Food Chain** *(team)* | Real-time cold-chain monitoring (Kafka → Spark Streaming → PostgreSQL → Grafana) plus a Databricks Medallion platform | Kafka · Spark · Databricks · Delta Lake | [↗](https://github.com/kchaou-mariem/smart_food_chain) |
| **Retail Intelligence Platform** | Batch/Streaming pipelines, Grafana dashboards, full MLOps chain, RAG chatbot | Spark · Kafka · MLflow · FastAPI | [↗](https://github.com/ZeinebGhrab/HM-Retail-Intelligence-platform) |
| **DocuMind** | Natural-language querying of technical docs with sourced answers, evaluated with RAGAS | ChromaDB · FastAPI · Docker · DVC | [↗](https://github.com/NourMhadhbi/Documind) |
| **NeuroScan ASD** | Autism detection from ABIDE I brain-connectivity graphs (GAT-LI), Flask fMRI analysis app | PyTorch · GNN · Flask | [↗](https://github.com/NourMhadhbi/Neuroscan-asd) |
| **Shop Lifting** | Theft-alert delivery to a mobile app: token-secured REST API, Redis cache, Docker Compose | Django REST · Ionic React · Redis | [↗](https://github.com/nour-mhadhbi/anavid-shop-lifting) |
| **Smart Task Manager** | Skill/workload-based assignment, Kanban timeline, at-risk detection | Spring Boot · MySQL | [↗](https://github.com/nour-mhadhbi/smart-task-manager) |
| **EduAdmin (OnLearn)** | Attendance management, facial-recognition check-in, Excel/PDF exports | PHP MVC · DeepFace | [↗](https://github.com/NourMhadhbi/EduAdmin) |
| **Invoice Manager** | Automatic invoice status tracking, PDF generation, financial reports | Flask · MySQL · Docker | [↗](https://github.com/nour-mhadhbi/invoice-manager-flask) |
| **Municipal Reservation Platform** | Reservation request management for a municipality | Spring Boot · Bootstrap | [↗](https://github.com/nour-mhadhbi/municipal-reservation) |
| **Cosmetics Mobile App** | Cross-platform app with Firebase auth and data | Flutter · Firebase | [↗](https://github.com/nour-mhadhbi/cosmetics-mobile-app) |

### Experience

| Period | Role | Company | Highlights |
|:--|:--|:--|:--|
| **June 2026** | Intern, Retail Intelligence | **Anavid** · Sfax | Kafka/Spark pipelines, MLOps, Grafana, RAG chatbot |
| **July 2025** | Summer intern, DomiService | **Azin** · Sfax | Home-services platform: Node/Express API, React UI |
| **June – Oct. 2024** | Full-Stack Web Developer | **Advantry X** · Sfax | Maintained a production-tracking platform |
| **Jan. – June 2024** | Final-year internship, CMMS | **Advantry X** · Sfax | Designed a CMMS web platform |

### Education & languages

- **2024 – present** · Engineering degree, Data Engineering & Decision Systems — ENET'Com, Sfax
- **2021 – 2024** · Bachelor's in Applied Computer Science to Management (dual degree) — FSEGS Sfax / Le Mans University
- **Languages** · Arabic (native) · French (good) · English (intermediate)
- **Skills** · same stack as the French section above

</details>

<br/>

<img src="assets/footer.svg" width="100%" alt="Parlons données et IA"/>
