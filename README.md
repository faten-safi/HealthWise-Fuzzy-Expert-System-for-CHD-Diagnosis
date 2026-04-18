# 🧠 HealthWise: Fuzzy Expert System for CHD Diagnosis

## 📌 Overview
HealthWise is a **Fuzzy Logic-based Expert System** designed to diagnose the risk level of **Coronary Heart Disease (CHD)** using key medical indicators:

- Blood Pressure (BP)
- Cholesterol Level
- Heart Rate (HR)

The system applies fuzzy logic techniques (Mamdani & Sugeno) to simulate human-like decision making under uncertainty.

---

## ⚙️ Features

- Fuzzification of medical inputs (BP, Cholesterol, HR)
- Rule-based inference system (9 fuzzy rules)
- Two defuzzification methods:
  - Mamdani (Centroid of Gravity)
  - Sugeno Method
- Linguistic hedges:
  - Very
  - Somewhat
  - Indeed
- Diagnosis classification:
  - Healthy
  - Middle
  - Sick
- Visualization:
  - Membership functions plots
  - Aggregated output graph
  - 3D surface analysis

---

## 🧪 Example Inputs

```python
patients = [
    (105, 160, 55),
    (120, 195, 65),
    (165, 186, 95),
]
``` 
---

## 📊 Output Example

| Patient | BP  | Chol | HR | COG  | Sugeno | Diagnosis |
|--------|-----|------|----|------|--------|----------|
| P1     | 105 | 160  | 55 | ...  | ...    | Healthy  |
| P2     | 120 | 195  | 65 | ...  | ...    | Middle   |
| P3     | 165 | 186  | 95 | ...  | ...    | Sick     |

## 🧠 Fuzzy Logic Components

### Membership Functions
- Triangular (trimf)
- Trapezoidal (trapmf)

### Input Variables
- Blood Pressure → Low / Medium / High  
- Cholesterol → Low / High  
- Heart Rate → Slow / Moderate / Fast  

### Output Variable
- CHD Level → Healthy / Middle / Sick  

---

## 📐 Methods Used

- Mamdani Inference System  
- Sugeno Inference System  
- Centroid Defuzzification (COG)  
- Rule-based Decision System  

---

## 📈 Visualization

The system generates:

- Membership function graphs  
- Aggregated fuzzy output  
- 3D surface plot (BP vs Cholesterol vs CHD level)  

---
## 🎯 Results

- Accurate classification of CHD levels  
- Demonstrates effectiveness of fuzzy logic in medical decision systems  
- Supports multiple inference techniques  

---

## 👩‍💻 Author

- Faten Safi 
- Data Science And AI Student
