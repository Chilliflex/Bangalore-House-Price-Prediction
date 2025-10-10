# 🏠 Bangalore House Price Prediction

This data science project series walks through the **step-by-step process** of how to build a real estate price prediction website.

---

## 📌 Project Overview
We aim to predict house prices in Bangalore using various machine learning techniques. The project is divided into three main parts:

1. **Model Building**  
   - Using **sklearn** and **linear regression** on the Bangalore home prices dataset from [Kaggle](https://www.kaggle.com/).  
   - Covers data cleaning, feature engineering, dimensionality reduction, and hyperparameter tuning.
   
2. **Flask Server**  
   - A **Python Flask server** serves HTTP requests using the saved ML model.
   
3. **Frontend Website**  
   - Built with **HTML, CSS, and JavaScript**.  
   - Allows users to enter details like square footage, number of bedrooms, etc.  
   - Calls the Flask server to retrieve predicted price.

---

## 🚀 Technologies & Tools

- Python
- Numpy & Pandas → Data cleaning & preprocessing
- Matplotlib → Data visualization
- Scikit-learn (sklearn) → Model building & evaluation
- Jupyter Notebook → For experimentation
- PyCharm / VS Code → Development IDE
- Flask → Backend server
- HTML, CSS, JavaScript → Frontend UI
- Nginx → Web server

---
## Project Flow
![Project Flow](images/projectflow.png)

## 📂 Project Structure
```bash
BHP/
│── client/                # Frontend (HTML, CSS, JS)
│── model/                 # Trained ML model files
│── server/                # Flask backend (server.py)
│── bhp.pem / bhp.ppk      # Keys (if using cloud deployment)
│── README.md              # Project documentation
````

---

## ⚙️ Setup Instructions

Follow the steps below to set up and run the **Bangalore House Price Prediction** project on your local machine.

---

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/Chilliflex/Bangalore-House-Price-Prediction.git
cd Bangalore-House-Price-Prediction
````

---

## 2️⃣ Create a Virtual Environment

```bash
python -m venv venv
```

### Activate the Virtual Environment

#### On Windows:

```bash
venv\Scripts\activate
```

#### On Linux/Mac:

```bash
source venv/bin/activate
```

---

## 3️⃣ Install Dependencies

Install all required Python packages using the requirements file:

```bash
pip install -r requirements.txt
```

---

## 4️⃣ Run Flask Server (Local Development)

Start the Flask server by running:

```bash
python server/server.py
```

Once started, the backend API will be available at:

```
http://127.0.0.1:5000
```

---

## 5️⃣ Run Frontend (Without Nginx)

1. Open the following file manually in your browser:

   ```
   client/index.html
   ```

2. Enter property details (square footage, BHK, bathrooms, location).

3. The predicted price will be displayed on the same page.

---

## 6️⃣ Running with Nginx (Optional)

### Install Nginx

Download and install Nginx from:

```
https://nginx.org/download/nginx-1.29.2.zip
```

### Replace Configuration File

Replace the default file inside:

```
nginx/conf/nginx.conf
```

with the provided configuration file in this project.

### Start Nginx

```bash
nginx.exe
```

### Start Flask Server

```bash
python server/server.py
```

### Test the Deployment

Open your browser and visit:

```
http://localhost
```

You should see the “Welcome to Nginx” page initially, and the Flask app will serve at:

```
http://127.0.0.1:5000
```

---

✅ **Setup Complete!**
Your Bangalore House Price Prediction app is now ready to run locally or through Nginx.



---

## 📊 Concepts Covered

This project demonstrates many important data science concepts:

* Data loading & cleaning
* Outlier detection & removal
* Feature engineering
* Dimensionality reduction
* GridSearchCV for hyperparameter tuning
* K-Fold cross-validation
* Model deployment with Flask & Nginx

---

## ✨ Demo Flow

1. User enters inputs in web UI.
2. Frontend sends request to Flask backend.
3. Flask backend loads trained ML model.
4. Model predicts house price and returns result.
5. UI displays the predicted price.

---






