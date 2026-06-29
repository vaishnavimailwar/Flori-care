<div align="center">

# 🌸 FloriCare
### AI-Powered Flower & Plant Health Diagnosis

*A client-side machine learning web app that diagnoses plant health using Support Vector Machines — runs entirely in your browser, no backend required*

[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![SVM](https://img.shields.io/badge/ML%20Algorithm-SVM-orange?style=flat)](#)
[![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=flat&logo=chart.js&logoColor=white)](https://www.chartjs.org/)

</div>

---

## 📌 Overview

**FloriCare** is a client-side AI tool that helps gardeners, farmers, and nursery owners diagnose plant and flower health using 14 essential environmental and growth parameters — soil pH, moisture, light exposure, fertilizer usage, leaf color, wilting status, insect visibility, and more.

At its core is a **Support Vector Machine (SVM)** model that classifies plant condition by finding the optimal decision boundary between **Healthy**, **Stressed**, and **High Risk** states — even when multiple interacting factors are at play.

Everything runs **fully offline in the browser** — no server, no backend, no data leaving the device.

> *Plant health depends on many factors working together. SVM was built for exactly this kind of multivariate classification problem.*

---

## ✨ Features

- 🩺 **Instant health diagnosis** — Healthy / Stressed / High Risk classification from 14 input parameters
- 🌱 **Growth & risk prediction** — alongside health state, the system also predicts growth behavior
- 💡 **Actionable recommendations** — watering adjustments, pest control tips, nutrient guidance, sunlight correction
- 📊 **Visual analytics dashboard** — pie chart of factor contributions + line chart comparing inputs vs. ideal ranges
- 🔍 **Species consistency check** — flags inconsistencies between entered species and observed traits
- 👨‍🌾 **Expert consultation directory** — connect with plant pathologists, soil specialists & pest management advisors
- 🔒 **100% client-side & private** — works offline, no data ever leaves the user's device
- ⚡ **Fast & lightweight** — no installation, runs in any modern browser

---

## 🧠 Why SVM?

Plant health isn't determined by a single factor — it emerges from the interaction of soil chemistry, moisture, light, pests, and more. SVM was chosen because it:

- Maps inputs into higher-dimensional space to find the **optimal separating hyperplane** between health classes
- Handles **non-linear relationships** well via kernel functions
- Has strong **regularization**, reducing overfitting on smaller datasets
- Delivers **consistent, stable classification** even with multiple interacting variables

---

## 🏗 System Architecture

```
        ┌─────────────────────────┐
        │   User Input (14 params) │
        │ Soil pH, Moisture, Light, │
        │ Leaf Color, Pests, etc.  │
        └────────────┬─────────────┘
                      ▼
        ┌─────────────────────────┐
        │   Data Preprocessing     │
        │ Cleaning · Normalization │
        │   Numerical Conversion   │
        └────────────┬─────────────┘
                      ▼
        ┌─────────────────────────┐
        │     SVM Classification   │
        │ Healthy / Stressed /     │
        │      High Risk           │
        └────────────┬─────────────┘
                      ▼
        ┌─────────────────────────┐
        │  Results + Recommendations│
        │   + Visual Analytics      │
        └─────────────────────────┘
```

---

## 📋 Input Parameters

The diagnosis form collects **14 key parameters**, including:

| Category | Examples |
|---|---|
| 🌍 Soil & Environment | Soil pH, Moisture level, Light exposure |
| 🌿 Plant Condition | Leaf color, Wilting status, Height |
| 🐛 Biological Indicators | Insect visibility, Pest signs |
| 🧪 Care Practices | Fertilizer usage |
| 🌸 Identity | Plant species |

---

## 🖥️ How It Works

1. **Enter plant details** — fill in the 14-parameter diagnosis form
2. **Client-side preprocessing** — inputs are cleaned, normalized & converted to numerical format in-browser
3. **SVM classification** — model determines health state, growth type & risk level
4. **View full diagnosis** — health state card, growth prediction, risk assessment & species consistency check
5. **Explore analytics** — pie chart of factor contributions + line chart vs. ideal ranges
6. **Consult an expert** — reach out to agriculture officers if risk level is medium/high

---

## 📷 Result Previews

| Screen | Description |
|---|---|
| 🏠 Home Page | Introduces the AI-powered diagnosis tool with a "Start Diagnosis" entry point |
| 📝 Input Form | 14-parameter flower diagnosis form |
| 📊 Prediction Result | Health state, growth type, risk level + recommendations |
| 🧾 Full Diagnosis Panel | Health/growth/risk cards + species consistency check |
| 📈 Analytics Dashboard | Pie chart of factor contribution + ideal-vs-actual line chart |
| 👨‍🌾 Expert Consultation | Directory of agriculture officers & specialists |

> *Add actual screenshots to a `screenshots/` folder and embed them here.*

---

## 🚀 Future Enhancements

- [ ] 📸 Automated plant image classification (CNN-based)
- [ ] 📡 IoT sensor integration for real-time soil/moisture data
- [ ] 🌐 Multilingual support for wider accessibility
- [ ] 📱 Mobile app version
- [ ] 🧬 Expanded dataset for improved classification accuracy

---

## 🛠 Tech Stack

```
Frontend      → HTML · CSS · JavaScript
ML Algorithm  → Support Vector Machine (SVM)
Visualization → Chart.js
Deployment    → Fully client-side, browser-based
```

## 📚 References

Built on foundational SVM research (Cortes & Vapnik, 1995) and applied ML-in-agriculture literature. Full citation list available in the project report.

---

## 🙏 Acknowledgment

This project was developed as an **AIML Laboratory Open-Ended Experiment** at **Poojya Doddappa Appa College of Engineering, Kalaburagi – 585102**, under the guidance of **Prof. Pallavi Patil**, Department of Computer Science and Engineering.

---

## 👩‍💻 Author

**Vaishnavi Mailwar**
Final Year, B.E. — Computer Science & Engineering
Poojya Doddappa Appa College of Engineering, Kalaburagi (VTU)

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=flat&logo=github&logoColor=white)](https://github.com/vaishnavimailwar)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/vaishnavi-mailwar-333862331)

---
