# notebooks/

Your training and experiments go here, as notebooks or plain `.py` scripts: exploratory data analysis, train/validation/test splits, classifier training, Optuna searches, W&B logging, style-transfer development, and evaluation.

The app does not import anything from this folder. The connection is through files:

1. Train and tune here, reading data from `../data/`.
2. Save the trained weights and chosen settings to `../student/checkpoints/`.
3. In `../student/engine.py`, load them from `self.checkpoint_dir` and run inference in the `ArtEngine` methods.
4. Run the app from the repository root: `python -m streamlit run student/app.py`.

Keep your W&B API key out of the code. Use `wandb login` or the `WANDB_API_KEY` environment variable.

Your notebooks and scripts are part of the submitted code, so keep them runnable and in a sensible order, for example `01_data_split.ipynb`, `02_analyzer_baseline.ipynb`, `03_analyzer_finetune.ipynb`, and so on.
