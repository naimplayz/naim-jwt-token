# NAIM JWT API

Guest UID + Password diye JWT token generate kore.

## Endpoint
```text
/guest-info?guest-uid={guest_uid}&guest-pass={guest_pass}
```

Example:
```text
https://YOUR-DOMAIN/guest-info?guest-uid=123456&guest-pass=PASSWORD
```

Other supported routes:
- `/token?uid=...&password=...`
- `/jwt?uid=...&password=...`
- `/api?uid=...&password=...`

## Deploy (Railway)
1. Railway -> New Project -> Deploy from GitHub repo -> `naimplayz/naim-jwt-token`
2. Railway auto-detect Python + `requirements.txt`
3. Start command (auto from Procfile):
   `gunicorn api.index:app --bind 0.0.0.0:$PORT --workers 2 --timeout 120`
4. Deploy hole public URL pabe:
   `https://<service>.up.railway.app/guest-info?guest-uid=...&guest-pass=...`

## Deploy (Vercel)
- `vercel.json` already included. Import repo in Vercel.

## Local run
```bash
pip install -r requirements.txt
python api/index.py
```
