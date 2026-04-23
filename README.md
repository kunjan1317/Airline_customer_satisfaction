# ✈️ Airline Customer Satisfaction Prediction

## 📌 Overview

This project focuses on predicting airline passenger satisfaction using machine learning. The goal is to classify whether a customer is **satisfied** or **neutral/dissatisfied** based on various service-related features.

Understanding customer satisfaction helps airlines improve service quality and enhance customer experience.

---

## 📊 Dataset

The dataset includes features such as:

id : Unique id number to each passenger.

Gender: Gender of the passengers (Female, Male)

Customer Type: The customer type (Loyal customer, disloyal customer)

Age: The actual age of the passengers

Type of Travel: Purpose of the flight of the passengers (Personal Travel, Business Travel)

Class: Travel class in the plane of the passengers (Business, Eco, Eco Plus)

Flight distance: The flight distance of this journey

Inflight wifi service: Satisfaction level of the inflight wifi service (0:Not Applicable;1-5)

Departure/Arrival time convenient: Satisfaction level of Departure/Arrival time convenient

Ease of Online booking: Satisfaction level of online booking

Gate location: Satisfaction level of Gate location

Food and drink: Satisfaction level of Food and drink

Online boarding: Satisfaction level of online boarding

Seat comfort: Satisfaction level of Seat comfort

Inflight entertainment: Satisfaction level of inflight entertainment

On-board service: Satisfaction level of On-board service

Leg room service: Satisfaction level of Leg room service

Baggage handling: Satisfaction level of baggage handling

Check-in service: Satisfaction level of Check-in service

Inflight service: Satisfaction level of inflight service

Cleanliness: Satisfaction level of Cleanliness

Departure Delay in Minutes: Minutes delayed when departure

Arrival Delay in Minutes: Minutes delayed when Arrival


Target variable:

Satisfaction: Airline satisfaction level(Satisfaction, neutral or dissatisfaction)

---

## ⚙️ Project Workflow

1. Data Cleaning & Preprocessing
2. Exploratory Data Analysis (EDA)
3. Feature Encoding & Scaling
4. Model Training (Decision Tree)
5. Model Evaluation using:

   * Accuracy
   * Precision
   * Recall
   * F1-score

---

## 🤖 Model Performance

Example results:

* Accuracy: **93%**
* Precision: **0.91**
* Recall: **0.91**
* F1-score: **0.91**

These metrics indicate a well-balanced model with strong predictive performance.

---

## 📈 Key Concepts

* **Precision:** How many predicted satisfied customers were actually satisfied
* **Recall:** How many actual satisfied customers were correctly identified
* **F1-score:** Balance between precision and recall

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib / Seaborn

---

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/your-username/airline-customer-satisfaction.git

# Navigate to project folder
cd airline-customer-satisfaction

# Install dependencies
pip install -r requirements.txt

# Run the project
python main.py
```

---

## 📌 Future Improvements

* Hyperparameter tuning
* Try advanced models (XGBoost, LightGBM)
* Deploy model using Flask or Streamlit
* Add real-time prediction interface

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork the repo and submit a pull request.

---



---
