# AgriSmart – Smart Agriculture Assistant (PS03)

## Run it
```bash
python -m venv venv && source venv/bin/activate      # Windows: venv\Scripts\activate
pip install -r requirements.txt
export HF_TOKEN=hf_xxx        # free token: huggingface.co/settings/tokens   (Windows: set HF_TOKEN=hf_xxx)
uvicorn backend.main:app --reload
```
Open http://localhost:8000

## What is real
- **Disease detection**: image goes to FastAPI, which sends it to a real PlantVillage image-classification model on Hugging Face (change `HF_MODEL` to swap models). Without `HF_TOKEN` the site shows "AI model not connected" and returns NO prediction. Low-confidence (<50%) results ask for a new photo.
- **Weather**: Open-Meteo (live forecast + geocoding, no API key). Search any village/city or use GPS.
- **Recommendations / alerts**: rule-based, built from crop, soil, stage and live weather. Fertilizer advice is deliberately general (no doses); users are told to use a soil test / KVK.

## Not included yet (honest notes)
- Frontend is plain HTML + Tailwind (CDN) + JavaScript, not React/Next.js, so it runs with zero build step.
- Scan history and the last recommendation are stored in the browser (localStorage). Supabase/Firebase accounts are not wired in.
- Contact form opens the user's email app; replace `contact@agrismart.example` in `frontend/index.html`.
- Disease treatment text is general guidance per disease type, not crop-specific prescriptions.
- Camera capture works on phones; GPS and camera need HTTPS when deployed.
