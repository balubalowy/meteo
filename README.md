# B-Meteo

Live app: [balubalowy.github.io/meteo](https://balubalowy.github.io/meteo/)

B-Meteo is a static web portal for convective meteorology, weather calculators, cloud classification, and ensemble forecast summaries for Poland. It runs on GitHub Pages with a Vanilla JavaScript and Alpine.js frontend, Firebase Realtime Database for live telemetry snapshots, and Python scripts executed through GitHub Actions.

## Tech stack

- **Frontend:** HTML5, CSS3 (B-Core dark theme), Vanilla JavaScript, Alpine.js, Lucide icons, Leaflet, and Plotly.js.
- **Database and auth:** Firebase Realtime Database for IMGW station snapshots and Firebase Auth for restricted admin views.
- **Data processing and CI:** Python 3.11 (`requests`, `pandas`, `numpy`, `scipy`, `shapely`, `matplotlib`, `plotly`, `openpyxl`) triggered via GitHub Actions workflows.

## System architecture

```mermaid
graph TD
    subgraph "Client"
        Browser["Desktop / Mobile Browser"]
        Browser -->|Read live telemetry| FB[("Firebase Realtime DB")]
    end

    subgraph "External sources"
        IMGW(("IMGW-PIB API"))
        NWP(("Ensemble NWP Data"))
    end

    subgraph "GitHub Actions and Python"
        WF_IMGW["fetch-imgw.yml"]
        WF_ENS["generate-ensemble.yml"]
        SCR_IMGW["fetch_imgw_firebase.py"]
        SCR_ENS["pobierz_ensemble.py"]

        WF_IMGW --> SCR_IMGW
        IMGW --> SCR_IMGW
        SCR_IMGW -->|Authenticated write| FB

        WF_ENS --> SCR_ENS
        NWP --> SCR_ENS
        SCR_ENS -->|Update static forecast outputs| Pages["GitHub Pages (app/)"]
    end
```

## Directory layout

```text
.
├── app/                         # Public root deployed to GitHub Pages
│   ├── index.html               # Main SPA shell
│   ├── awiacja.html             # Aviation weather view
│   ├── dwd.html                 # DWD model view
│   ├── admin.html               # Authenticated admin view
│   ├── css/                     # B-Core stylesheets
│   ├── partials/                # Lazy-loaded HTML tabs (calculators, clouds, scales, knowledge)
│   ├── prognoza/                # Ensemble probability scripts and forecast views
│   └── js/
│       ├── alpine/              # Modular Alpine components (calculators, cloud classifier, knowledge, tiles)
│       ├── auth.js              # Firebase Auth handling
│       ├── burze.js             # Storm tracking utilities
│       ├── clouds-data.js       # Cloud taxonomy dataset
│       └── cmm-map.js           # Map helper module
├── .github/
│   ├── scripts/                 # CI scripts (fetch_imgw_firebase.py, fetch_dashboard_links.py)
│   └── workflows/               # fetch-imgw.yml, generate-ensemble.yml, pages.yml
└── index.html                   # Root redirect to app/
```

## Configuration and security

- Static sections (convective calculators such as CAPE/Wmax/DCP, IF-Scale references, cloud identification, and aerology notes) work directly from GitHub Pages with no backend setup.
- Live database writes require `FIREBASE_SECRET` configured in **GitHub Repository Secrets**. Firebase Realtime Database rules reject unauthenticated writes from the client.
- Local private archives and raw spreadsheets stay inside `.private/` (excluded via `.gitignore`).

## Planned work

- Automated alerts when IMGW station wind gusts exceed 110 km/h.
- Integration with archived radar composite imagery.
