# `student/` — the app and your engine

| File | You edit it? | What it is |
| --- | --- | --- |
| `engine.py` | **yes** | `ArtEngine`. Load your trained models in `__init__` and implement the methods marked `TODO(student)`. |
| `app.py` | normally no | The Streamlit app. It calls `ArtEngine` and displays what each method returns. |
| `checkpoints/` | yes | Put your saved weights and settings here; `engine.py` loads them from `self.checkpoint_dir`. Ignored by git. |
| `outputs/` | no | Created by the app (Feature A saves to `outputs/gallery/`). Ignored by git. |

Train in `../notebooks/`, not here. `engine.py` should only load saved results and run inference. Run the app from the repository root:

```text
python -m streamlit run student/app.py
```

To upload a photo, use the uploader in each tab. Photos you put in `../materials/content/` also appear behind a "Use a sample photo" button.

## How the app handles your methods

- If a method raises `NotImplementedError`, the app shows a "not implemented yet" message. You can implement methods one at a time.
- If it raises `ValueError("...")`, the app shows your message as a warning. Use this for bad input such as an empty prompt.
- Any other exception shows the full traceback in the page, which helps with debugging.
- Each result is stored with the photo, painting, and settings that produced it. Changing any of them clears the old result, so the screen never shows a stale image.

The return keys of every method are documented in its docstring in `engine.py`.

## Parts 1 and 2 (required)

| Screen | Method | What it has to do |
| --- | --- | --- |
| Subject | `analyze_subject(image)` | Run your saved classifier and return the predicted class and a confidence. |
| Generate | `stylize(...)` | One Gatys transfer with the weights set in the sidebar. Use it to explore weights by eye. |
| Generate | `generate(..., mode="baseline")` | One transfer with the baseline settings you chose by visual inspection. |
| Generate | `generate(..., mode="enhanced")` | Your classifier-guided improvement of that baseline. This is the main Generate button. |
| Models tab | `model_card()` | Name the checkpoints and methods that are actually running, including your Part 3 feature. |
| Sidebar | `describe_device()` | One line such as `cuda — RTX 4090 (24 GiB)`. |

- **Subject output.** Class names come from your own dataset. The default display is one label with a confidence. For a multi-label or hierarchical extension, return the optional `labels` or `hierarchy` keys described in the docstring.
- **Baseline settings.** Replace the placeholder `self.style_policy` in `__init__` with the baseline you chose. The sidebar weight fields start at placeholder numbers, not tuned values.
- **Search.** If your enhancement runs a search (for example Optuna), set `style_policy["enhancement"]["uses_search"] = True`. The sidebar then shows a **Search trials** control and passes `trials=` to `generate`. A search is allowed but not required.
- **Final evaluation.** Freeze the baseline, the classifier, and the enhancement procedure first. Only automatic adjustments that your method makes, and that you defined during development, may vary per image.

## Part 3: feature menu (implement at least one)

Choose the panel with the **Feature** switch in the sidebar. Features you do not implement can stay as placeholders.

| Feature | Methods | What the panel does |
| --- | --- | --- |
| A Compact Gallery | `encode_image(image, source)`, `decode_image(item)` | Encodes a photo with your autoencoder and saves it to `outputs/gallery/`. The panel compares the saved file's real size with the original file's size, loads saved items back, and can send a reconstruction to the Generate tab. |
| B Semantic Curator | `match_style(prompt, k)` | Ranks the paintings for a text description (no photo needed). The user picks one and generates with it. |
| C Vibe Matcher | `match_vibe(journal)` | Classifies a journal note's sentiment and maps it to a fixed painting, then generates with it. |
| D Style Advisor | `advise_styles(image, k)` | Ranks paintings for a photo without running style transfer. The user picks one and sends it to the Generate tab. |
| E Your own feature | `custom_feature(image, note)` | Only after your proposal is approved. |

Features B, C, and D only choose a painting (a key of `engine.style_by_file`). The app then calls your `generate` with it, so there is one generation path.

List every feature you implement in `model_card()["features"]`.
