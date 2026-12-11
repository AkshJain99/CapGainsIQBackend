# MomentumIQ — Backend API

# CapGainsIQ Backend

A FastAPI service that takes your buy and sell transactions and works out realised and unrealised capital gains for Indian investments, using FIFO matching.

## Status

| Tool | Description | Status |
|------|-------------|--------|
| Capital gains | FIFO gains, XIRR, financial-year breakdown, CSV export | Available |
| Backtest | Portfolio backtest with post-tax XIRR | Planned (returns HTTP 501) |
| Momentum strategy | Monthly ETF signals with regime and macro filters | Planned (returns HTTP 501) |

## Features

- FIFO lot matching, with charges deducted
- Intraday, short-term and long-term classification by holding period
- Realised and unrealised gains, XIRR per asset and for the portfolio
- Asset-class subtotals and a financial-year (April to March) breakdown
- Latest prices from Yahoo Finance (stocks, ETFs) and mfapi.in (mutual funds)
- Name-to-ticker search for NSE stocks and mutual funds

The service classifies gains. It does **not** calculate the tax payable.

## Tech stack

Python 3.11, FastAPI, Pydantic, pandas, NumPy, yfinance, pyxirr. Deployment config for Render is in `render.yaml`.

## Project structure

```
main.py              API routes
models.py            Request and response models
core/utils.py        Dates, prices, XIRR, holding-period rules
core/nse_search.py   NSE stock name search
core/mf_search.py    Mutual fund name search
tools/capgains.py    Capital gains engine
tools/backtest.py    Placeholder
tools/momentum.py    Placeholder
jobs/store.py        In-memory job store
```

## Run locally

```bash
git clone https://github.com/AkshJain99/CapGainsIQBackend.git
cd CapGainsIQBackend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Interactive API docs: http://localhost:8000/docs

For a Vite frontend, set `VITE_API_URL=http://localhost:8000`.

## Usage

Submit a job:

```bash
curl -X POST http://localhost:8000/api/capgains/run \
  -H "Content-Type: application/json" \
  -d '{
    "assets": [
      {"id": "1", "asset_name": "NIFTYBEES", "asset_class": "EQUITY",
       "ticker": "NIFTYBEES.NS", "source": "YF"}
    ],
    "transactions": [
      {"id": "1", "asset_name": "NIFTYBEES", "date": "10-01-2024",
       "tr_type": "Buy", "rate": 240, "quantity": 10},
      {"id": "2", "asset_name": "NIFTYBEES", "date": "15-03-2025",
       "tr_type": "Sell", "rate": 250, "quantity": 5}
    ]
  }'
```

The response is `{"job_id": "..."}`. Poll `/api/capgains/job/{job_id}` until `status` is `done` or `error`.

- `asset_class`: `EQUITY`, `DEBT`, `COMMODITY` or `MF`. `MF` is treated as equity-oriented.
- `source`: `YF` (Yahoo ticker) or `MF` (AMFI scheme code).
- `total_charges`: only this field is used. The individual charge fields are not added up.

## API endpoints

| Method | Path | Purpose |
|--------|------|---------|
| GET | `/api/health` | Health check |
| GET | `/api/price?ticker=&source=` | Latest price |
| GET | `/api/nse/search?q=` | Search NSE stocks |
| POST | `/api/nse/match-bulk` | Match up to 100 company names |
| GET | `/api/mf/search?q=` | Search mutual funds |
| GET | `/api/mf/match?name=` | Best fund match |
| POST | `/api/mf/match-bulk` | Match up to 50 fund names |
| GET | `/api/mf/code/{scheme_code}` | Fund details |
| POST | `/api/capgains/run` | Submit a calculation |
| GET | `/api/capgains/job/{job_id}` | Job status and result |
| GET | `/api/capgains/export/{job_id}?sheet=` | CSV (`capital_gains` or `fy_breakdown`) |
| DELETE | `/api/capgains/job/{job_id}` | Delete a job |
| GET | `/api/jobs` | List jobs (debug) |

## Deploy on Render

1. Create a new Web Service and connect this repository.
2. Build command: `pip install -r requirements.txt`
3. Start command: `uvicorn main:app --host 0.0.0.0 --port $PORT`
4. Point the frontend's `VITE_API_URL` to the Render URL.

## Known limitations

- Jobs are stored in memory and are lost on restart.
- There is no authentication, and `/api/jobs` exposes job IDs. Do not use real portfolio data on a public deployment until this is fixed.
- CORS allows all origins.
- Tax holding-period rules are simplified and may be wrong for some assets and dates.

## Disclaimer

For information and education only. This is not tax or investment advice. Verify results with a qualified tax professional before filing.

## Folder structure

```
backend/
  main.py              ← FastAPI routes (one entry point for all 3 tools)
  models.py            ← All Pydantic models for all 3 tools
  requirements.txt     ← All Python dependencies
  render.yaml          ← Free deployment on Render.com

  core/
    utils.py           ← Shared helpers: price fetch, date parse, XIRR, tax calc

  tools/
    capgains.py        ← Tool 3: Capital Gains (LIVE — dad's exact code)
    backtest.py        ← Tool 2: Backtest + XIRR (placeholder)
    momentum.py        ← Tool 1: Momentum Strategy (placeholder)

  jobs/
    store.py           ← In-memory job queue (swap to Redis when scaling)
```

---

## Run locally

```bash
python -m venv venv
source venv/bin/activate      # Mac/Linux
venv\Scripts\activate         # Windows

pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```

Open http://localhost:8000/docs for interactive API docs.

Set frontend `.env`:
```
VITE_API_URL=http://localhost:8000
```

---

## Deploy free on Render.com

1. Push backend/ folder to GitHub
2. render.com → New Web Service → connect repo
3. Build: `pip install -r requirements.txt`
4. Start: `uvicorn main:app --host 0.0.0.0 --port $PORT`
5. Get URL → update frontend VITE_API_URL

---

## HOW TO UPDATE when dad changes the Colab code

### Tool 3 (Capital Gains) — tools/capgains.py

When dad updates the capital gains cell in Colab:

1. Open `tools/capgains.py`
2. Find the section marked `# ── FIFO Logic ──`
3. Replace with dad's new logic
4. Only strip these Colab lines:
   ```python
   # REMOVE:
   from google.colab import auth, userdata
   auth.authenticate_user()
   gc = gspread.authorize(creds)
   spreadsheet = gc.open_by_url(...)
   ws.update(...) / write_sheet(...)
   ```
5. Keep ALL calculation logic exactly as-is
6. Restart the server — done

### Tool 2 (Backtest) — tools/backtest.py

When ready to build Tool 2:
1. Open tools/backtest.py — instructions are at the top
2. Copy the backtest cell from Colab
3. Strip the Colab/gspread parts
4. Replace `raise NotImplementedError` with the real logic
5. Update main.py `/api/backtest/run` to call it

### Tool 1 (Momentum) — tools/momentum.py

Same process. Instructions at top of tools/momentum.py.

---

## API endpoints

| Method | URL | Tool | Status |
|--------|-----|------|--------|
| GET  | /api/health | — | ✅ Live |
| GET  | /api/price | — | ✅ Live |
| POST | /api/capgains/run | Tool 3 | ✅ Live |
| GET  | /api/capgains/job/:id | Tool 3 | ✅ Live |
| GET  | /api/capgains/export/:id | Tool 3 | ✅ Live |
| POST | /api/backtest/run | Tool 2 | 🔜 Soon |
| POST | /api/momentum/run | Tool 1 | 🔜 Soon |
