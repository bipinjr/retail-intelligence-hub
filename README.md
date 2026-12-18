# SELLEZY — AI-Powered Retail Intelligence Suite

SELLEZY processes multilingual Indian e-commerce reviews and turns them into role-specific business intelligence for producers and consumers.

**Live:** [retail-intelligence-hub.vercel.app](https://retail-intelligence-hub.vercel.app)

## Features

- **Separate consumer and producer logins**, each with its own dashboard
- **Review explorer** with a sentiment pipeline and sentiment trends
- **Multilingual overview** of reviews written in Indian languages
- **Anomaly alerts**
- **Geo sales heatmap** and **category comparison**
- **Product health scores** and downloadable reports
- **Consumer chatbot** powered by Gemini through a Supabase Edge Function
- **Affiliate community** page

## Tech stack

React 18 · TypeScript · Vite · Tailwind CSS · shadcn/ui · Recharts · Leaflet · Framer Motion · Supabase (Auth, Database, Edge Functions) · Vercel

## Run locally

```bash
git clone https://github.com/bipinjr/retail-intelligence-hub.git
cd retail-intelligence-hub
npm install
npm run dev
```

The app reads its Supabase URL and publishable key from `.env` (`VITE_SUPABASE_URL`, `VITE_SUPABASE_PUBLISHABLE_KEY`). The chatbot needs the `gemini-chat` Edge Function deployed in your Supabase project.
