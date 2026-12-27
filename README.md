# DeepTrace-AI

**Enterprise-grade deepfake detection across image, video, and audio.**





\


> ### Does any of this actually work?
>
> We ran 24 detectors against 411 AI generators to find out. They catch
> **66.2% of fakes**, and only **7% of Sora video**.
>
> That work lives in [**deepsafe-bench**](https://github.com/deepsafehq/deepsafe-bench):
> a benchmark, model zoo and adaptation toolkit, with the full results, the
> evaluation corpus, and a `pip install` that reproduces every number without
> a GPU.
>
> ```bash
> pip install deepsafe-bench
> deepsafe eval --baseline ensemble --modality video
> ```
>
> This repository is the original MIT-licensed detection platform, presented
> here as **DeepTrace-AI**. `deepsafe-bench` is a separate, newer project
> under a non-commercial licence.

---

## Overview

DeepTrace-AI is a modular platform that combines multiple state-of-the-art deepfake detection models into a single ensemble system.

Each model runs in its own Docker container. A central API gateway orchestrates requests, dispatches them to model services, and fuses results using voting, averaging, or a trained stacking meta-learner.

**Add a new model in minutes and retrain the ensemble with one command.**

\<div align="center">
&#x20; \<img src="docs/images/dashboard_1.png" alt="DeepTrace-AI Dashboard" width="90%">
\</div>

## At a Glance

| Component            | Details                     |
| -------------------- | --------------------------- |
| Project              | DeepTrace-AI                |
| Purpose              | Deepfake detection          |
| Supported modalities | Image, video, audio         |
| Backend              | FastAPI                     |
| Frontend             | React + Tailwind            |
| Model deployment     | Docker                      |
| Ensemble methods     | Voting, averaging, stacking |
| Model communication  | HTTP API                    |
| License              | MIT                         |

---

## Architecture

```mermaid
graph TD
    Browser["Browser :8888"] --> Nginx["Nginx + React SPA"]
    Nginx -->|"/api/*"| Gateway["FastAPI Gateway :8000"]

    Gateway --> NPR["NPR :5001<br/>(Image)"]
    Gateway --> UFD["UniversalFakeDetect :5004<br/>(Image)"]
    Gateway --> CEV["CrossEfficientViT :7001<br/>(Video)"]

    NPR --> Ensemble["Meta-Learner<br/>(Stacking / Voting / Average)"]
    UFD --> Ensemble
    CEV --> Ensemble

    Ensemble --> Verdict["Verdict + Confidence"]
```

### How It Works

1. A user submits media through the web dashboard or API.
2. The Nginx server routes API requests to the FastAPI gateway.
3. The gateway reads model registrations from the configuration file.
4. Requests are dispatched to the corresponding model containers.
5. The ensemble combines model predictions using the selected fusion strategy.
6. The system returns a verdict, confidence score, and individual model results.

Every model container exposes two endpoints:

- `GET /health` — Checks model service health.
- `POST /predict` — Runs model inference.

The gateway handles model communication and ensemble orchestration.

---

## Quick Start

### Prerequisites

- Docker
- Git
- Python 3.9

### Installation

```bash
git clone https://github.com/siddharthksah/DeepSafe.git
cd DeepSafe
make start
```

### Access the Application

| URL                                                      | Description                 |
| -------------------------------------------------------- | --------------------------- |
| [http://localhost:8888](http://localhost:8888)           | Web dashboard               |
| [http://localhost:8000/docs](http://localhost:8000/docs) | API documentation (Swagger) |

---

## Active Detection Models

DeepTrace-AI currently integrates the following detection models:

| Model                   | Type  | Port | Description                                              | Source                                                                                                                                                                |
| ----------------------- | ----- | ---: | -------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **NPR Deepfake**        | Image | 5001 | Neural Pattern Recognition for subtle artifact detection | [Paper](https://arxiv.org/abs/2310.14036) / [GitHub](https://github.com/chuangchuangtan/NPR-DeepfakeDetection)                                                        |
| **UniversalFakeDetect** | Image | 5004 | CLIP-based detector that generalizes across generators   | [Paper](https://arxiv.org/abs/2302.10174) / [GitHub](https://github.com/WisconsinAIVision/UniversalFakeDetect)                                                        |
| **Cross-Efficient ViT** | Video | 7001 | EfficientNet + Vision Transformer for video analysis     | [Paper](https://arxiv.org/abs/2107.02612) / [GitHub](https://github.com/davide-coccomini/Combining-EfficientNet-and-Vision-Transformers-for-Video-Deepfake-Detection) |

All model weights are mirrored on [Hugging Face](https://huggingface.co/siddharthksah/deepsafe-weights) for resilience.

---

## Ensemble Methods

The API gateway supports three prediction-fusion strategies:

| Method       | How It Works                                                            |
| ------------ | ----------------------------------------------------------------------- |
| **Voting**   | Uses majority voting across model predictions.                          |
| **Average**  | Calculates the mean of model probability scores.                        |
| **Stacking** | Uses a trained meta-learner (LightGBM, XGBoost, etc.) on model outputs. |

Stacking uses pre-trained artifacts stored in:

```text
api/meta_model_artifacts/
```

Retrain the ensemble whenever needed:

```bash
make retrain MEDIA_TYPE=image
```

---

## Adding a New Detection Model

DeepTrace-AI includes an SDK that handles:

- HTTP serving
- Health checks
- Lazy loading
- Thread safety

This allows developers to focus on implementing inference logic instead of building the serving infrastructure.

### Automated Model Registration

```bash
# Register a model and generate its scaffold
make add-model NAME=my_detector MEDIA_TYPE=image PORT=5008

# Implement inference logic
# models/image/my_detector/detector.py

# Build and start services
make start

# Retrain the ensemble
make retrain MEDIA_TYPE=image
```

### Example Model Implementation

```python
# models/image/my_detector/detector.py

import torch
from deepsafe_sdk import ImageModel, PredictionResult

class MyDetector(ImageModel):
    def load(self):
        self.model = torch.load(self.weights_path("weights/model.pth"))
        self.model.eval()

    def predict(self, input_data: str, threshold: float) -> PredictionResult:
        image = self.decode_image(input_data)
        prob = self.run_inference(image)
        return self.make_result(probability=prob, threshold=threshold)
```

For the complete integration guide, see [docs/adding-a-model.md](docs/adding-a-model.md).

---

## Retraining the Ensemble

After adding or removing models, retrain the stacking meta-learner.

### Full Training Pipeline

```bash
make retrain MEDIA_TYPE=image
```

### Hyperparameter Optimization with Optuna

```bash
make retrain MEDIA_TYPE=image OPTIMIZER=optuna TRIALS=100
```

### Retrain Using Existing Features

```bash
make eval MEDIA_TYPE=image
```

### Training Pipeline

The pipeline:

1. Health-checks all active models.
2. Generates a feature matrix using the benchmark dataset.
3. Trains eight classifiers:
   - Logistic Regression
   - Random Forest
   - Gradient Boosting Machine
   - Support Vector Machine
   - K-Nearest Neighbors
   - Naive Bayes
   - XGBoost
   - LightGBM
4. Selects and deploys the best-performing classifier.

The benchmark dataset is available on [Hugging Face](https://huggingface.co/datasets/siddharthksah/DeepSafe-benchmark).

---

## Benchmark Dataset

A balanced multimodal benchmark is available on [Hugging Face](https://huggingface.co/datasets/siddharthksah/DeepSafe-benchmark).

| Modality |  Real |  Fake | Total | Generators                                                                                                  |
| -------- | ----: | ----: | ----: | ----------------------------------------------------------------------------------------------------------- |
| Images   | 2,000 | 2,000 | 4,000 | DALL-E 2/3, Midjourney v5/6/7, Stable Diffusion 1.x/2/3/XL, Flux, GPT Image, Grok, Imagen 3/4, and 20+ more |
| Audio    | 1,000 | 1,000 | 2,000 | HiFiGAN, MelGAN, WaveGlow, Tacotron, ASVspoof attacks, Neural Codec, and 20+ more                           |
| Video    |   100 |   100 |   200 | Sora, Gen-2, Moonvalley, LaVie, ModelScope, LAVDF manipulations, and 10+ more                               |

---

## API Reference

DeepTrace-AI exposes REST API endpoints for media prediction, file-based detection, and authentication.

### 1. Predict Using JSON

```bash
curl -X POST http://localhost:8000/predict \
  -H "Content-Type: application/json" \
  -d '{"media_type": "image", "image_data": "<base64>", "ensemble_method": "voting"}'
```

### 2. Detect Using File Upload

```bash
curl -X POST http://localhost:8000/detect \
  -F "file=@photo.jpg" \
  -F "ensemble_method=stacking"
```

### 3. Example Response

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

**Use the token for protected endpoints:**

```bash
curl -H "Authorization: Bearer <token>" \
  http://localhost:8000/history
```

Protected endpoints include `/history` and `/users/me`.

---

## Available Commands

| Command          | Description                       |
| ---------------- | --------------------------------- |
| `make help`      | Show all available commands       |
| `make start`     | Start all services                |
| `make stop`      | Stop all services                 |
| `make health`    | Check model service health        |
| `make test`      | Run system tests                  |
| `make lint`      | Run linters (Black + Flake8)      |
| `make add-model` | Register a new detection model    |
| `make retrain`   | Retrain the ensemble meta-learner |
| `make eval`      | Retrain using existing features   |
| `make clean`     | Remove containers and caches      |

---

## Project Structure

```text
DeepTrace-AI/
├── api/                            # FastAPI gateway
│   ├── main.py                     # API routes, ensemble logic, authentication
│   ├── database.py                 # SQLAlchemy models (analysis history)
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

## UI Preview

\<div align="center">   \<img src="docs/images/login.png" alt="DeepTrace-AI Login" width="45%">   \<img src="docs/images/dashboard_2.png" alt="DeepTrace-AI Analysis Dashboard" width="45%">   \<img src="docs/images/dashboard_3.png" alt="DeepTrace-AI Detection Results" width="45%"> \</div>

---

## Security and Limitations

- Detection results are based on the predictions of the integrated models and the selected ensemble strategy.
- Confidence scores represent model outputs and should not be interpreted as guaranteed proof that media is authentic or manipulated.
- Detection performance can vary across generators, media types, and unseen manipulation techniques.
- The benchmark results describe the evaluated dataset and should not be treated as a guarantee of real-world detection accuracy.

---

## Contributing

Contributions are welcome.

Before contributing, please review:

- [Contributing Guidelines](CONTRIBUTING.md)
- [Code of Conduct](CODE_OF_CONDUCT.md)

One of the easiest ways to contribute is by integrating a new detection model.

See the [Adding a Model Guide](docs/adding-a-model.md) for instructions.

---

## License

DeepTrace-AI is distributed under the **MIT License**.

See the [LICENSE](LICENSE) file for details.

---

## Credits and Acknowledgements

DeepTrace-AI integrates open-source research and detection models from the following projects:

- **NPR Deepfake** — Chuangchuang Tan et al. ([GitHub](https://github.com/chuangchuangtan/NPR-DeepfakeDetection))
- **UniversalFakeDetect** — Utkarsh Ojha, Yuheng Li, Yong Jae Lee ([GitHub](https://github.com/WisconsinAIVision/UniversalFakeDetect))
- **Cross-Efficient ViT** — Davide Coccomini et al. ([GitHub](https://github.com/davide-coccomini/Combining-EfficientNet-and-Vision-Transformers-for-Video-Deepfake-Detection))
- **CLIP** — Alec Radford et al., OpenAI ([GitHub](https://github.com/openai/CLIP))

We acknowledge the researchers and open-source communities whose work contributes to deepfake detection research.

---

## Citation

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

## Developer

**Aliza Malik**
