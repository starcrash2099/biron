# FuturePulse

**FuturePulse** detects early cultural signals from Gen-Z slang and maps them to Kalshi LLM prediction market shifts. It uses an explainable Random Forest model and an NVIDIA NeMo-based reasoning layer to provide human-grade insights.

## Features
- **Data Pipeline**: Ingests slang data and Kalshi predictions from Snowflake.
- **Feature Engineering**: Computes cultural momentum, sentiment change, and market confidence deltas.
- **Explainable AI**: Random Forest model for prediction with feature importance.
- **Reasoning Layer**: NVIDIA NeMo (via LangChain) translates numeric outputs into strategic guidance.
- **REST API**: FastAPI endpoints for predictions and insights.

## 🚀 Deployment

### Vercel (Recommended)
This folder is fully optimized for Vercel.
1. **GitHub**: Push this folder to a new GitHub repository.
2. **Import**: On the Vercel Dashboard, click "Add New" > "Project" and select your repository.
3. **Deploy**: Vercel will automatically detect the `vercel.json` and deploy both the FastAPI backend and your interactive frontend.

### Docker
```bash
docker build -t futurepulse .
docker run -p 8080:8080 futurepulse
```
