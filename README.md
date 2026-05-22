


# End-to-End Machine Learning Project

This is an end-to-end Machine Learning project with a Flask web application for deployment.  
The project predicts a student's math score based on user input such as gender, race/ethnicity, parental education level, lunch type, test preparation course, reading score, and writing score.


.\venv\python.exe app.py

---

## Project Overview

This project follows a complete Machine Learning workflow:

1. Data ingestion
2. Data preprocessing
3. Model training
4. Model evaluation
5. Saving trained model and preprocessor
6. Building a prediction pipeline
7. Deploying the model using Flask
8. Running the application locally

---

## Tech Stack

- Python
- Pandas
- NumPy
- Scikit-learn
- CatBoost
- XGBoost
- Matplotlib
- Seaborn
- Flask
- Dill

---

## Project Folder Structure

```text
student_app/
│
├── app.py
├── requirements.txt
├── setup.py
│
├── artifacts/
│   ├── model.pkl
│   └── preprocessor.pkl
│
├── notebook/
│   └── data/
│
├── src/
│   ├── __init__.py
│   ├── exception.py
│   ├── logger.py
│   ├── utils.py
│   │
│   ├── components/
│   │   ├── data_ingestion.py
│   │   ├── data_transformation.py
│   │   └── model_trainer.py
│   │
│   └── pipeline/
│       ├── predict_pipeline.py
│       └── train_pipeline.py
│
├── templates/
│   ├── home.html
│   └── index.html
│
└── README.md
```

---

## Important Note

This project uses saved model files:

```text
artifacts/model.pkl
artifacts/preprocessor.pkl
```

These files were created using:

```text
scikit-learn==1.2.1
```

So the project should be run with the same scikit-learn version.  
Using a newer version like `scikit-learn==1.8.0` may cause prediction errors.

---

## Recommended Setup

Use:

```text
Python 3.8
scikit-learn 1.2.1
numpy 1.24.4
```

---

## Step-by-Step Setup Instructions

Follow these steps to run the project on a Windows laptop using VS Code.

---

## 1. Open the Project Folder

Open VS Code and go to the project folder.

Recommended project location:

```powershell
C:\MLProject\student_app
```

In the VS Code terminal, type:

```powershell
cd C:\MLProject\student_app
```

---

## 2. Create a Virtual Environment

Create a Python 3.8 environment using conda:

```powershell
conda create -p .\venv python=3.8 -y
```

This creates a local environment inside the project folder.

---

## 3. Check Python Version

Run:

```powershell
.\venv\python.exe --version
```

Expected output:

```text
Python 3.8.20
```

---

## 4. Upgrade pip, setuptools, and wheel

Run:

```powershell
.\venv\python.exe -m pip install --upgrade pip setuptools wheel
```

---

## 5. Install Required Packages

Run this command:

```powershell
.\venv\python.exe -m pip install numpy==1.24.4 pandas==1.5.3 scipy==1.10.1 scikit-learn==1.2.1 dill==0.3.6 Flask==2.3.3 matplotlib==3.7.5 seaborn==0.12.2 xgboost catboost
```

Wait until the installation is fully completed.

You should see:

```text
Successfully installed ...
```

---

## 6. Verify Installation

Run this command:

```powershell
.\venv\python.exe -c "import flask, dill, sklearn, numpy, pandas; print('Setup OK'); print('sklearn:', sklearn.__version__); print('numpy:', numpy.__version__)"
```

Expected output:

```text
Setup OK
sklearn: 1.2.1
numpy: 1.24.4
```

---

## 7. Run the Flask Application

Run:

```powershell
.\venv\python.exe app.py
```

Expected terminal output:

```text
* Serving Flask app 'app'
* Debug mode: off
* Running on http://127.0.0.1:5000
```

---

## 8. Open the Application in Browser

Open:

```text
http://127.0.0.1:5000
```

Or directly open the prediction page:

```text
http://127.0.0.1:5000/predictdata
```

---

## Final Run Command

Whenever you want to run the project again, use only these commands:

```powershell
cd C:\MLProject\student_app
.\venv\python.exe app.py
```

Then open:

```text
http://127.0.0.1:5000/predictdata
```

---

## requirements.txt

Use this content inside `requirements.txt`:

```text
numpy==1.24.4
pandas==1.5.3
scipy==1.10.1
scikit-learn==1.2.1
dill==0.3.6
Flask==2.3.3
matplotlib==3.7.5
seaborn==0.12.2
xgboost
catboost
```

---

## Common Errors and Fixes

### Error 1: No module named sklearn

Error:

```text
ModuleNotFoundError: No module named 'sklearn'
```

Reason:

The wrong Python environment is being used.

Fix:

```powershell
.\venv\python.exe -m pip install scikit-learn==1.2.1
.\venv\python.exe app.py
```

---

### Error 2: No module named dill

Error:

```text
ModuleNotFoundError: No module named 'dill'
```

Fix:

```powershell
.\venv\python.exe -m pip install dill==0.3.6
.\venv\python.exe app.py
```

---

### Error 3: InconsistentVersionWarning

Warning:

```text
InconsistentVersionWarning: Trying to unpickle estimator from version 1.2.1 when using version 1.8.0
```

Reason:

The saved model was created using `scikit-learn==1.2.1`, but the current environment has a newer version.

Fix:

```powershell
.\venv\python.exe -m pip uninstall -y scikit-learn sklearn
.\venv\python.exe -m pip install scikit-learn==1.2.1
```

Then run:

```powershell
.\venv\python.exe app.py
```

---

### Error 4: DLL load failed or filename too long

Error:

```text
DLL load failed
The filename or extension is too long
```

Reason:

The project path is too long.

Fix:

Move the project to a shorter folder path:

```text
C:\MLProject\student_app
```

Then run:

```powershell
cd C:\MLProject\student_app
.\venv\python.exe app.py
```

---

### Error 5: pip is not recognized

Error:

```text
pip is not recognized as the name of a cmdlet
```

Fix:

Do not use normal `pip`. Use:

```powershell
.\venv\python.exe -m pip install package_name
```

Example:

```powershell
.\venv\python.exe -m pip install flask
```

---

## Commands Not to Use

Do not run:

```powershell
python app.py
```

Do not run:

```powershell
pip install -r requirements.txt
```

Do not run:

```powershell
python pip install requirements.txt
```

These commands may use the wrong Python version.

---

## Correct Commands to Use

Always use:

```powershell
.\venv\python.exe app.py
```

For installing packages, always use:

```powershell
.\venv\python.exe -m pip install package_name
```

---

## Model Prediction Flow

The prediction flow works like this:

1. User enters input values in the Flask web form.
2. Flask receives the input data.
3. The data is converted into a Pandas DataFrame.
4. The saved preprocessor transforms the input data.
5. The trained model predicts the student math score.
6. The result is displayed on the web page.

---

## Example Input Features

The application takes these inputs:

```text
gender
race_ethnicity
parental_level_of_education
lunch
test_preparation_course
reading_score
writing_score
```

Example:

```text
gender: male
race_ethnicity: group B
parental_level_of_education: associate's degree
lunch: free/reduced
test_preparation_course: none
reading_score: 87
writing_score: 98
```

---

## Output

The application predicts:

```text
Math Score
```

---

## Project Status

The project was successfully set up and tested locally.

The Flask application:

- Starts successfully
- Loads the trained model
- Loads the preprocessor
- Accepts input from the web form
- Generates predictions successfully

---

## Author

Hritik Patil

---

## Final Note

For this project, the most important command is:

```powershell
.\venv\python.exe app.py
```

Use this command from the project folder:

```powershell
C:\MLProject\student_app
```