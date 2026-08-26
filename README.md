# f1-telemetry-analysis-research_and_development

# Brackley Engineering Logs: Abu Dhabi 2021 Telemetry Debrief

[![Python](https://img.shields.io/badge/Python-3.8%2B-00A19B?style=flat&logo=python)](https://www.python.org/)
[![Data](https://img.shields.io/badge/Source-FastF1_API-EF3333?style=flat&logo=formula1)](https://github.com/theOehrly/Fast-F1)
[![Platform](https://img.shields.io/badge/Environment-Google_Colab-F9AB00?style=flat&logo=googlecolab)](https://colab.research.google.com/)

---

### **Executive Summary**

This data repository contains comparative engineering evaluations of the 2021 World Championship final, isolating key performance indicators (KPIs) between **Lewis Hamilton (Mercedes W12)** and **Max Verstappen (Red Bull RB16B)**.

The analysis is based on high-frequency CAN bus telemetry acquired via the `FastF1` API, processed in Google Colab.

---

### **Engineering Visualization 1: Q3 Qualifying Pole Lap Delta**

Comparative multi-channel telemetry isolating speed traces, throttle modulation, braking initiation points, and the cumulative time delta (millisecond precision).

![Qualifying Telemetry](./abu_dhabi_2021_qualifying_telemetry.png)

* **Telemetry Analysis Note:** The Q3 delta trace evaluates Sectors 1, 2, and 3. Cross-reference this plot with micro-sector timing loop validation (see the `mercedes_f1_telemetry.ipynb` notebook) to verify interpolated data precision.

---

### **Engineering Visualization 2: 58-Lap Race Position Tracker**

Full-distance race trace visualizing position dynamics, pit-stop deltas, and safety-car neutralizations.

![Race Position Tracker](./abu_dhabi_2021_position_tracker.png)

---

### **How to Use This Analysis**

The logic and full execution script are documented within the primary Jupyter Notebook.

```text
├── mercedes_f1_telemetry.ipynb  # Brackley_Control_Engine processing notebook
├── abu_dhabi_2021_qualifying_telemetry.png
├── abu_dhabi_2021_position_tracker.png
└── README.md
