# 🔍 DeepTrace-AI

**Enterprise-grade deepfake detection across image, video, and audio.**

React Dashboard · FastAPI Gateway · Dockerized Detection Models · Ensemble Learning · REST API

![Python](https://img.shields.io/badge/Python-3.9-blue)
![Docker](https://img.shields.io/badge/Docker-Ready-blue)
![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688)
![React](https://img.shields.io/badge/React-Frontend-61DAFB)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)
![Hugging Face](https://img.shields.io/badge/HuggingFace-Dataset-orange)

**Overview · Features · Architecture · Models · Ensemble · Setup · API · Security**

> **Important**
>
> DeepTrace-AI is a modular deepfake detection platform that combines multiple detection models through a centralized API gateway. Its detection results depend on the available models, evaluation data, and selected ensemble strategy. Model confidence scores should not be treated as guaranteed proof of authenticity or manipulation.

---

## 🌐 Overview

DeepTrace-AI is a modular deepfake detection platform designed to identify AI-generated and manipulated media across images, videos, and audio.

The platform integrates multiple detection models into a unified ensemble system. Each model runs inside its own Docker container, while a central FastAPI gateway manages requests, communicates with model services, and combines predictions.

The system supports three ensemble strategies:

- **Voting:** Combines predictions through majority voting.
- **Average:** Calculates the mean of model probability scores.
- **Stacking:** Uses a trained meta-learner to combine model outputs.

The architecture makes it possible to integrate additional detection models without rebuilding the entire platform.

> ### Does deepfake detection actually work?
>
> The associated benchmark evaluates 24 detectors against 411 AI generators. The reported results show that detectors catch **66.2% of fakes**, but only **7% of Sora video**.
>
> The evaluation work is available through [deepsafe-bench](https://github.com/deepsafehq/deepsafe-bench), a separate benchmark, model zoo, and adaptation toolkit.
>
> ```bash
> pip install deepsafe-bench
> deepsafe eval --baseline ensemble --modality video
> ```
>
> **Project distinction:** DeepTrace-AI is the original MIT-licensed detection platform. `deepsafe-bench` is a separate project distributed under a non-commercial licence.

## ✨ At a glance

| Capability | Current implementation |
|---|---|
| Media detection | Image, video, and audio-oriented platform |
| Detection architecture | Multiple independent model containers |
| API gateway | FastAPI |
| Frontend | React + Tailwind dashboard |
| Model communication | HTTP endpoints |
| Model health monitoring | `GET /health` |
| Prediction endpoint | `POST /predict` |
| Ensemble strategies | Voting, average, stacking |
| Meta-learner | LightGBM, XGBoost, and other classifiers |
| Model integration | SDK and automated model registration |
| Deployment | Docker Compose |
| Authentication | Registration and JWT login endpoints |
| Dataset | Multimodal Hugging Face benchmark |
| License | MIT |

## 🚀 Core capabilities

- 🖼️ **Image deepfake detection:** Integrates NPR Deepfake and UniversalFakeDetect.
- 🎥 **Video deepfake detection:** Integrates Cross-Efficient Vision Transformer.
- 🎧 **Multimodal platform:** Provides an architecture and benchmark covering images, audio, and video.
- 🧠 **Ensemble intelligence:** Combines predictions through voting, averaging, or stacking.
- 📊 **Confidence-based results:** Returns verdicts, confidence scores, and individual model predictions.
- 🐳 **Containerized models:** Runs detection models independently using Docker.
- 🔌 **Centralized API gateway:** Routes requests to registered model services.
- 🧩 **Model integration SDK:** Provides shared serving functionality, health checks, lazy loading, and thread safety.
- 🔄 **Automated retraining:** Generates model features and trains a meta-learner.
- 🔐 **User authentication:** Provides registration, JWT login, and protected endpoints.
- 📈 **Model monitoring:** Supports health checks for active model services.

## 🖼️ Visual product tour

### 📊 Detection dashboard

The dashboard provides the main interface for interacting with the DeepTrace-AI detection platform.

<div align="center">
  <img src="docs/images/dashboard_1.png" alt="DeepTrace-AI Dashboard" width="90%">
</div>

### 🔐 Login interface

<div align="center">
  <img src="docs/images/login.png" alt="DeepTrace-AI Login" width="80%">
</div>

### 📁 Media analysis and results

<div align="center">
  <img src="docs/images/dashboard_2.png" alt="DeepTrace-AI Media Analysis" width="80%">
  <img src="docs/images/dashboard_3.png" alt="DeepTrace-AI Detection Results" width="80%">
</div>

---

## 🏗️ System architecture

DeepTrace-AI uses a microservice-oriented architecture in which detection models operate independently and communicate with a centralized FastAPI gateway.

| Layer | Responsibility |
|---|---|
| React Dashboard | User interface, media submission, and result presentation |
| Nginx | Serves the frontend and routes API requests |
| FastAPI Gateway | Request handling, model orchestration, and ensemble logic |
| Detection Containers | Execute individual image and video detection models |
| Model SDK | Shared model interfaces, serving, and health checks |
| Meta-Learner | Combines model outputs using trained classifiers |
| Configuration | Stores model registrations and service information |
| Docker Compose | Coordinates application and model services |

### 🔄 Detection workflow

```text
       User submits media
               │
               ▼
       React Dashboard
               │
               ▼
          Nginx Server
               │
               ▼
       FastAPI API Gateway
               │
        Model Configuration
               │
       ┌───────┼────────┐
       ▼       ▼        ▼
      NPR     UFD      CEV
       │       │        │
       └───────┼────────┘
               ▼
        Ensemble System
               │
      ┌────────┼────────┐
      ▼        ▼        ▼
    Voting  Average  Stacking
      │        │        │
      └────────┼────────┘
               ▼
       Verdict + Confidence
               │
               ▼
        Dashboard / API
```

### 🧠 Model service lifecycle

Every registered detection model exposes two standard endpoints:

| Endpoint | Purpose |
|---|---|
| `GET /health` | Checks whether the model service is healthy |
| `POST /predict` | Receives input and returns a prediction |

The gateway reads the model registry from `config/deepsafe_config.json` and coordinates communication with the registered services.

---

## 🧩 Active detection models

DeepTrace-AI currently integrates the following detection models:

| Model | Modality | Port | Detection approach |
|---|---|---:|---|
| **NPR Deepfake** | Image | 5001 | Neural Pattern Recognition for subtle artifact detection |
| **UniversalFakeDetect** | Image | 5004 | CLIP-based detector designed to generalize across generators |
| **Cross-Efficient ViT** | Video | 7001 | Combines EfficientNet and Vision Transformer architectures |

### 📚 Research and model references

**NPR Deepfake**

- Paper: [Neural Pattern Recognition](https://arxiv.org/abs/2310.14036)
- Source: [NPR-DeepfakeDetection](https://github.com/chuangchuangtan/NPR-DeepfakeDetection)

**UniversalFakeDetect**

- Paper: [Towards Universal Fake Image Detectors](https://arxiv.org/abs/2302.10174)
- Source: [UniversalFakeDetect](https://github.com/WisconsinAIVision/UniversalFakeDetect)

**Cross-Efficient ViT**

- Paper: [Combining EfficientNet and Vision Transformers for Video Deepfake Detection](https://arxiv.org/abs/2107.02612)
- Source: [Cross-Efficient ViT](https://github.com/davide-coccomini/Combining-EfficientNet-and-Vision-Transformers-for-Video-Deepfake-Detection)

All model weights are mirrored on [Hugging Face](https://huggingface.co/siddharthksah/deepsafe-weights).

## 🧠 Ensemble methods

The API gateway supports three strategies for combining model predictions.

| Method | How it works |
|---|---|
| **Voting** | Selects the majority prediction across active models |
| **Average** | Calculates the mean of model probability scores |
| **Stacking** | Uses a trained meta-learner to combine model outputs |

### Stacking architecture

The stacking approach uses pre-trained artifacts stored in:

```text
api/meta_model_artifacts/
```

The retraining pipeline can train and select a suitable classifier from eight algorithms:

1. Logistic Regression
2. Random Forest
3. Gradient Boosting Machine
4. Support Vector Machine
5. K-Nearest Neighbors
6. Naive Bayes
7. XGBoost
8. LightGBM

### Retrain the ensemble

```bash
# Run the full training pipeline
make retrain MEDIA_TYPE=image

# Optimize hyperparameters using Optuna
make retrain MEDIA_TYPE=image OPTIMIZER=optuna TRIALS=100

# Retrain using existing features
make eval MEDIA_TYPE=image
```

The pipeline health-checks active models, generates a feature matrix from the benchmark dataset, trains classifiers, and deploys the best-performing model.

---

## 🧾 Benchmark dataset

DeepTrace-AI is associated with a balanced multimodal benchmark dataset available on [Hugging Face](https://huggingface.co/datasets/siddharthksah/DeepSafe-benchmark).

| Modality | Real | Fake | Total | Generator coverage |
|---|---:|---:|---:|---|
| Images | 2,000 | 2,000 | 4,000 | DALL-E 2/3, Midjourney v5/6/7, Stable Diffusion, Flux, GPT Image, Grok, Imagen 3/4, and 20+ more |
| Audio | 1,000 | 1,000 | 2,000 | HiFiGAN, MelGAN, WaveGlow, Tacotron, ASVspoof attacks, Neural Codec, and 20+ more |
| Video | 100 | 100 | 200 | Sora, Gen-2, Moonvalley, LaVie, ModelScope, LAVDF manipulations, and 10+ more |

The benchmark provides evaluation data for comparing detection approaches across different media types and AI generators.

---

## 📡 API reference

The FastAPI gateway provides endpoints for prediction, file-based detection, and authentication.

API documentation is available through Swagger:

`http://localhost:8000/docs`

### 1. Predict using JSON

```bash
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"media_type": "image", "image_data": "<base64>", "ensemble_method": "voting"}'
```

### 2. Detect using file upload

```bash
curl -X POST http://localhost:8000/detect \
  -F "file=@photo.jpg" \
  -F "ensemble_method=stacking"
```

### 3. Example response

```json
{
  "verdict": "fake",
  "confidence_in_verdict": 0.92,
  "ensemble_score_is_fake": 0.92,
  "ensemble_method_used": "stacking",
  "model_results": {
    "npr_deepfakedetection": {
      "probability": 1.0,
      "class": "fake"
    },
    "universalfakedetect": {
      "probability": 0.85,
      "class": "fake"
    }
  }
}
```

### 4. Authentication

**Register an account:**

```bash
curl -X POST http://localhost:8000/register \
  -d "username=user&password=pass"
```

**Login and receive a JWT:**

```bash
curl -X POST http://localhost:8000/token \
  -d "username=user&password=pass"
```

**Access protected endpoints:**

```bash
curl -H "Authorization: Bearer <token>" \
  http://localhost:8000/history
```

Protected endpoints include `/history` and `/users/me`.

---

## 🧰 Technology stack

| Area | Technology |
|---|---|
| Backend | Python, FastAPI |
| Frontend | React, Tailwind CSS |
| Web server | Nginx |
| Model deployment | Docker, Docker Compose |
| Model SDK | Custom DeepTrace model SDK |
| Image detection | NPR Deepfake, UniversalFakeDetect |
| Video detection | Cross-Efficient ViT |
| Machine learning | LightGBM, XGBoost, Scikit-learn classifiers |
| Deep learning | PyTorch |
| API communication | HTTP, REST |
| Authentication | JWT |
| Dataset hosting | Hugging Face |
| Development automation | Makefile |

---

## 📁 Project structure

```text
DeepTrace-AI/
├── api/                            # FastAPI gateway
│   ├── main.py                     # API routes, ensemble logic, authentication
│   ├── database.py                 # SQLAlchemy models and analysis history
│   └── meta_model_artifacts/       # Deployed meta-learner weights
│
├── sdk/                            # Shared model SDK
│   └── deepsafe_sdk/               # ImageModel, VideoModel, AudioModel
│
├── models/
│   ├── image/
│   │   ├── npr_deepfakedetection/
│   │   └── universalfakedetect/
│   └── video/
│       └── cross_efficient_vit/
│
├── frontend/                       # React + Tailwind dashboard
│
├── config/
│   └── deepsafe_config.json        # Model registry
│
├── scripts/
│   ├── add_model.py                # Model integration CLI
│   ├── retrain_pipeline.py         # Ensemble retraining pipeline
│   └── health_check.py             # Service health checker
│
├── meta_feature_generator.py       # Meta-feature dataset builder
├── train_meta_learner_advanced.py  # Meta-learner training suite
├── docker-compose.yml
└── Makefile
```

---

## ⚙️ Local setup

### Prerequisites

- Git
- Docker and Docker Compose
- Python 3.9
- A system capable of running the configured Docker services

### 1. Clone the repository

```bash
git clone https://github.com/siddharthksah/DeepSafe.git
cd DeepSafe
```

### 2. Start the application

```bash
make start
```

The Makefile coordinates the application services.

### 3. Access the dashboard

Open:

```text
http://localhost:8888
```

### 4. Access API documentation

Open:

```text
http://localhost:8000/docs
```

> **Note**
>
> The original source repository is still hosted at `siddharthksah/DeepSafe`. The project name and documentation presentation have been updated to DeepTrace-AI; the repository URL and internal configuration names remain unchanged until the underlying project is renamed.

---

## 🧪 Usage workflow

### 🔍 1. Access the platform

- Start the application using `make start`.
- Open the web dashboard.
- Use the available interface to submit media for analysis.

### 🖼️ 2. Submit media for detection

- Select the media you want to analyze.
- Submit the request through the dashboard or API.
- The gateway routes the request to the corresponding registered model services.

### 🧠 3. Combine model predictions

Select an available ensemble strategy:

- Voting
- Average
- Stacking

The gateway combines the individual model predictions according to the selected method.

### 📊 4. Review detection results

The API response includes:

- Overall verdict
- Confidence in the verdict
- Ensemble score
- Ensemble method used
- Individual model results

### ➕ 5. Integrate a new detection model

Register a model through the Makefile:

```bash
make add-model NAME=my_detector MEDIA_TYPE=image PORT=5008
```

Implement its inference logic in:

```text
models/image/my_detector/detector.py
```

Then build and start services and retrain the ensemble:

```bash
make start
make retrain MEDIA_TYPE=image
```

See the complete [Adding a Model Guide](docs/adding-a-model.md).

---

## 🔒 Security & implementation boundaries

### What the platform provides

- Independent Docker containers for detection models.
- Centralized request orchestration through FastAPI.
- Health-check endpoints for model services.
- Multiple ensemble strategies for combining predictions.
- JWT-based authentication endpoints.
- A model SDK with shared serving functionality.
- A benchmark dataset for evaluating detection performance.

### Important limitations

- **Detection accuracy:** Model performance varies across media types, AI generators, and manipulation techniques.
- **False predictions:** A detection result is not guaranteed to be correct. Confidence scores should not be interpreted as certainty.
- **Model coverage:** The active model list does not represent every available deepfake detection technique.
- **Benchmark limitations:** Reported benchmark performance reflects the evaluated dataset and does not guarantee real-world performance.
- **Model security:** Model weights and external model dependencies should be reviewed before deployment.
- **API security:** Authentication, authorization, input validation, and rate limiting should be reviewed before exposing the service publicly.
- **Deployment security:** Docker services, secrets, and network configurations require appropriate production hardening.

---

## 🧭 Production roadmap

Potential areas for further development include:

- Expand the active detection model collection.
- Integrate additional audio and video detection models.
- Improve generalization across newly released AI generators.
- Expand benchmark evaluation and model comparison.
- Improve ensemble optimization and model selection.
- Strengthen API security and access controls.
- Improve monitoring and service observability.
- Optimize model inference and container resource usage.
- Add broader automated integration and performance testing.

---

## 🤝 Contributing

Contributions are welcome.

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Implement your changes.
4. Test the affected functionality.
5. Commit your changes:

   ```bash
   git commit -m "Add your feature"
   ```

6. Push your branch and open a pull request.

One of the most useful contributions is integrating a new detection model.

See [docs/adding-a-model.md](docs/adding-a-model.md) for the model integration guide.

---

## 📚 Credits, research & license

DeepTrace-AI integrates open-source research and detection approaches from:

- **NPR Deepfake** — Chuangchuang Tan et al. ([GitHub](https://github.com/chuangchuangtan/NPR-DeepfakeDetection))
- **UniversalFakeDetect** — Utkarsh Ojha, Yuheng Li, Yong Jae Lee ([GitHub](https://github.com/WisconsinAIVision/UniversalFakeDetect))
- **Cross-Efficient ViT** — Davide Coccomini et al. ([GitHub](https://github.com/davide-coccomini/Combining-EfficientNet-and-Vision-Transformers-for-Video-Deepfake-Detection))
- **CLIP** — Alec Radford et al., OpenAI ([GitHub](https://github.com/openai/CLIP))

We acknowledge the researchers and open-source communities whose work contributes to deepfake detection research.

**License:** MIT License.

See the [LICENSE](LICENSE) file for details.

### Citation

```bibtex
@misc{deepsafe,
  author = {Siddharth Kumar},
  title = {DeepTrace-AI: Enterprise-Grade Deepfake Detection Platform},
  year = {2025},
  publisher = {GitHub},
  url = {https://github.com/siddharthksah/DeepSafe}
}
```

---

## 👩‍💻 Developer

**Aliza Malik**

DeepTrace-AI — Deepfake Detection Platform

---

⭐ If you find this project useful, consider starring the repository.

**Built with Python, React, FastAPI, Docker, and machine learning.**
