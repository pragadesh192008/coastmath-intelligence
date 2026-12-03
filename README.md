# CoastMath Intelligence

**An Integrated Fourier-Based Coastal Wave Analysis, Mathematical Learning and Community Awareness Platform.**

## Project Structure
- `backend/` — Rust + Axum + Tokio + RustFFT + Rayon + Nalgebra computational REST API (`http://localhost:8080/api/v1`)
- `frontend/` — React + Strict TypeScript (`strict: true`) + Vite + Tailwind CSS + Plotly.js + D3.js + TanStack Query
- `datasets/samples/` — Simulated Indian coastal wave records and a pure-harmonic verification CSV
- `docs/` — Architecture, mathematical methodology, and API reference

## Quick Start

### 1. Start the Rust Computational Backend
```bash
cd backend
cargo test
cargo run
```
The API listens on `http://localhost:8080/api/v1` with OpenAPI 3.0 docs at `http://localhost:8080/api/v1/openapi.json`.

### 2. Start the React + TypeScript Frontend
```bash
cd frontend
npm install
npm run typecheck
npm run dev
```
Open `http://localhost:5173`.
