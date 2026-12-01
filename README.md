🏠 House Price Prediction Using Machine Learning

📌 Project Overview

House Price Prediction is a Machine Learning project that predicts the price of a house based on different property features.

This project uses Multiple Linear Regression to estimate house prices based on input features such as bedrooms, bathrooms, living area, lot size, floors, waterfront, view, condition, construction year, renovation year, city, and date information.

A user-friendly web application is developed using Flask and HTML, where users can enter house details and get the predicted house price.

🎯 Project Objectives

* Predict house prices using Machine Learning.
* Understand the relationship between house features and property prices.
* Build a Multiple Linear Regression model.
* Develop a web application using Flask.
* Provide real-time house price predictions based on user inputs.

🛠️ Technologies Used

* Programming Language: Python
* Machine Learning: Scikit-learn
* Algorithm: Multiple Linear Regression
* Libraries: NumPy, Pandas
* Web Framework: Flask
* Frontend: HTML, CSS, Bootstrap
* Model Serialization: Pickle
* IDE: Jupyter Notebook / VS Code

📊 Input Features

The model uses the following 15 input features:

Feature	Description
bedrooms	Number of bedrooms
bathrooms	Number of bathrooms
sqft_living	Living area in square feet
sqft_lot	Total lot area in square feet
floors	Number of floors
waterfront	Whether the property has a waterfront
view	Property view rating
condition	Overall condition of the house
sqft_above	Square footage above ground
sqft_basement	Basement area in square feet
yr_built	Year the house was built
yr_renovated	Year the house was renovated
city	Encoded city value
day	Day of the sale
month	Month of the sale

⚙️ Machine Learning Algorithm

Multiple Linear Regression

Multiple Linear Regression is a supervised Machine Learning algorithm used to predict a continuous numerical value based on multiple independent variables.

In this project:

* Independent variables: 15 house features.
* Dependent variable: House price.
* Model: Multiple Linear Regression.

The trained model is saved as MLR.pkl using Pickle and loaded into the Flask application for prediction.

📂 Project Structure

House-price-prediction/
│
├── templates/
│   └── index.html
│
├── MLR.pkl
│
├── app.py
│
├── requirements.txt
│
├── Procfile
│
└── README.md

🚀 Installation and Execution

Step 1: Clone the Repository

git clone https://github.com/vallevisweswararao/House-price-prediction.git

Step 2: Navigate to the Project Folder

cd House-price-prediction

Step 3: Install Required Libraries

pip install -r requirements.txt

Step 4: Run the Flask Application

python app.py

Step 5: Open in Browser

Open the following address in your browser:

 https://house-price-prediction-p2vk.onrender.com

Step 6: Predict House Price

1. Open the House Price Prediction web application.
2. Enter all 15 house property details.
3. Click on the Predict House Price button.
4. The application displays the predicted house price.

🔍 Project Workflow

       Dataset
          |
          |
    Data Preprocessing
          |
          |
   Feature Selection
          |
          |
  Multiple Linear Regression
          |
          |
     Model Training
          |
          |
    Save Model (MLR.pkl)
          |
          |
      Flask Backend
          |
          |
       HTML Form
          |
          |
    User Input Features
          |
          |
    Price Prediction
          |
          |
   Display Predicted Price

💡 Key Features

* Predicts house prices using 15 input features.
* Uses Multiple Linear Regression.
* Pre-trained Machine Learning model.
* Interactive and user-friendly web interface.
* Flask-based prediction system.
* Displays predicted house prices instantly.

📈 Expected Output

The application accepts house details from the user and displays an estimated house price based on the trained Machine Learning model.

🔮 Future Improvements

* Improve prediction accuracy through model optimization.
* Add more Machine Learning algorithms for comparison.
* Improve the user interface and visualization.
* Deploy the application on a cloud platform.
* Add interactive charts and property analysis.

👨‍💻 Author

Visweswararao

Machine Learning | Data Science | Python

GitHub: vallevisweswararao

⭐ Support

If you find this project useful, please give it a star ⭐ on GitHub!

⸻

Developed using Python, Machine Learning, Flask and HTML.
