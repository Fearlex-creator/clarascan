# ClaraScan

**AI-powered Chest X-ray Analyzer**

Modern, fast web application that analyzes chest X-ray images, detects potential findings, shows confidence scores, and overlays bounding boxes — all with a clean clinical-style interface.

[![React](https://img.shields.io/badge/React-19-61DAFB?logo=react)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?logo=vite)](https://vitejs.dev)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

---

### ⚠️ Important Medical Disclaimer

**ClaraScan is a research and educational prototype only.**  
It is **not** a medical device, is **not** FDA/CE approved, and must **never** be used for clinical diagnosis, treatment decisions, or patient care. Always consult qualified medical professionals.

---

## Features

- **Drag & drop upload** — supports common image formats (PNG, JPG) with size validation
- **AI analysis** with confidence scores and severity indicators
- **Visual overlays** — bounding boxes + optional heatmap-style highlighting on the X-ray
- **Interactive findings panel** — click any finding to focus it on the image
- **Confidence visualization** — clean bar charts powered by Recharts
- **Fast feedback** — processing time displayed after each analysis
- **Modern UI** — dark high-contrast viewer + clean light dashboard
- **NVIDIA inference badge** — ready for integration with specialized medical models

## Screenshots

> Add real screenshots here for maximum impact:

| Upload Zone | Analysis View (with overlays) | Findings + Confidence Graph |
|-------------|-------------------------------|-----------------------------|
| ![Upload](docs/upload.png) | ![Analysis](docs/analysis.png) | ![Report](docs/report.png) |

## Tech Stack

- **Frontend**: React 19 + TypeScript + Vite
- **UI**: Tailwind-style utility classes + Lucide icons
- **Charts**: Recharts
- **Architecture**: Clean separation (`components/`, `services/`, `types.ts`)

## Quick Start

### Prerequisites
- Node.js 18+ (recommended 20+)

### Installation

```bash
git clone https://github.com/Fearlex-creator/clarascan.git
cd clarascan
npm install
```

### Environment

Create a `.env.local` file in the root:

```env
GEMINI_API_KEY=your_api_key_here
```

> The project is structured to support multiple providers (currently references Gemini + NVIDIA-style inference service).

### Run

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173)

### Build for production

```bash
npm run build
npm run preview
```

## Project Structure

```
clarascan/
├── components/
│   ├── UploadZone.tsx      # Drag & drop + validation
│   └── AnalysisView.tsx    # Image viewer + findings dashboard
├── services/
│   └── nvidiaService.ts    # Inference service layer
├── types.ts
├── App.tsx
└── ...
```

## How It Works (High Level)

1. User uploads a chest X-ray image
2. The image is sent to the analysis service
3. Results return structured findings (condition, confidence, severity, optional coordinates)
4. The UI renders bounding boxes on the image and a detailed report with charts

## Roadmap

- [ ] Better multi-provider support (OpenAI, local models, NVIDIA NIM/Clara)
- [ ] DICOM support
- [ ] Exportable PDF reports
- [ ] Batch analysis mode
- [ ] Improved explainability (attention maps)
- [ ] Dark/light theme toggle

## Contributing

Pull requests and issues are welcome.  
This project is intentionally kept lightweight so it can evolve quickly.

## License

MIT License — see [LICENSE](LICENSE) for details.

---

**Built by [Fearlex-creator](https://github.com/Fearlex-creator)**  
Open source • Research-oriented • Not for clinical use
```
