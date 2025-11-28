# Stock Market Prediction Using Deep Learning (LSTM)

This project builds a Deep Learning–based forecasting model to predict future stock prices using historical market data.  
A Long Short-Term Memory (LSTM) neural network is developed to learn temporal patterns and generate predictions for **opening, closing, and high prices** of selected companies.

---

## 🚀 Objective
To design an intelligent model that helps investors and analysts minimize risk by predicting future stock prices with improved accuracy.  
The project validates performance using RMSE and visual comparisons between actual and predicted values.

---

## 📌 Introduction
Stock markets are highly volatile and influenced by numerous macro-economic and micro-economic factors such as:
- news & events  
- political climate  
- company performance  
- investor sentiment  

Predicting stock prices is challenging due to their non-linear and dynamic nature.  
Deep learning models — particularly **LSTM networks** — are highly effective for time-series forecasting because they capture long-term dependencies in sequential data.

---

## 📚 Literature Survey (Brief Summary)
- Data-driven deep learning approaches (CNN + NALU + LSTM) improve price forecasting accuracy.  
- Sentiment-based and machine-learning models (Lasso, Ridge, Ensemble LSTMs) are widely used in financial prediction.  
- Preprocessing techniques, feature extraction, and event-driven weighting mechanisms significantly influence model performance.  
- Evaluation typically involves ROC-AUC, RMSE, and comparison with baseline models.

---

## 🛠️ Implementation Workflow
### **Step 1: Raw Dataset Collection**
Historical stock price data fetched from online sources.

### **Step 2: Data Preprocessing**
- Handling missing values  
- Data normalization  
- Discretization  
- Cleaning & integration  
- Splitting into training and testing sets  

### **Step 3: Feature Selection**
Creating a filtered DataFrame including:
- Opening price  
- Closing price  
- High price  

### **Step 4: LSTM Model Architecture**
- Sequential input layer  
- **3 stacked LSTM layers**  
- Dense layers with appropriate activation functions  
- Final dense layer with linear activation for output  

### **Step 5: Model Training**
Training on historical data to learn sequential patterns.

### **Step 6: Testing & Evaluation**
- RMSE calculation  
- Updating test dataset with same preprocessing  
- Predicting stock values  

### **Step 7: Visualization**
- Actual vs. Predicted curves  
- Keras visualization APIs  
- Plot comparisons for opening, closing, and high prices  

---

## 📊 Results
The model successfully predicts:
- **Closing price**
- **Opening price**
- **High price**

Visual charts show close alignment between actual and predicted values, demonstrating the LSTM model’s effectiveness for short-term forecasting.

---

## 🧾 Conclusion
Deep learning models such as LSTM can capture complex stock price patterns better than traditional ML methods.  
Although raw datasets contain limited features, engineered variables and LSTM’s sequence-learning capabilities help improve prediction accuracy.  
However, external factors (sentiment, macro-economic indicators, global events) must be included for further improvements.

---

## 🔮 Future Scope
- Integrating sentiment analysis from news and social media  
- Using advanced models like GRU, Transformer, or Temporal Fusion Transformers  
- Building a real-time prediction dashboard  
- Including global & national events for more robust forecasting  
- Expanding feature engineering for higher accuracy  

---

## 🧰 Technologies Used
- Python  
- Pandas  
- NumPy  
- Scikit-Learn  
- TensorFlow / Keras  
- Matplotlib / Seaborn  

---

## 📁 Repository Structure
📂 Stock Market Prediction

│

├── Stock Market Prediction.ipynb # Main code (LSTM implementation)

├── README.md


---

## 👨‍💻 Author
**Rohith Chakinarapu**  


