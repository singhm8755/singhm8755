[![Manthan Singh Jantwal - Data Science & ML Engineering](https://capsule-render.vercel.app/api?type=waving&color=0:667eea,100:764ba2&height=220&section=header&text=Manthan%20Singh%20Jantwal&fontSize=50&fontColor=ffffff&animation=fadeIn&fontAlignY=34&desc=MSc%20Data%20Science%20Graduate%20%7C%20Junior%20Data%20Analyst%20%26%20Data%20Scientist&descAlignY=58&descSize=15)](https://github.com/singhm8755)

---

## 👋 About Me

I'm an **MSc Data Science graduate** (Coventry University) looking for **Junior Data Analyst / Junior Data Scientist** roles. My core stack is **Python, SQL, Power BI, Tableau and Excel**, with hands-on experience building analytics dashboards, ETL pipelines and machine learning models.

**📍 Birmingham/Coventry, UK — open to remote roles and roles anywhere in England**
**🛂 Graduate Visa valid until Aug 2028 — no sponsorship required**
**📧 [manthanjantwaluk@gmail.com](mailto:manthanjantwaluk@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/manthan-singh-jantwal-4372a6147/)**

I build **end-to-end data solutions** that solve real business problems — from SQL analysis and dashboards to imbalanced classification, feature engineering and model deployment.

**What I focus on:**
- Predictive modeling & machine learning (ensemble methods, deep learning, risk scoring)
- Data engineering & ETL pipelines (Python, SQL, Apache Spark, AWS)
- Geospatial & location-based analytics (Haversine distance, OSRM, Folium)
- Bridging predictive models and business decisions
- Class imbalance handling, threshold tuning, cost-sensitive learning
- Python data science stack (pandas, scikit-learn, XGBoost, LSTM, Streamlit)

**Currently available for:** Junior Data Analyst, Junior Data Scientist and related graduate/entry-level data roles across the UK (remote or England-based).

---

## 🎯 Featured Projects

### 🛒 **CustomerIQ — End-to-End Customer Analytics Platform**
**SQL analytics, segmentation, churn, CLV and forecasting on real retail data**

- Built on **dunnhumby's Complete Journey** retail data (2,500 households, two years of transactions)
- **SQL** analysis and customer **segmentation**, **churn prediction**, **customer lifetime value** modelling and sales **forecasting**
- Campaign analysis with difference-in-differences, plus an **"ask your data"** feature that turns plain-English questions into safe, read-only SQL
- Live Streamlit app with screenshots and a full README in the repository
- **Stack**: Python, SQL, pandas, scikit-learn, Streamlit
- **[View Repository](https://github.com/singhm8755/CustomerIQ)**

---

### 📊 **Return Risk Prediction & Customer Lifetime Value** | MSc Dissertation
**Predicting e-commerce returns + quantifying business impact**

- **120,000 synthetic transactions** from 12,000 customers
- **XGBoost classification model** (F1: 0.50, ROC-AUC: 0.67) with SMOTE oversampling for imbalanced data
- **Threshold tuning** for business trade-offs between recall and specificity
- **CLV integration**: predicted return probabilities → customer-level profitability modeling
- **Business impact**: targeted intervention → **£0.49M portfolio CLV uplift**, £0.54M return cost reduction
- Full reproducible pipeline: data generation → EDA → modeling → financial impact
- **Stack**: Python, scikit-learn, XGBoost, pandas, matplotlib, Jupyter
- **[View Repository](https://github.com/singhm8755/7150CEM-Ecommerce-Returns-CLV)**

---

### 🗺️ **Postcode Router — Geospatial Delivery Optimization**
**Streamlit app for service area mapping & route optimization**

- Engineered **Streamlit-based postcode router** for delivery service coverage mapping
- **Vectorised Haversine distance calculations** (NumPy) to filter 40,000+ postcodes against geodesic radius
- **OSRM Docker integration** for true road distance calculations and drivable postcode identification
- **Interactive Folium maps** with real-time progress tracking, CSV export, sub-second query performance
- Deployed for operational route optimization at Aladdin's delivery service
- **Stack**: Python, Streamlit, NumPy, Folium, OSRM Docker, pandas
- **[View Repository](https://github.com/singhm8755/postcode-router)**

---

### 🌍 **Air Quality Index Prediction**
**Flask app that predicts an Air Quality Index value from pollutant and weather readings**

- Trained regression model served through a **Flask** web app: enter pollutant readings (CO, NOx, NO2, benzene and sensor responses) plus temperature/humidity, get a predicted AQI value with its health category and advice
- Model, scaler and feature list are versioned in the repo (`models/`) and loaded with joblib at startup
- Evaluation methodology is being documented properly in the repository README — earlier headline accuracy figures have been removed until they can be substantiated with a stated train/test split and metric
- **Stack**: Python, scikit-learn, Flask, pandas, NumPy
- **[View Repository](https://github.com/singhm8755/air-quality-prediction)**

---

### 💳 **Loan Default Prediction Model**
**PySpark MLlib pipeline for imbalanced credit-risk classification — and an honest lesson in metrics**

- Distributed **PySpark** pipeline over **67,463 loan records** comparing Logistic Regression, Random Forest and Gradient Boosting
- The data is heavily imbalanced (~90% non-default), so headline accuracy (~90%) mostly reflects the majority class and is **misleading on its own** — ROC-AUC was ~0.51, close to chance, which the repository README discusses openly
- Takeaway I can defend in an interview: for imbalanced problems, report ROC-AUC, precision and recall, not accuracy alone; next steps are class weighting/resampling and richer features
- **Stack**: Python, PySpark, Spark MLlib, SQL
- **[View Repository](https://github.com/singhm8755/loan-default-prediction)**

---

### 🌐 **MultiScraper — Multi-Tool Web Scraping Platform**
**Scalable ETL for e-commerce data extraction**

- Co-built a multi-tool web scraping platform with backend architecture, scraping engine and REST APIs
- Flask application with image/link extraction, SEO analysis, UK retailer price comparison, a history dashboard and analytics views backed by SQLite/SQLAlchemy
- Usage is tracked in-app (scraping jobs, results counts, timestamps); volume/accuracy figures are only quoted where the app's own history data supports them
- **Stack**: Python, REST APIs, Flask, databases, ETL/ELT pipelines
- **[View Repository](https://github.com/singhm8755/multiscraper)**

---

## 💻 Technical Stack

### 🤖 Machine Learning & Data Science
![Python](https://img.shields.io/badge/Python-3776ab?style=for-the-badge&logo=python&logoColor=ffffff)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=ffffff)
![XGBoost](https://img.shields.io/badge/XGBoost-1F77B4?style=for-the-badge&logo=xgboost&logoColor=ffffff)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=ffffff)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=ffffff)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=ffffff)
![Jupyter](https://img.shields.io/badge/Jupyter-F37726?style=for-the-badge&logo=jupyter&logoColor=ffffff)

**Core Skills**: Classification, imbalanced learning, hyperparameter tuning (GridSearchCV), feature engineering, ensemble methods, LSTM/deep learning, cross-validation, ROC/AUC analysis, SMOTE/ADASYN, credit risk scoring

---

### 📊 Data & SQL
![SQL](https://img.shields.io/badge/SQL-CC2927?style=for-the-badge&logo=sqlite&logoColor=ffffff)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=ffffff)
![MongoDB](https://img.shields.io/badge/MongoDB-13AA52?style=for-the-badge&logo=mongodb&logoColor=ffffff)
![Excel](https://img.shields.io/badge/Excel-217346?style=for-the-badge&logo=microsoft-excel&logoColor=ffffff)

**Core Skills**: Data cleaning & validation, exploratory data analysis (EDA), SQL aggregation, window functions, database design, data storytelling, AS/400

---

### 🚀 Data Engineering & Cloud
![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=ffffff)
![Apache Spark](https://img.shields.io/badge/Apache%20Spark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=ffffff)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=ffffff)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=ffffff)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=ffffff)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=ffffff)

**Core Skills**: ETL/ELT pipelines, REST APIs, big data tools (Spark, Hadoop), AWS, Streamlit web apps, version control, API integration, reproducible notebooks

---

### 📈 Visualization & BI
![Power BI](https://img.shields.io/badge/Power%20BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=000000)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=ffffff)
![Folium](https://img.shields.io/badge/Folium-77B900?style=for-the-badge&logoColor=ffffff)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557c?style=for-the-badge&logo=matplotlib&logoColor=ffffff)
![Seaborn](https://img.shields.io/badge/Seaborn-44B78B?style=for-the-badge&logoColor=ffffff)
![PowerPoint](https://img.shields.io/badge/PowerPoint-B4472C?style=for-the-badge&logo=microsoft-powerpoint&logoColor=ffffff)

**Core Skills**: Power BI and Tableau dashboard design, Excel reporting, geospatial visualization, statistical visualization, confusion matrices, ROC curves, business intelligence, data storytelling

---

## 🎓 Education & Certifications

**MSc Data Science** — Coventry University (May 2025 – May 2026)
- Dissertation: "Predicting Return Risk and Its Impact on Customer Lifetime Value in E-commerce"
- Modules: Programming for Data Science, Machine Learning, Big Data Analytics, Data Visualisation, Data Management Systems

**Bachelor of Computer Applications** — IEC University, India (Jul 2017 – Aug 2020)

**Certifications:**
- 🏆 **Oracle Cloud Infrastructure 2025 Certified AI Foundations Associate** — Oracle (Nov 2025)
- 🎓 **Intro to Machine Learning** — Kaggle (Oct 2025)

---

## 💼 Work Experience

**Manager** — Aladdin's (Rugeley, UK) | Jun 2025 – Jul 2026
- Managed order assignments to drivers based on optimal route planning, ensuring timely deliveries and efficient fleet utilisation
- Coordinated kitchen operations by monitoring order queue, managing food preparation timing and quality standards
- Managed inventory control and stock levels, implementing efficient procurement processes to minimize waste
- Engineered Streamlit-based postcode router for delivery service coverage mapping with geospatial analytics

**AI Research Fellow** — Klarbook, Inc. (Remote, USA) | Jul 2025 – Sep 2025
- Conducted AI readiness surveys and workflow analyses, extracting and quantitatively analyzing survey data (80% completion rate)
- Identified key inefficiencies for the 2025 AI Ops Benchmark Report
- Co-authored report sections delivering actionable industry insights for AI integration
- Collaborated with global student cohort on AI integration in business restructuring; presented at international conferences

**Developer & Project Coordinator** — Kinzin Assist Private Limited (New Delhi, India) | Feb 2023 – Dec 2024
- Integrated analytics instrumentation and dashboards to extract and visualize user behavior data → **20% increase in engagement**
- Engineered Python-based bulk emailer tool → **30% expansion in campaign reach**, **40% reduction in dispatch time**
- Led project lifecycles as primary client contact, achieving **95% on-time delivery** and **90%+ client satisfaction**
- Designed responsive, cross-platform web applications → **25% increase in mobile traffic**

**Marketing Head** — VD&D (Ghaziabad, India) | Jun 2020 – Jan 2023
- Analyzed e-commerce data from Amazon, Flipkart, Meesho, Shopee using Python & SQL to refine sales strategies
- Applied traffic pattern and behavior analytics → **20% increase in user engagement**
- Managed inventory analytics and process improvements → **10% improvement in operational efficiency and stock control**

**Subject Matter Expert** — Etisal International (Gurugram, India) | Jun 2015 – Jan 2017
- Strengthened international client relationships across Singapore and Dubai
- Collaborated with sales team on conversion strategy refinement → **5% increase in conversion rates**
- Maintained accurate sales records and reporting for data accuracy

---

## 📫 Let's Connect

[![Email](https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=ffffff)](mailto:manthanjantwaluk@gmail.com)
[![Phone](https://img.shields.io/badge/Phone-34A853?style=for-the-badge&logo=whatsapp&logoColor=ffffff)](tel:+447887129565)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=ffffff)](https://www.linkedin.com/in/manthan-singh-jantwal-4372a6147/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=ffffff)](https://github.com/singhm8755)

---

**📍 Birmingham/Coventry, UK | Graduate Visa (valid until Aug 2028, no sponsorship required) | [manthanjantwaluk@gmail.com](mailto:manthanjantwaluk@gmail.com) | [LinkedIn](https://www.linkedin.com/in/manthan-singh-jantwal-4372a6147/)**

**💡 Always interested in:** Data science challenges, ML engineering roles, fintech, e-commerce, geospatial analytics, and building scalable data solutions.
