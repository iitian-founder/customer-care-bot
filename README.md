# Avittam Chatbot — Deployment Guide

## Project Structure
```
avittam/
├── api/
│   └── index.py          ← Flask backend (Vercel serverless function)
├── public/
│   └── index.html        ← Frontend (single file)
├── requirements.txt
├── vercel.json
└── README.md
```

## Deploy to Vercel

### 1. Install Vercel CLI
```bash
npm i -g vercel
```

### 2. Get Gemini API Key
- Go to https://aistudio.google.com/
- Create an API key (free tier works)
- Copy the key

### 3. Deploy
```bash
cd avittam
vercel login
vercel --prod
```

### 4. Set Environment Variable
In Vercel dashboard → Your project → Settings → Environment Variables:
```
GEMINI_API_KEY = your_key_here
```
Or via CLI:
```bash
vercel env add GEMINI_API_KEY
```

### 5. Redeploy after adding env var
```bash
vercel --prod
```

## Local Development
```bash
pip install -r requirements.txt
export GEMINI_API_KEY=your_key_here
cd api && python index.py
```
Then open http://localhost:5000

## Token Estimate
- System prompt: ~950 tokens
- Average conversation turn: ~300 tokens input / ~200 tokens output
- Gemini 2.0 Flash Lite free tier: 1M tokens/min input, 1M output
- Cost per 1M input tokens: ~$0.075 (extremely cheap)

## Notes
- No RAG needed — system prompt is ~950 tokens, well within context limits
- Conversation history is sent client-side (stateless backend, scales well)
- Prices are hardcoded in system prompt — model cannot hallucinate them
