![Python](https://img.shields.io/badge/Python-3.9+-blue?logo=python)
![Streamlit](https://img.shields.io/badge/Streamlit-Web%20App-red?logo=streamlit)
![Gemini AI](https://img.shields.io/badge/Gemini-AI-green?logo=google)

--

# 📌 Structural Defects Identification using AI (Gemini + Streamlit)

## 🏗️ Project Description

This project is an **AI-assisted structural defect identification system** designed for the construction industry. It allows users to upload images of buildings or structures and automatically generates a **professional structural inspection report**.

The system uses **Google Gemini Vision (Generative AI)** to analyze images and identify possible structural defects such as **cracks, spalling, corrosion, honeycombing**, etc., and provides **actionable engineering insights**.

---

## 🔗 App Link

You can access the live Streamlit application here:

👉 **Structural Defect Identification App**
[https://structuraldefect.streamlit.app/](https://structuraldefect.streamlit.app/)

---

## 🎯 Problem Statement

Manual structural inspection is:

* ⏱️ Time-consuming
* 💰 Costly
* 👷 Dependent on expert availability

This project automates the **initial defect analysis using AI**, helping engineers and construction professionals get **faster and more accessible preliminary assessments**.

---

## 🚀 Features

* Upload construction / structure images
* AI-based defect detection and classification
* Severity analysis (**Low / Medium / High**)
* Short-term & long-term repair solutions
* Estimated cost and implementation time (**INR**)
* Preventive measures for future defects
* Auto-generated inspection report
* Downloadable report file

---

## 🧠 Technologies Used

* **Python**
* **Streamlit** – Web application framework
* **Google Gemini Vision (Generative AI)**
* **PIL (Python Imaging Library)**
* **dotenv** – Secure API key handling

---

## 🛠️ Project Workflow

1. User uploads an image of a structure
2. User enters report details (title, prepared by, prepared for)
3. AI analyzes the image using Gemini Vision
4. Structural defects are identified and classified
5. A structured inspection report is generated
6. User downloads the generated report

---

## 📂 Project Structure

```
├── app.py
├── .env
├── requirements.txt
├── README.md
```

---

## ⚙️ Installation & Setup

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/your-username/structural-defect-ai.git
cd structural-defect-ai
```

### 2️⃣ Create Virtual Environment (Optional but Recommended)

```bash
python -m venv .venv
source .venv/Scripts/activate   # Windows
```

### 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 🔐 API Key Setup

Create a `.env` file in the root directory and add:

```
GOOGLE_API_KEY=your_google_gemini_api_key
```

⚠️ **Do NOT upload `.env` to GitHub**

---

## ▶️ Run the Application

```bash
streamlit run app.py
```

---

## 🖼️ How to Use

1. Open the Streamlit app in your browser
2. Upload an image (JPG / PNG)
3. Enter report details
4. Click **Generate Report**
5. Download the generated report

---

## 📄 Sample Output

* Identified structural defects
* Severity and impact analysis
* Repair solutions with cost & time estimates
* Preventive recommendations

---

## 📌 Future Enhancements

* PDF & Word document export
* Multi-image analysis
* Defect localization using bounding boxes
* Database storage for inspection history
* User authentication system

---

## 👩‍💻 Author

**Alisha Verma**
📧 Email: [alishavmca2024@gmail.com](mailto:alishavmca2024@gmail.com)
💻 GitHub: alishaverma28

---

⭐ *This project demonstrates the real-world application of Generative AI in construction and structural engineering.*
