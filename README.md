# Bank Marketing Prediction using Decision Trees

## Project Overview
I used a **Decision Tree Classifier** to create a logic-based flowchart that makes predictions based on customer features such as age, job, and previous marketing contacts.

---

## Dataset Information
The dataset used is the **Bank Marketing Dataset** 
*   **Input Variables:** 20 features including `age`, `job`, `marital`, `education`, `housing`, and `loan`.
*   **Target Variable (y):** Has the client subscribed to a term deposit? (`yes`, `no`).

---

## Tools & Technologies
*   **Python**: The core language used.
*   **Pandas**: For loading the CSV and cleaning the data.
*   **Scikit-Learn**: To build, train, and test the Decision Tree.
*   **Matplotlib**: To visualize the final decision flowchart.

---

## Key Steps Taken
1.  **Data Loading**: Used `pandas` to read the semicolon-separated dataset.
2.  **Data Cleaning**: Removed unnecessary columns like `duration` to prevent "leakage."
3.  **Encoding**: Converted text data (categories) into numbers so the model could process them.
4.  **Modeling**: Built a `DecisionTreeClassifier` and limited its depth so the tree remained easy to interpret.
5.  **Visualization**: Plotted the tree to see the exact logic paths taken by the algorithm.

---

## Final Outcome
The model provides a clear visual representation of customer behavior. By following the "True/False" paths in the tree, the bank can identify which demographic segments are most likely to subscribe to their products.
