🫀 Congenital Heart Disease Detection in Early Childhood using Machine Learning
📌 Project Overview

Early detection of Congenital Heart Disease (CHD) plays a critical role in improving survival rates and enabling timely medical intervention.
This project uses Machine Learning algorithms to analyze pediatric patient data and predict the likelihood of CHD in children.
Additionally, a Flask web application is developed for user-friendly CHD risk prediction.

🎯 Objectives

Detect CHD at an early stage using machine learning.

Improve diagnostic accuracy compared to traditional methods.

Build a simple web-based tool to assist doctors and parents.

Provide a scalable solution for future healthcare applications.

🧠 Methodology
1️⃣ Data Collection & Preprocessing

Pediatric patient data collected from medical sources (Dataset/).

Missing values handled, data normalized, and categorical data encoded.

2️⃣ Exploratory Data Analysis (EDA)

Visualized feature distributions and identified patterns.

Checked correlations between medical indicators and CHD presence.

3️⃣ Model Development

Trained and evaluated multiple ML algorithms:

Logistic Regression

Decision Tree Classifier

Random Forest Classifier

Support Vector Machine (SVM)

K-Nearest Neighbors (KNN)

Gaussian Naive Bayes (GNB)

4️⃣ Model Evaluation

Used Confusion Matrix, Accuracy, Precision, Recall, and F1-Score to evaluate models.

Saved trained models (.pkl files) for deployment.

5️⃣ Web App Integration

Developed a Flask app (app.py) with HTML templates.

Users can upload patient test data and view prediction results on the web interface.

🛠️ Tech Stack

Languages: Python

Libraries: pandas, numpy, scikit-learn, matplotlib, seaborn, Flask

Tools: Jupyter Notebook, VS Code, Git, GitHub

📂 Project Structure
Congenital-Heart-Disease-Detection/
│
├── Dataset/                        
│   ├── critically ill pediatric patients.xlsx
│   └── DB1.xlsx
│
├── templates/                      
│   ├── index.html
│   └── results.html
│
├── uploads/                        
│
├── .ipynb_checkpoints/             
│
├── Congenital-checkpoint.ipynb     
├── Congential.ipynb                
├── app.py                          
├── dt1.pkl                         
├── le.pkl                          
├── sc.pkl                          
├── testing.csv                     
└── requirements.txt                

🚀 How to Run the Project
1️⃣ Clone the Repository
git clone https://github.com/your-username/Congenital-Heart-Disease-Detection.git
cd Congenital-Heart-Disease-Detection

2️⃣ Install Required Libraries
pip install -r requirements.txt

3️⃣ Run the Flask App
python app.py


The app will run on http://localhost:5000/
.
Open this URL in your browser to access the CHD prediction web interface.

📊 Results

All models were trained and evaluated.

Random Forest and SVM gave the best performance in terms of balanced accuracy and recall.

Confusion matrices helped analyze correct vs. incorrect classifications.

A functional web interface was successfully integrated for predictions.

🚀 Future Work

Add deep learning models (e.g., neural networks) for improved accuracy.

Deploy the web app on cloud platforms (Heroku, AWS, or Render).

Expand dataset with more features and patient diversity.

Add visualization dashboards for medical practitioners.

🤝 Contributors

[Your Name] – Data Preprocessing, Model Development, Flask Integration

Team Members (if any) – EDA, Testing, Documentation

📝 License

This project is licensed under the MIT License
.
