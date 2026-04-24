# Day 8 – Student Performance Analysis System

##  Overview

This project simulates a student performance analysis system using Python.
It generates student data, classifies performance levels, computes statistics, and provides overall academic insights.

---

##  Features

* Random student data generation
* Performance classification
* Performance Index calculation
* Statistical analysis (mean, median, std deviation)
* Correlation analysis
* Final academic system insight

---

##  How It Works

1. Generate `n` student records

2. Assign:

   * Marks
   * Attendance
   * Assignment scores

3. Classify students:

   * **At Risk** → Marks < 40 OR Attendance < 50
   * **Average** → Marks 40–70
   * **Good** → Marks 71–90
   * **Top Performer** → Marks > 90 AND Attendance > 80

4. Compute Performance Index:

   ```
   (Marks × 0.6 + Assignment × 0.4) × log(Attendance + 1)
   ```

5. Perform analysis:

   * Mean
   * Median
   * Standard Deviation
   * Correlation

6. Generate final insight:

   * Stable Academic System
   * Moderate Performance
   * Critical Attention Required

---

# Output

* Student DataFrame
* Classification Results
* Statistical Summary
* Performance Index
* Final Insight

---

##  Tech Stack

* Python 3
* NumPy
* Pandas
* Math
* Random

---

##  Notes

* Output changes every run due to random data generation
* Demonstrates data analysis and classification logic
