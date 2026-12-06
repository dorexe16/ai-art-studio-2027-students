# AI Art Studio 2027 — student starter

Final project for Introduction to Deep Learning. You build three models (a subject classifier, a style-transfer engine, and one extra feature) and plug them into a ready-made web app.

This repository gives you the app and an empty `ArtEngine` class for it to call. It contains no trained models, no training code, and no photo datasets. The full assignment is [`docs/final-project-assignment.pdf`](docs/final-project-assignment.pdf); where this repository and the assignment differ, follow the assignment.

**Submission: 8.1.27** (15.1.27 for Miluim groups).

## Quick start

```text
git clone https://github.com/dorexe16/ai-art-studio-2027-students.git
cd ai-art-studio-2027-students
pip install -r requirements.txt
python -m streamlit run student/app.py
```

Open http://localhost:8501. The app works immediately: every button whose engine method you have not implemented yet shows a "not implemented yet" message instead of crashing. As you implement methods, the corresponding buttons start working.

## What to do

1. **Read** the assignment PDF and [`CHECKLIST.md`](CHECKLIST.md).
2. **Get data.** Choose a dataset and download it into `data/`. [`DATA.md`](DATA.md) lists example datasets for each part.
3. **Train and experiment** in `notebooks/` (notebooks or `.py` scripts): splits, the frozen-backbone baseline, fine-tuning with Optuna, W&B logging, style-transfer tuning, and evaluation. Save trained weights to `student/checkpoints/`.
4. **Connect your models** by implementing the methods marked `TODO(student)` in [`student/engine.py`](student/engine.py). Each method's docstring says what it receives and what it must return. [`student/README.md`](student/README.md) explains how each method maps to the app.
5. **Run the app** and check that every required screen works with your models.
6. **Write the report** (PDF, English) and prepare for the defense.

| Part | Status | Where it shows in the app | Methods in `engine.py` |
| --- | --- | --- | --- |
| 1 Smart Subject Analyzer | required | Subject tab | `analyze_subject` |
| 2 Generative Engine | required | Generate tab | `stylize`, `generate` |
| 3 Feature menu | required: at least one of A–E | Feature panel (sidebar switch) | see `student/README.md` |
| 4 Report and code | required | — | — |

Also fill in `model_card` and `describe_device` for the Models tab and the sidebar.

## Repository layout

```text
README.md            this file: start here
CHECKLIST.md         everything to finish, part by part
DATA.md              where to download datasets and pretrained weights
docs/                the assignment PDF
student/
  app.py             the web app (you normally do not edit it)
  engine.py          ArtEngine: YOUR inference code goes here
  README.md          how each engine method connects to the app
  checkpoints/       your trained weights (not committed to git)
notebooks/           YOUR training, tuning, and experiments
data/                your downloaded datasets (not committed to git)
materials/
  styles/            the 20 paintings the app offers as styles (CC0)
  content/           optional: photos here appear as "sample photos" in the app
requirements.txt     packages the starter and a typical solution use
requirements-TAU-Compute-2026-27-with-tools.txt   the full course environment
```

## Rules

- No API keys or secrets in the code. For W&B, use `wandb login` or the `WANDB_API_KEY` environment variable.
- Do not commit datasets or checkpoints. `data/`, `student/checkpoints/`, `materials/content/`, `outputs/`, `*.pt`, and `*.pth` are already ignored by git.
- The 20 content images for the final style-transfer evaluation must never be used for training, tuning, or method development.

## Environment

The official course environment is `requirements-TAU-Compute-2026-27-with-tools.txt` (CPython 3.14.8, `torch==2.14.1`, `torchvision==0.29.1`). `requirements.txt` is a short subset of it, enough to run the app and a typical solution. The starter app was tested with Python 3.12 and Streamlit 1.67.

To keep `materials/` somewhere else, set the `ART_STUDIO_MATERIALS` environment variable to that folder.
