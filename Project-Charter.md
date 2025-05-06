# Project Charter: HealthDash – Healthcare Decision Support Dashboard

## Description
HealthDash is a web-based dashboard application developed to support data-driven decision-making in clinical environments. It aggregates and visualizes key patient and treatment data derived from synthetic electronic health records (EHR) generated via Synthea. The application is designed for use by healthcare administrators, particularly Clinical Operations Managers, to monitor patient demographics, track medication trends, analyze public health data, and predict hospital readmission risks using rule-based logic. By presenting intuitive, interactive charts and metrics, HealthDash empowers users to make informed clinical and operational decisions efficiently.

---

## Purpose
The primary purpose of HealthDash is to assist healthcare professionals in identifying critical patient trends and risk factors through visual analytics. The application seeks to streamline operational oversight and enhance public health responses by:
- Providing real-time demographic and treatment data insights.
- Enabling early detection of high-risk patient populations.
- Supporting regional public health tracking and vaccination analytics.
- Demonstrating the practical use of synthetic EHR data in decision-support systems.

---

## Project Objectives
1. Build a user-friendly, interactive web dashboard for healthcare data exploration.
2. Integrate data filtering features by age, gender, condition, medication, region, and time.
3. Visualize key metrics: patient counts, conditions, prescriptions, risk scores, and chronic trends.
4. Implement a rule-based algorithm to identify patients at high risk of readmission.
5. Ensure accurate aggregation, validation, and transformation of structured CSV data.
6. Support mock organizational login and role-based access using a simple authentication flow.
7. Provide a scalable backend infrastructure using Python (Flask) and Pandas.

---

## Project Scope
HealthDash focuses on the visualization of healthcare trends and operational metrics using synthetic data. Its primary users are clinical administrators and decision-makers within hypothetical healthcare organizations.

**Included in Scope:**
- Loading and parsing CSV-based EHR data from Synthea.
- Role-specific views for clinical managers.
- Visualization modules: Dashboard, Demographics, Treatments, Trends, Predictions.
- Age and condition-based filtering for population segmentation.
- Time-based analytics for treatment and immunization insights.

**Excluded from Scope:**
- Real-world hospital data or live patient records.
- Machine learning-based prediction models.
- Integration with real-time hospital systems or APIs.
- Direct clinical diagnosis or treatment recommendations.

---

## Resources
To support the development and deployment of HealthDash, the following resources are used:

- **Data Sources**:  
  - Synthea-generated EHRs in CSV format (`patients.csv`, `conditions.csv`, `encounters.csv`, etc.)

- **Technology Stack**:  
  - Frontend: HTML, Bootstrap 5, Chart.js  
  - Backend: Python (Flask), Pandas  
  - Hosting: Localhost / Cloud Run (GCP)  
  - Data Storage: In-memory dataframes (no persistent DB)  
  - Authentication: Simulated session-based login

---

