# Checklist

Use this to track your work. The assignment is `docs/final-project-assignment.pdf`; where this list and the assignment differ, follow the assignment.

Submission date: 8.1.27 (15.1.27 for Miluim groups).

## Part 1 — Smart Subject Analyzer (required)

- [ ] Choose a labeled dataset and a classification task that leaves room for improvement through fine-tuning.
- [ ] Split it into train, validation, and test sets. Keep duplicates and related versions of the same image in one split. Record the source, class distribution, and split sizes.
- [ ] Baseline: freeze a pretrained backbone (for example VGG or ResNet) and train only the classification head. Evaluate it on the validation set. If it is already near perfect, revisit the dataset or task before fine-tuning.
- [ ] Fine-tune: unfreeze at least one backbone block and train it with the head. Tune hyperparameters such as learning rate and batch size with Optuna.
- [ ] Log the configuration and training and validation metrics of both models in W&B.
- [ ] Select the final configuration on validation, then compare it with the baseline on the same held-out test set.
- [ ] Implement at least one analyzer extension and compare it with a suitable baseline.
- [ ] Connect `analyze_subject`; the Subject tab shows your final model's prediction.

## Part 2 — Generative Engine (required)

- [ ] Implement Gatys style transfer with PyTorch hooks, content loss, and Gram-matrix style loss, with the backbone frozen.
- [ ] Fix a small development set of content/style pairs. Reserve separate content images for the final evaluation.
- [ ] Tune one shared baseline by visual inspection (content and style weights; optionally layers). Document resolution, initialization, and optimization steps, and show how your choices changed the results.
- [ ] Train or fine-tune a classifier and use it to improve the pipeline. A search such as Optuna is allowed but not required.
- [ ] Freeze the baseline, the classifier, and the enhancement procedure before the final evaluation. Only automatic adjustments defined during development may vary per image.
- [ ] Evaluate on your own 20 content images that were never used for classifier training, tuning, or method development, with at least 5 different paintings, at the same resolution for both methods. Report any extra computation.
- [ ] Connect `stylize` and `generate`; the Generate tab runs your final improved pipeline.

## Part 3 — Feature menu (required)

Part 3 is required. Implement at least one feature from the menu. Additional features are optional. You may leave unselected features as placeholders.

- [ ] Implement at least one of A, B, C, D, or an approved E. Keep its evaluation data separate, compare with a suitable baseline, and show successes and failures.
- [ ] Connect it to its Feature panel and list it in `model_card()["features"]`.

## The app

- [ ] `model_card` and `describe_device` describe what is actually running.
- [ ] `self.style_policy` holds your chosen baseline, not the placeholder.
- [ ] From a fresh clone plus your checkpoints, `python -m streamlit run student/app.py` starts and the Subject tab, the Generate tab, and your Feature panel all work.

## Part 4 — Report and submission

- [ ] A PDF report in English that covers Parts 1–3 and contains all results, figures, and visual comparisons. W&B links are optional extras.
- [ ] Part 1: dataset, splits, transforms, model, the frozen-backbone versus fine-tuned comparison on the same test set, the Optuna search, W&B curves for both models, and the extension.
- [ ] Part 2: implementation, losses, layers, baseline tuning, the classifier's role, which settings are shared and which are chosen automatically, and the baseline versus enhanced comparison.
- [ ] Part 3: data, implementation, training, baseline comparison, successes, failures, and limitations.
- [ ] Visual appendix: for each of the 20 content images, the content image, the style reference, and the baseline and enhanced outputs side by side.
- [ ] Code as `.py` scripts or `.ipynb` notebooks. No API keys or secrets in the code.
- [ ] Prepare for the project defense (50% of the grade).
