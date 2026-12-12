# 📄 AI Resume Analyzer

> Analyze your resume, identify improvement areas, and improve your chances of getting shortlisted.

## 🌐 Project Overview

AI Resume Analyzer is a web-based application developed using HTML5, CSS3, and JavaScript. It helps users evaluate their resumes by checking important sections, identifying missing information, detecting technical skills, and providing suggestions for improvement.

The application allows users to upload their resumes in PDF or TXT format, preview the content, view an overall resume score, and generate a downloadable PDF analysis report.

## ✨ Key Features

- Upload resumes in PDF and TXT formats.
- Preview uploaded resume content.
- Calculate an overall resume score out of 100.
- Detect contact information.
- Evaluate professional summaries.
- Identify education details.
- Extract technical skills.
- Check work experience and project details.
- Detect certifications and professional links.
- Evaluate ATS-related keywords.
- Identify missing resume sections.
- Provide suggestions for resume improvement.
- Generate downloadable PDF analysis reports.
- Responsive user interface for desktop and mobile devices.

## 🧮 Resume Scoring System

The application uses a 100-point scoring model to evaluate different sections of a resume.

| Category | Maximum Score |
|---|---:|
| Contact Information | 10 |
| Professional Summary | 8 |
| Education | 10 |
| Technical Skills | 15 |
| Work Experience | 20 |
| Projects | 12 |
| Certifications | 5 |
| Professional Links | 5 |
| ATS Keywords | 5 |
| Resume Quality and Formatting | 10 |
| **Total** | **100** |

## 🏅 Resume Score Levels

| Score | Rating |
|---|---|
| 0–39 | Needs Major Improvement |
| 40–59 | Needs Improvement |
| 60–74 | Fair |
| 75–89 | Strong |
| 90–100 | Exceptional |

## 🛠️ Technologies Used

**1. HTML5**
- Used to create the structure of the web application.
- Designed the resume upload area, dashboard, and result sections.

**2. CSS3**
- Used to style the application.
- Implemented responsive layouts, visual effects, and an attractive user interface.

**3. JavaScript**
- Implemented resume upload and validation.
- Used DOM manipulation and event handling.
- Processed resume content and calculated scores.
- Identified skills and missing sections.
- Dynamically displayed analysis results.

**4. PDF.js**
- Used to extract text content from uploaded PDF resumes.

**5. jsPDF**
- Used to generate downloadable PDF analysis reports.

## 📁 Project Structure

```text
AI-Resume-Analyzer/
│
├── index.html
├── style.css
├── script.js
└── README.md
```

## 🚀 How to Run the Project

1. Clone or download this repository.
2. Open the project folder in Visual Studio Code.
3. Open `index.html` in a web browser.
4. Upload a PDF or TXT resume.
5. Click the Analyze Resume button.
6. Review the score, detected information, and improvement suggestions.
7. Download the PDF analysis report.

## 🎯 Learning Outcomes

Through this project, I gained practical experience in frontend web development, JavaScript programming, DOM manipulation, event handling, file handling, and responsive web design.

I also improved my problem-solving skills by implementing resume evaluation logic and creating an interactive application that addresses a real-world problem.

## 👨‍💻 Developer

**Deepan**

GitHub: https://github.com/Deepan-28

## 📌 Note

The resume evaluation is based on predefined rules and keyword-based analysis. The score is intended as a general resume improvement guide and does not guarantee ATS selection or job shortlisting.