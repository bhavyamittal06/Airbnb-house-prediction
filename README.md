This project predicts Airbnb house prices using machine learning models based on historical listings, reviews, and calendar data.
 Project Overview
The aim of this project is to:
Explore Airbnb datasets (listings, reviews, calendar).
Clean and preprocess data.
Train regression models to predict property prices.
Evaluate model performance with error metrics.
 Dataset
The dataset contains three files:
listings.csv → Information about Airbnb listings (location, property type, rooms, etc.)
calendar.csv → Availability and pricing by date.
reviews.csv → Guest reviews and ratings.
(Source: Inside the archive folder from Kaggle Airbnb dataset.)
Tech Stack
Python How to Run
Clone the repository:
git clone https://github.com/your-username/Airbnb_House_Prediction.git
cd Airbnb_House_Prediction
Install dependencies:
pip install -r requirements.txt
Place dataset in Airbnb_dataset/ folder:
Airbnb_dataset/
├── listings.csv
├── calendar.csv
└── reviews.csv
Run Jupyter Notebook:
jupyter notebook
Pandas, NumPy → Data handling
Scikit-learn → ML models (Decision Tree, Random Forest, etc.)
Matplotlib / Seaborn → Data visualization
Jupyter Notebook / VS Code → Development
 Models Used
Decision Tree Regressor 
Random Forest Regressor 
(Optional: Linear Regression, XGBoost, etc.)
Metrics used:
Mean Absolute Error (MAE)
Root Mean Squared Error (RMSE)
Results
Model trained on Airbnb dataset.
Random Forest performed best with lowest MAE.
Insights: Features like room type, location, and availability have strong influence on price.
Future Work
Add Deep Learning models.
Use NLP on reviews to improve predictions.
Build a web app (Flask/Django/Streamlit) for live predictions.
Contributing
Contributions are welcome! Fork the repo, make changes, and open a PR.
License
This project is licensed under the MIT License.
