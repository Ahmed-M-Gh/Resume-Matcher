# 🧠 Resume Screening App

**Resume Screening App** is an AI-powered tool designed to automatically analyze and evaluate resumes against a specific job description.  
It helps recruiters quickly identify the most relevant candidates using **Natural Language Processing (NLP)** and **Machine Learning**.

---

## 🚀 Key Features

- Extracts and analyzes candidate information (name, skills, experience, etc.)
- Compares resumes with job descriptions
- Calculates a similarity score between candidate and job requirements
- User-friendly interface built with **Streamlit**
- Supports multiple file formats (PDF, DOCX, TXT)

---

## 🧩 Project Structure

Resume-Screening-App/
│
├── app.py # Main Streamlit app file
├── model.pkl # Pretrained ML model for resume matching
├── requirements.txt # List of required Python packages
├── utils/
│ ├── preprocessing.py # Text cleaning and preprocessing functions
│ ├── model_utils.py # Model loading and prediction utilities
│ └── resume_parser.py # Resume parsing and information extraction
├── data/
│ └── sample_resume.pdf # Example resume for testing
└── README.md # Project documentation


---

## ⚙️ Installation & Setup

### 1️⃣ Requirements
Make sure you have **Python 3.8+** installed on your system.

### 2️⃣ Install Dependencies
Open your terminal inside the project directory and run:

```bash
pip install -r requirements.txt


3️⃣ Run the Application
python -m main

4️⃣ Access the App

Once the app starts, it will open automatically in your default web browser:

http://localhost:8501


🧠 How It Works

Upload a resume file (.pdf, .docx, or .txt).

Paste or type the job description you want to match.

Click “Analyze”.

The app will display:

Matching percentage between resume and job description

Key skill comparisons

Summary insights about candidate relevance

🧰 Technologies Used

Python 3.8+

Streamlit – for interactive UI

NLTK / spaCy – for natural language processing

scikit-learn – for ML model implementation

PyPDF2 / docx2txt – for reading resume files

🧑‍💻 Developer

Ahmed Ghonime
📧 Email: [youremail@example.com
]
🌐 GitHub: https://github.com/yourusername

🧾 Notes

If you encounter a FileNotFoundError, make sure the model.pkl and data files exist in the correct path.

When deploying on Streamlit Cloud, include all required files (model, utils, and data).

📜 License

