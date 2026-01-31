# AQUASENTINEL PRIME
### Orbital Hydro-Spatial Intelligence Network

AquaSentinel Prime is an advanced geospatial intelligence platform designed for real-time monitoring and volumetric analysis of water resources. Leveraging the power of Google Earth Engine (GEE) and Sentinel-2 satellite imagery, it provides critical insights into water body surface area, estimated volume, and seasonal fluctuations.

---

## 📸 Interface Gallery

### 1. The Command Center (Map Interface)
The core operational view. Users can target any water body globally, initiate a live spectral scan, and visualize real-time water masks, bathymetric gradients, and seasonal variance overlays.
![Map Interface](docs/images/map_overview.png)

### 2. Deep Analytics Dashboard
Comprehensive telemetry data including historical volume trends, seasonal fill comparisons (Monsoon vs. Summer), and predictive fill-level confidence scoring.
![Analytics Dashboard](docs/images/analytics_dashboard.png)

### 3. Data Integration & Management
A robust portal for ingesting local geospatial datasets. Supports GeoJSON (Reservoir Boundaries) and CSV/GeoTIFF (Bathymetric Points) to calibrate satellite estimations with ground-truth data.
![Data Data Upload](docs/images/data_upload.png)

### 4. Technical Methodology
Transparent processing pipeline visualization, detailing the journey from raw Sentinel-2 MSI acquisition > Cloud Masking > NDWI Indexing > to Volumetric Modeling.
![Methodology](docs/images/pipeline_methodology.png)

---

## 🚀 Key Features

*   **Real-Time Satellite Acquisition**: Connects directly to Google Earth Engine API to fetch the latest Sentinel-2 L2A imagery (5-day revisit cycle).
*   **Dynamic Volumetric Modeling**: Uses SRTM/NASADEM terrain data to estimate reservoir depth and total volume (MCM) based on surface area.
*   **AI Intelligence Briefs**: Generates tactical text assessments of water stress, drought risk, and resource sustainability based on live data.
*   **Seasonal Comparative Layers**: Visualizes the difference between "Monsoon Maxima", "Winter Stasis", and "Summer Minima" extents.
*   **Local Calibration**: Allows upload of verify bathymetry data to refine the volume-area curves.

## 🛠️ Technology Stack

*   **Frontend**: HTML5, Vanilla JavaScript, Tailwind CSS (Cinematic Dark Mode Design).
*   **Mapping Engine**: Leaflet.js with custom WebGL overlays.
*   **Backend**: Python (Flask) acting as the bridge to Earth Engine.
*   **Geospatial Core**: Google Earth Engine (GEE) Python API (`earthengine-api`).
*   **Data Visualization**: Chart.js for telemetry graphs.

## ⚡ Quick Start

1.  **Clone the Repository**
    ```bash
    git clone https://github.com/Venkateswaran07/AQUASENTINEL-PRIME.git
    cd AQUASENTINEL-PRIME
    ```

2.  **Install Dependencies**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Configure Credentials**
    *   Ensure you have a Google Cloud Project with the Earth Engine API enabled.
    *   Authenticate via CLI (`earthengine authenticate`) or set up a Service Account.

4.  **Launch the Network**
    ```bash
    python server.py
    ```
    Access the interface at `http://localhost:5000`.

---
*Built for the future of water resource security.*
