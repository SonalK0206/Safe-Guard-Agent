# 🚨 SafeGuard AI

**AI-powered disaster preparedness assistant** that helps individuals and families stay informed, assess their readiness, and respond effectively to emergencies such as floods, earthquakes, and fires.

## ✨ Features

- **Disaster Assistant:** ask any disaster-related question and get clear, actionable guidance. Queries are classified and routed to the right agent.
- **Preparedness Assessment:** a 10-point checklist that produces a readiness score with a verdict (Excellent, Moderate, or High Risk).
- **Area Risk Assessment:** AI-generated risk report for a given location.
- **History Tracking:** saved assessments and past queries stored in SQLite.

## 🛠️ Tech Stack

| Layer | Technology |
|-------|------------|
| Frontend | Streamlit |
| LLM | Groq API (`llama-3.3-70b-versatile`) |
| Database | SQLite |
| Language | Python 3 |

## 📁 Project Structure

```
safe-guard-agent/
├── app.py                  # Streamlit UI
├── router.py               # Routes queries to the right agent
├── risk_agent.py           # Location risk assessment
├── preparedness_score.py   # Score calculation
├── groq_client.py          # Groq client setup
├── agents/
│   └── classifier.py       # Disaster query classifier
└── requirements.txt
```

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/sonalk0206/safe-guard-agent.git
   cd safe-guard-agent
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Add your Groq API key** in `.streamlit/secrets.toml`
   ```toml
   GROQ_API_KEY = "your_groq_api_key"
   ```

4. **Run the app**
   ```bash
   streamlit run app.py
   ```

## ☁️ Deployment

Deployed on **Streamlit Community Cloud**. Add `GROQ_API_KEY` under **Manage app → Settings → Secrets**.

> **Note:** SQLite storage is ephemeral on Streamlit Cloud, so saved history resets on redeploy.

## 🔐 Security

Never commit API keys. Keep `.env` and `.streamlit/secrets.toml` in `.gitignore`.

## *Link* 
https://safe-guard-agent.streamlit.app/

## 👩‍💻 Author

**Sonal**, B.E. AI & ML, BMS College of Engineering

## 📄 License

This project is licensed under the MIT License.
