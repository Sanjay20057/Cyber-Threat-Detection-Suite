# 🛡️ Cyber Security Toolkit

A comprehensive web-based cybersecurity analysis platform built with Streamlit, featuring AI-powered threat detection, URL analysis, and YARA rule recommendations.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-1.28+-red.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

## 🌟 Features

### 1. 🚨 Phishing URL Detector
- **Real-time URL analysis** using machine learning
- **Risk scoring** with Random Forest classifier
- **Dual explanation system**:
  - Rule-based detection (pattern matching)
  - Model-based analysis (SHAP values)
- **13 security features** analyzed per URL
- Interactive risk visualization with color-coded alerts

### 2. 🔐 Cyber Threat Intelligence Classifier
- **NLP-powered text classification** for threat reports
- Supports **15+ threat categories**:
  - Malware, Phishing, Ransomware, DDoS
  - SQL Injection, XSS, Brute Force
  - Data Breach, Exploit, and more
- **TF-IDF + Logistic Regression** pipeline
- Automatic keyword extraction from reports
- Real-world threat report generator

### 3. 🛡️ YARA Rule Recommendation Tool
- **AI-assisted YARA rule matching** using TF-IDF and cosine similarity
- **Behavior detection** for malware analysis
- **Keyword boosting** for improved accuracy
- **Threat confidence scoring** with visual progress bars
- Filters out benign rules automatically
- Matched terms highlighting for transparency

## 📋 Prerequisites

- Python 3.8 or higher
- pip package manager

## 🚀 Installation

1. **Clone the repository**
```bash
git clone https://github.com/yourusername/cyber-security-toolkit.git
cd cyber-security-toolkit
```

2. **Install required packages**
```bash
pip install streamlit pandas numpy scikit-learn shap nltk
```

3. **Download NLTK data**
```python
python -c "import nltk; nltk.download('stopwords')"
```

4. **Prepare datasets**

Ensure the following CSV files are in the project directory:
- `processed_urls.csv` - URL dataset with columns: `url`, `label`
- `cyber_threat_intel.csv` - Threat intelligence reports with column: `text`
- `yara_rules_clean.csv` - YARA rules dataset with columns: `rule_name`, `rule_text`

## 💻 Usage

### Starting the Application

```bash
streamlit run app.py
```

The application will open in your default browser at `http://localhost:8501`

### Tool Navigation

Use the sidebar menu to switch between tools:
- Click **🚨 Phishing URL Detector** for URL analysis
- Click **🔐 Cyber Threat Intelligence Classifier** for threat report classification
- Click **🛡️ YARA Rule Recommendation Tool** for malware string analysis

### Example Workflows

#### Phishing Detection
1. Navigate to Phishing URL Detector
2. Paste or generate a sample URL
3. Click "Check" to analyze
4. Review risk score and explanations in both tabs

#### Threat Classification
1. Navigate to Cyber Threat Intelligence Classifier
2. Paste a threat report or generate an example
3. Click "🔍 Predict Threat Category"
4. View predicted category and extracted keywords

#### YARA Analysis
1. Navigate to YARA Rule Recommendation Tool
2. Input malware strings or indicators
3. Click "🚀 Recommend YARA Rules"
4. Review matched rules with confidence scores

## 🔧 Technical Architecture

### Phishing URL Detector
- **Algorithm**: Random Forest Classifier
- **Explainability**: SHAP (SHapley Additive exPlanations)
- **Features**: 13 URL characteristics including:
  - Protocol security (HTTPS)
  - URL length and structure
  - Suspicious keywords
  - IP address usage
  - URL encoding patterns

### Threat Intelligence Classifier
- **Algorithm**: TF-IDF + Logistic Regression Pipeline
- **Preprocessing**: Text cleaning, stopword removal
- **Features**: 5000 TF-IDF features with bi-grams
- **Categories**: 15+ threat types with auto-labeling

### YARA Rule Recommender
- **Algorithm**: TF-IDF Vectorization + Cosine Similarity
- **N-grams**: Character-based (3-5 grams)
- **Features**: 50,000 max features
- **Boosting**: Keyword-based score enhancement

## 📊 Dataset Requirements

### processed_urls.csv
```csv
url,label
https://example.com,0
http://phishing-site.com,1
```

### cyber_threat_intel.csv
```csv
text
"LockBit ransomware encrypts files and demands Bitcoin ransom."
"Phishing campaign targets Office 365 users."
```

### yara_rules_clean.csv
```csv
rule_name,rule_text
Ransomware_Detection,"rule Ransomware { strings: $a = \"encrypt\" condition: $a }"
```

## 🎨 UI Features

- **Dark mode interface** for reduced eye strain
- **Gradient buttons** with hover effects
- **Color-coded risk badges** (High/Medium/Low)
- **Interactive tabs** for detailed analysis
- **Real-time progress indicators**
- **Responsive design** for various screen sizes

## 🔒 Security Considerations

- This tool is for **educational and research purposes**
- Always validate results with additional security tools
- Use in controlled environments for malware analysis
- Follow responsible disclosure practices

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👨‍💻 Author

Your Name - [@yourhandle](https://twitter.com/yourhandle)

Project Link: [https://github.com/yourusername/cyber-security-toolkit](https://github.com/yourusername/cyber-security-toolkit)

## 🙏 Acknowledgments

- **Streamlit** for the amazing web framework
- **scikit-learn** for machine learning capabilities
- **SHAP** for model explainability
- **NLTK** for natural language processing

## 📚 References

- [YARA Documentation](https://yara.readthedocs.io/)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [PhishTank](https://www.phishtank.com/)
- [SHAP Documentation](https://shap.readthedocs.io/)

## 🐛 Known Issues

- Large datasets may cause slower initial load times
- NLTK stopwords require one-time download
- CSV files must be in the same directory as the script

## 🗺️ Roadmap

- [ ] Add database backend for results storage
- [ ] Implement user authentication
- [ ] Add API endpoints for programmatic access
- [ ] Include more ML models for comparison
- [ ] Add export functionality for reports
- [ ] Integrate with threat intelligence feeds

---

**⚠️ Disclaimer**: This tool is intended for cybersecurity research and educational purposes only. Always ensure you have proper authorization before analyzing systems or URLs.
