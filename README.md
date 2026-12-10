<h1 align="center">Lakshay Sarda</h1>

<p align="center">
  <b>B.Tech, Biotechnology</b> &nbsp;|&nbsp; National Institute of Technology Warangal
  <br>
  Machine Learning &nbsp;&middot;&nbsp; Data Structures and Algorithms
</p>

---

## About

Third-year undergraduate at NIT Warangal, building skills in machine learning and data structures and algorithms in preparation for placements. I have solved 300+ DSA problems across LeetCode and GeeksforGeeks.

Coming from a biotechnology background, I bring an experimental mindset to data work: controlled comparisons, reproducibility, and honest reporting of what a result does and does not show.

I am seeking internship and placement opportunities in data science, machine learning and software engineering.

---

## Featured Project: Logistics Delivery Prediction (v1 → v2)

### v2: Delivery Time and Late-Risk Predictor

**[Code](https://github.com/lakshaysarda/logistics-predictive-optimization)** &nbsp;|&nbsp; **[Live Demo](https://logistics-predictive-optimization-9bew3dlekt2phjdmumrfg6.streamlit.app/)**

An end-to-end machine learning pipeline that predicts shipment delivery time and the probability of a late delivery using only information available at dispatch, then recommends actions based on what is driving the risk.

| | |
|---|---|
| **Approach** | Five regression models compared with 5-fold cross-validation inside a leakage-safe scikit-learn Pipeline |
| **Result** | Gradient Boosting: 14.3 minutes test MAE (R-squared 0.96) on 10,000 synthetic shipments |
| **Leakage analysis** | Post-trip features made the error look about 27% lower but are unavailable at dispatch, so they were excluded |
| **Risk model** | On held-out data, the high-risk tier was late 73% of the time, against 17% overall |
| **Engineering** | Streamlit application, 16 unit tests, GitHub Actions continuous integration |

### v1: The Baseline

**[Code](https://github.com/lakshaysarda/logistics-predictive-optimization-v1)**

The first version predicted delivery time on 1,200 synthetic shipments, comparing Linear Regression, Decision Tree and Random Forest, with high-risk route flagging and recommendations. Its limitations (post-trip features and model selection on the test set) shaped the v2 rebuild.

*Both versions use synthetic data. They demonstrate the method and do not claim real-world accuracy.*

---

## Currently Studying: House Price Prediction Pipeline

**[My copy](https://github.com/lakshaysarda/Prices_Predictor_System)** &nbsp;|&nbsp; **[Original repository](https://github.com/AdilShamim8/Prices_Predictor_System)**

An open-source MLOps pipeline for house price prediction on the Ames Housing dataset, using Linear Regression, ZenML, MLflow and Streamlit. I am studying its design patterns, experiment tracking and model serving. The project is not my own work.

---

## Technical Skills

| | |
|---|---|
| **Languages** | Python, C++, SQL |
| **Machine Learning** | scikit-learn, NumPy, pandas, Matplotlib, Seaborn |
| **Tools** | Git, GitHub Actions, Streamlit, pytest, Kaggle |

---

## Current Focus

- Machine learning fundamentals: regression, tree-based models, gradient boosting, cross-validation
- Data structures and algorithms practice
- Validating the delivery model on a real-world dataset

---

## Contact

**LinkedIn:** [linkedin.com/in/lakshaysarda](https://www.linkedin.com/in/lakshaysarda/) &nbsp;|&nbsp; **Email:** [lakshaysarda@gmail.com](mailto:lakshaysarda@gmail.com)
