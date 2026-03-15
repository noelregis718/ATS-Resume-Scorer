# 🎯 ATS Resume Scorer

An elegant, AI-driven assistant designed to bridge the gap between your professional profile and your dream job. By leveraging advanced Natural Language Processing and Google's Gemini 1.5 Pro, this tool provides actionable insights to optimize your resume for modern Applicant Tracking Systems (ATS).

---

## ✨ Key Features

- **🚀 Intelligent Scoring**: Receives a comprehensive 0-100 score based on semantic matching.
- **🔍 Deep Keyword Analysis**: Identifies critical technical and soft skills missing from your profile.
- **💡 Actionable AI Feedback**: Powered by Gemini 1.5 Pro for specific, line-by-line improvement suggestions.
- **📄 Multi-Format Support**: Seamlessly processes both PDF and DOCX resume formats.
- **🛠️ Section-by-Section Breakdown**: Analyzes individual parts of your resume for targeted optimization.

## 🛠️ Technology Stack

| Component | Technology |
| :--- | :--- |
| **Frontend** | [Streamlit](https://streamlit.io/) |
| **Intelligence** | [Google Gemini 1.5 Pro](https://ai.google.dev/) |
| **Analysis** | Scikit-learn (TF-IDF), NLTK |
| **Parsing** | PDFMiner.six, Python-Docx |
| **Environment** | Python 3.8+ |

## 🚀 Getting Started

### Prerequisites

- Python 3.8 or higher installed on your system.
- A Google Gemini API Key. [Get one here](https://aistudio.google.com/app/apikey).

### Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/noelregis718/ATS-Resume-Scorer.git
   cd ATS-Resume-Scorer
   ```

2. **Set Up Environment**
   Create a `.env` file in the root directory:
   ```env
   GOOGLE_API_KEY=your_api_key_here
   ```

3. **Install Dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Launch Application**
   ```bash
   streamlit run app.py
   ```

## 📈 Usage Guide

1. **Input**: Paste the target job description into the text area.
2. **Upload**: Drag and drop your resume (PDF/DOCX).
3. **Analyze**: Click the **Analyze Resume** button to start the processing.
4. **Iterate**: Use the suggested improvements and missing keywords to refine your resume.

## 🗺️ Roadmap

- [ ] Support for multiple languages.
- [ ] Integration with LinkedIn profile export.
- [ ] Direct PDF export of the optimized resume.
- [ ] Historical score tracking.

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request if you have ideas for improvements or new features.

---

*Developed with ❤️ by [Noel Regis](https://github.com/noelregis718)*

