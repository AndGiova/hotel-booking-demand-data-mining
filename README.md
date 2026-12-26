# 🏨 Hotel Booking Demand — Data Mining Project

This repository contains the complete Data Mining project analyzing the **Hotel Booking Demand** dataset, developed for the **Universidad Politécnica de Madrid**.

The project follows a structured analytical workflow, moving from **descriptive and diagnostic analysis** to **clustering**, **predictive modeling** (regression and classification), and **prescriptive recommendations**, to investigate booking cancellation dynamics and Average Daily Rate (ADR) drivers.

---

## 📁 Repository Contents

| File | Description |
| :--- | :--- |
| **`FINAL_REPORT.pdf`** | Complete 64-page technical report documenting business understanding, data exploration, statistical validation, clustering, predictive model comparisons, and prescriptive business strategies. |
| **`Stream1.str`** | Full **IBM SPSS Modeler** stream containing all data preparation, visualization, statistical analysis, clustering, predictive modeling, and ensemble nodes used in the project. |
| **`hotel_bookings.csv`** | The source dataset (119,390 booking records from a Resort Hotel and a City Hotel in Portugal, 32 attributes). |

---

## ⚠️ Prerequisites & How to Run

To open, inspect, and execute **`Stream1.str`**, you **must have IBM SPSS Modeler installed** on your machine. Standard Python/R environments or text editors cannot natively run `.str` stream files.

### Execution Steps:
1. Clone or download this repository to your local machine.
2. Open **IBM SPSS Modeler**.
3. Go to **File > Open Stream...** and select `Stream1.str`.
4. Locate the **Source node** (`hotel_bookings.csv`) at the beginning of the stream, double-click it, and update the file path to point to where you saved `hotel_bookings.csv` on your computer.
5. Run the desired branches or terminal nodes to reproduce the analyses, charts, and model nuggets.

---

## 📊 Dataset Overview

* **Source:** Kaggle — *Hotel Booking Demand*
* **Scope:** 119,390 bookings (79,330 City Hotel | 40,060 Resort Hotel) covering arrivals between July 2015 and August 2017.
* **Key Variables:** `is_canceled` (target for cancellation), `adr` (Average Daily Rate, continuous target), `high_adr` (derived binary target for ADR > 130), `lead_time`, `market_segment`, `distribution_channel`, `customer_type`, `previous_cancellations`, `total_of_special_requests`, and room type attributes.

---

## 🔬 Methodology & Key Results

### 1. Descriptive & Diagnostic Analysis
* Explored categorical and continuous distributions after outlier filtering via the IBM SPSS Modeler **Audit node**.
* Validated relationships using **Chi-Square ($\chi^2$)** tests and **one-way ANOVA**, confirming statistically significant associations ($p < 0.001$) between booking cancellations and hotel type, customer profile, distribution channel, arrival month, and prior cancellation history.

### 2. Customer & Booking Segmentation (Clustering)
* Since no unique customer ID is available for traditional RFM analysis, **K-Means clustering** (17 normalized inputs, **5 clusters**) was applied via the Auto Clustering node, identifying profiles such as *Budget City Transients-Party*, *Standard Online City Bookers*, *Planned Resort Weekend Travelers*, *High-Value Summer Bookers*, and *Last-Minute Group Bookings*.

### 3. ADR Prediction
* **Linear Regression (Forward Selection):** Predicted continuous `adr` explaining **91.9% of variance** ($R^2 = 0.919$, Test MAE = 22.90).
* **Logistic Regression (Stepwise):** Classified `high_adr` (> 130) using oversampling on the training set only, achieving **77.58% test accuracy** and **0.874 test AUC**.

### 4. Booking Cancellation Prediction (`is_canceled`)
Multiple families of classifiers were trained and compared:
* **Decision Trees:** CHAID, QUEST, CRT, and **C5.0** (best single tree: **79.99% test accuracy**, **0.843 test AUC**).
* **Neural Networks:** Standard, Bagged, and Boosted **MLP** and **RBFN** (**Bagged MLP** achieved **78.98% test accuracy** and **0.850 test AUC**).
* **Instance-Based:** K-Nearest Neighbors ($k=4$, 80.8% training accuracy).
* **Tree Ensembles:** Random Trees and **Random Forest** (**83.95% test accuracy**, **0.908 test AUC**).
* **Ensembles:** **Auto Node** (confidence-weighted voting: **79.79% test accuracy**, **0.867 test AUC**) and **Stacking** (meta-learner C5.0: **79.92% test accuracy**, **0.848 test AUC**).

### 5. Prescriptive Actions
Translated analytical insights into actionable managerial strategies covering dynamic pricing by seasonality/segment, targeted deposit and reminder policies for high-risk bookings (long lead time, prior cancellations, transient profile), and selective room allocation balancing ADR with cancellation risk.

---

## 👤 Author

**Andrea Giovanelli**  
*Universidad Politécnica de Madrid*
