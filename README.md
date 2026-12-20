# IKEA Produkt- & Preisanalyse: EDA, Hypothesentests & ML-Preisprognose
# IKEA Product & Price Analysis: EDA, Statistical Hypothesis Testing & ML Price Prediction

*[Deutsche Version](#deutsche-version) | [English Version](#english-version)*

---

## Deutsche Version

### Projektübersicht
Dieses End-to-End-Data-Analytics-Projekt untersucht den IKEA-Möbelkatalog (über 2.900 bereinigte Produktdatensätze), um zentrale Preistreiber zu identifizieren, geschäftliche Hypothesen statistisch zu validieren und eine leckagefreie Machine-Learning-Pipeline zur Preisprognose zu entwickeln.

### Tech-Stack
* **Datenverarbeitung & Feature Engineering:** Python, Pandas, NumPy, Requests
* **Visualisierung (EDA):** Matplotlib, Seaborn
* **Statistik & Hypothesentests:** SciPy (Welch-t-Test, Mann-Whitney-U-Test), Statsmodels, Bootstrap-Resampling
* **Machine Learning:** Scikit-Learn (Target Median Encoding, Ridge Regression, Random Forest, Gradient Boosting, GridSearchCV, 5-Fold Cross-Validation)

### Zentrale Arbeitsschritte & Methodik
1. **Datenbereinigung & Feature Engineering:**
   * Entfernung von Duplikaten und nicht-informativen Spalten.
   * Bereinigung der historischen Preisspalte (`old_price`) inkl. Währungs- und Verpackungsangaben sowie Erstellung eines Rabatt-Indikators (`has_discount`).
   * Tiefenbereinigung der Designer-Namen (`designer_clean`) durch Herausfiltern von Artikelnummern und Textbeschreibungen sowie Log-Transformation der Preise (`price_ln`).
2. **Explorative Datenanalyse (EDA):**
   * Analyse der Preisverteilungen, Sortimentsanteile nach Kategorien, Medianpreise nach Designern, Farboptionen (`other_colors`), Online-Verfügbarkeit (`sellable_online`) sowie Vergleich zwischen Alt- und Neupreisen.
3. **Statistische Hypothesentests:**
   * Untersuchung von Preisunterschieden zwischen Online- und Offline-Produkten mittels Welch-t-Test, Mann-Whitney-U-Test und Bootstrap-Resampling (Visualisierung der Stichprobenverteilungen beider Gruppen entlang der X-Achse).
4. **Machine Learning & Modellvalidierung:**
   * **Data-Leakage-Prävention:** Anwendung von *Target Median Encoding* für kategoriale Merkmale (`category`, `designer_clean`, `name`) strikt nach dem `train_test_split`.
   * **Modellvergleich & Tuning:** Evaluierung von *Ridge Regression*, *Random Forest* und *Gradient Boosting* anhand von $R^2$, RMSE und MSE sowie Hyperparameter-Optimierung mit `GridSearchCV`.
   * **Stabilität & Interpretierbarkeit:** 5-Fold Cross-Validation auf den Trainingsdaten ($\text{Mean CV } R^2 = 0,840 \pm 0,033$, $\text{Test } R^2 = 0,807$) und Feature-Importance-Analyse (Produktmaße wie Breite, Höhe und Tiefe als stärkste Preistreiber).

### Repository-Struktur
* `Project_Python_HolyshevaKarina.ipynb` – Vollständiges Jupyter Notebook inklusive Code, Visualisierungen und Analyseergebnissen.
* `README.md` – Projektdokumentation (DE / EN).

---

## English Version

### Project Overview
This end-to-end data analytics project explores the IKEA furniture catalog dataset (2,900+ cleaned product records) to uncover pricing patterns, validate business hypotheses using statistical inference, and build a leakage-free Machine Learning pipeline for product price prediction.

### Tech Stack
* **Data Wrangling & Feature Engineering:** Python, Pandas, NumPy, Requests
* **Data Visualization (EDA):** Matplotlib, Seaborn
* **Statistical Testing:** SciPy (Welch's t-test, Mann-Whitney U test), Statsmodels, Bootstrap Resampling
* **Machine Learning:** Scikit-Learn (Target Median Encoding, Ridge Regression, Random Forest, Gradient Boosting, GridSearchCV, 5-Fold Cross-Validation)

### Key Workflow & Methodology
1. **Data Cleaning & Feature Engineering:**
   * Removed duplicate items and non-informative technical columns.
   * Cleaned `old_price` strings (currency prefixes, commas, pack suffixes) into numeric values and engineered a discount indicator (`has_discount`).
   * Performed deep cleaning on `designer` names (`designer_clean`) to eliminate noisy article codes/descriptions and applied a natural log transformation (`price_ln`) to address price skewness.
2. **Exploratory Data Analysis (EDA):**
   * Visualized price distributions, category counts, median prices across top designers, color availability (`other_colors`), online vs. offline availability (`sellable_online`), and discounted vs. original prices.
3. **Statistical Hypothesis Testing:**
   * Validated pricing differences between online and offline items using Welch's t-test, the Mann-Whitney U test, and a Bootstrap resampling test comparing both group distributions along the X-axis.
4. **Machine Learning & Validation:**
   * **Leakage-Free Preprocessing:** Computed *Target Median Encoding* for high-cardinality categorical features (`category`, `designer_clean`, `name`) strictly on the training split.
   * **Model Comparison & Tuning:** Benchmarked *Ridge Regression*, *Random Forest*, and *Gradient Boosting* using $R^2$, RMSE, and MSE, followed by hyperparameter tuning via `GridSearchCV`.
   * **Stability & Feature Importance:** Verified generalization via 5-fold cross-validation on the training set ($\text{Mean CV } R^2 = 0.840 \pm 0.033$, $\text{Test } R^2 = 0.807$) and identified physical dimensions (`width`, `height`, `depth`) as the primary price drivers.

### Repository Structure
* `Project_Python_HolyshevaKarina.ipynb` – Complete Jupyter Notebook with code, visualizations, and analytical conclusions.
* `README.md` – Project documentation (DE / EN).

