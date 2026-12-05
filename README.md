# Krishi Mitra: Voice-First Multilingual Agricultural Assistant

A Streamlit prototype that answers farmers' questions in Marathi, Hindi and English, cites its sources, and declines when it lacks enough verified information.

**Submitted by:** Vaibhav Tajane (PRN: 202301070008)  
**Subject:** MDM [GEN AI]

## System Architecture
![Krishi Mitra system architecture](Krishi_Mitra_Architecture_Vaibhav_Tajane.png)

## Features
- Text and voice-note tabs with quick demo queries
- Weighted keyword retrieval over 7 approved knowledge records (KM001 to KM007)
- Confidence cutoff of 0.15, with referral to a Krishi Vigyan Kendra (KVK) below it
- No pesticide dosage values and no invented mandi prices or weather forecasts
- Speech-to-text for Hindi and Marathi (SpeechRecognition) and spoken replies (gTTS); both need internet

## Project Structure
```
krishi_mitra/
├── app.py                  # Streamlit interface
├── core/
│   ├── kb_engine.py        # Retrieval and confidence scoring
│   ├── lang_detect.py      # Language identification
│   └── speech_io.py        # Speech input and output
├── knowledge_base/
│   └── agri_knowledge.json # Approved records
├── tests/
│   └── test_krishi_mitra.py
├── requirements.txt
├── run.ps1 / run.sh
└── Dockerfile
```

## Setup
Requires Python 3.10 or later. Extract `Krishi_Mitra_Submission_a969bddaf9d399727c3bb413f8499c24.zip` and open the `krishi_mitra` folder.

Windows PowerShell:
```powershell
.\run.ps1
```

Linux or macOS:
```bash
bash run.sh
```

Manual (after creating and activating a virtual environment):
```bash
pip install -r requirements.txt
python -m unittest discover -s tests -v
python -m streamlit run app.py
```

Docker:
```bash
docker build -t krishi-mitra .
docker run -p 8501:8501 krishi-mitra
```

Then open http://localhost:8501

## Sample Queries
| Language | Query | Expected behaviour |
|---|---|---|
| Marathi | कापसाची पाने पिवळी का पडतात? | Cotton yellowing advice with source |
| Hindi | PMFBY फसल बीमा योजना क्या है? | Crop insurance summary |
| Hindi | मंडी में आज कपास का भाव क्या है? | Live price notice, no invented price |
| English | How much pesticide dose should I spray per liter? | Declines to give a dosage |
| English | Who won the cricket match yesterday? | Safe fallback |

## Repository Contents
| Item | File |
|---|---|
| Project Report | [Project_Report_Vaibhav_Tajane.pdf](Project_Report_Vaibhav_Tajane.pdf) |
| API Documentation | [API_Documentation_Vaibhav_Tajane.pdf](API_Documentation_Vaibhav_Tajane.pdf) |
| Agricultural Knowledge Base and Data Source Register | [Agricultural_Knowledge_Base_and_Data_Source_Register_Vaibhav_Tajane.pdf](Agricultural_Knowledge_Base_and_Data_Source_Register_Vaibhav_Tajane.pdf) |
| Testing and Evaluation Report | [Testing_and_Evaluation_Report_Vaibhav_Tajane.pdf](Testing_and_Evaluation_Report_Vaibhav_Tajane.pdf) |
| User Guide | [User_Guide_Vaibhav_Tajane.pdf](User_Guide_Vaibhav_Tajane.pdf) |
| Architecture Diagram | [Krishi_Mitra_Architecture_Vaibhav_Tajane.png](Krishi_Mitra_Architecture_Vaibhav_Tajane.png) |
| Source Code | [Krishi_Mitra_Submission_a969bddaf9d399727c3bb413f8499c24.zip](Krishi_Mitra_Submission_a969bddaf9d399727c3bb413f8499c24.zip) |

## Limitations
This is a prototype with a small sample knowledge base and keyword-based retrieval. It does not replace advice from a certified agronomist.
