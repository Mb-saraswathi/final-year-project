📱 Mobile Price Range Classification

A Machine Learning project that predicts the price range of a mobile phone based on its hardware and technical specifications. This model helps classify smartphones into different price categories using supervised learning algorithms.

🚀 Features
Predicts mobile phone price range (Low, Medium, High, Premium)
Data preprocessing and feature engineering
Exploratory Data Analysis (EDA)
Model training and evaluation
Performance comparison of multiple ML algorithms
Easy-to-use prediction script
🛠️ Tech Stack
Python
Pandas
NumPy
Scikit-learn
Matplotlib
Seaborn
Jupyter Notebook
📂 Project Structure
Mobile-Price-Range-Classification/
│── dataset/
│   └── mobile_price.csv
│── notebooks/
│   └── Mobile_Price_Classification.ipynb
│── models/
│   └── trained_model.pkl
│── app.py
│── requirements.txt
│── README.md
📊 Dataset

The dataset contains various smartphone specifications such as:

Battery Power
RAM
Internal Memory
Mobile Weight
Screen Height & Width
Camera Resolution
Processor Cores
Clock Speed
Bluetooth
Wi-Fi
3G / 4G Support
Touch Screen
Dual SIM
And more...

Target Variable:

0 → Low Cost
1 → Medium Cost
2 → High Cost
3 → Very High Cost
🤖 Machine Learning Workflow
Data Collection
Data Preprocessing
Exploratory Data Analysis (EDA)
Feature Selection
Model Training
Model Evaluation
Price Range Prediction
📈 Algorithms Used
Logistic Regression
Decision Tree Classifier
Random Forest Classifier
K-Nearest Neighbors (KNN)
Support Vector Machine (SVM)
📊 Evaluation Metrics
Accuracy
Precision
Recall
F1-Score
Confusion Matrix
⚙️ Installation
git clone https://github.com/yourusername/mobile-price-range-classification.git

cd mobile-price-range-classification

pip install -r requirements.txt
▶️ Run the Project
python app.py

Or open the Jupyter Notebook:

jupyter notebook
📌 Results

The trained model successfully classifies mobile phones into their respective price ranges with high accuracy. Performance was evaluated using standard classification metrics to ensure reliable predictions.

🔮 Future Enhancements
Build a Streamlit web application
Deploy using Render or Vercel
Hyperparameter tuning
Deep Learning implementation
API integration with Flask/FastAPI
🤝 Contributing

Contributions are welcome! Feel free to fork the repository, create a new branch, and submit a pull request.

📄 License

This project is licensed under the MIT License.
