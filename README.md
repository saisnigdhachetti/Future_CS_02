Phishing Email Detection & Awareness System

Project Overview

This project focuses on detecting phishing emails using Machine Learning and creating cybersecurity awareness through manual email analysis. The system analyzes email content and classifies emails as phishing/spam or legitimate using Natural Language Processing (NLP) techniques and a Streamlit-based web application.

In addition to automated detection, the project includes manual phishing investigation, email header analysis, risk classification, and user awareness guidelines to help individuals and organizations identify and prevent phishing attacks.

Objectives

Analyze phishing email samples
Identify common phishing indicators
Detect suspicious URLs and sender information
Perform email header investigation
Classify email risk levels
Develop a Machine Learning-based phishing detection system
Create cybersecurity awareness and prevention guidelines

Features

Machine Learning-based phishing email detection
Streamlit web interface
Natural Language Processing (NLP)
Email content classification
Manual phishing investigation
Email header analysis using MXToolbox
Risk classification (Safe, Suspicious, Phishing)
Cybersecurity awareness recommendations

Technologies Used

Technology	Purpose
Python	Application development
Streamlit	Web interface
Scikit-learn	Machine Learning
NLTK	Text preprocessing
TF-IDF Vectorizer	Feature extraction
Pickle	Model storage
VS Code	Development environment
MXToolbox	Email header analysis
GitHub	Version control and hosting
Canva / MS Word	Report creation

Project Workflow
Email Input
      ↓
Text Preprocessing
      ↓
Tokenization & Cleaning
      ↓
TF-IDF Vectorization
      ↓
Machine Learning Model
      ↓
Email Classification
      ↓
Risk Assessment
      ↓
User Awareness & Prevention

Folder Structure

Phishing-Email-Detection-Awareness-System/
│
├── app.py
├── train.py
├── requirements.txt
├── model.pkl
├── vectorizer.pkl
│
├── Samples/
│   ├── phishing1.txt
│   ├── phishing2.txt
│   ├── safe_email.txt
│   └── screenshots/
│
├── Report/
│   └── Phishing_Awareness_Report.pdf
│
└── README.md

Installation & Setup
1. Clone Repository
git clone <repository-url>
cd Phishing-Email-Detection-Awareness-System
2. Create Virtual Environment
python -m venv venv
3. Activate Environment

Windows:

venv\Scripts\activate

4. Install Dependencies
pip install -r requirements.txt

5. Run Application
streamlit run app.py

The application will open in your browser at:

http://localhost:8501

Testing the Application

Example Phishing Email
Subject: Urgent Account Verification

Dear User,

We noticed suspicious activity on your account.

Verify immediately:
http://secure-login-verify.com

Failure to verify within 24 hours will result in account suspension.

Regards,
Security Team

Example Legitimate Email
Subject: Meeting Reminder

Hello Team,

This is a reminder for tomorrow's project meeting at 10 AM.

Regards,
Project Manager

Email Header Investigation

Email headers were analyzed using MXToolbox to identify:

Suspicious sender domains
Unknown relay servers
Email spoofing indicators
Authentication failures
Phishing-related characteristics

Sample Findings

Indicator	Observation
Fake Domain	paypa1.com
Suspicious Server	unknownserver.xyz
Unknown IP	185.100.87.24
Urgent Subject	Account Verification

Risk Classification

Risk Level	Description
Safe	Legitimate email with no phishing indicators
Suspicious	Contains some unusual characteristics requiring verification
Phishing	Malicious email attempting to steal information

Prevention Guidelines

Do's
Verify sender email addresses
Hover over links before clicking
Enable Multi-Factor Authentication (MFA)
Report suspicious emails immediately
Verify urgent requests through official channels

Don'ts
Do not click unknown links
Do not download suspicious attachments
Do not share passwords or OTPs
Do not trust fear-based messages
Do not respond to suspicious emails


This project was developed for cybersecurity education and awareness purposes. It demonstrates how phishing attacks can be identified using both manual investigation techniques and Machine Learning-based detection systems.

The project is intended to improve user awareness, strengthen email security practices, and provide practical experience in phishing analysis and cybersecurity reporting.

Conclusion

Phishing remains one of the most common cyber threats affecting individuals and organizations. By combining Machine Learning techniques with manual cybersecurity analysis, this project demonstrates effective methods for identifying and preventing phishing attacks. User awareness and proper security practices remain critical defenses against email-based threats.