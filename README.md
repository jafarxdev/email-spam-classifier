# Email Spam Classifier

This project is a machine learning application that classifies text messages as
**spam** or **ham** (not spam). It uses TF-IDF text features and logistic
regression to learn patterns from labeled email and SMS messages.

The dataset contains 5,572 labeled messages from `mail_data.csv`. The project
is demonstrated in `email spam classifier.ipynb`.

## Academic Information

- **Student:** Jafar Madadi
- **Subject:** Machine Learning (ML)
- **Institution:** Kabul University
- **Year:** 2026
- **Lecturer:** Prof. Nesar Ahmad Wasi

This project was developed as a class project for the Machine Learning subject.

## Technologies

- Python
- NumPy
- pandas
- scikit-learn
- Jupyter Notebook

## Installation

### 1. Clone the repository

```powershell
git clone <repository-url>
cd "email spam classifier"
```

### 2. Create a virtual environment

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, allow scripts for the current session:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```powershell
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```powershell
python -m ipykernel install --user --name=email-spam-classifier
jupyter notebook
```

Open `email spam classifier.ipynb`, select the
`email-spam-classifier` kernel if prompted, and run the cells in order.

## Usage

The notebook:

1. Loads `mail_data.csv`.
2. Checks and prepares the data.
3. Maps `spam` and `ham` labels to numeric values.
4. Splits the data into training and test sets.
5. Converts messages into TF-IDF features.
6. Trains a logistic regression classifier.
7. Evaluates the model on unseen test data.
