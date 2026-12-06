# Data

This repository does not include photo datasets. Choose and download the data for your task yourself. The assignment asks you to select a labeled dataset, split it into train, validation, and test sets, and record its source, class distribution, and split sizes. For the final style-transfer evaluation, choose your own 20 content images that were never used for training, tuning, or method development.

The only bundled images are the 20 paintings in `materials/styles/`, which the UI needs for its gallery. They are public-domain artworks from the [Art Institute of Chicago open access collection](https://www.artic.edu/open-access/open-access-images), released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Each entry in `materials/styles/manifest.json` links to its artwork page. You may replace or extend the gallery.

## Where to get data

These are examples, not requirements. Read each dataset's license and terms before you use it, and cite it in your report. Download into `data/`; git ignores its contents, so datasets are never committed.

### Subject classification (Part 1)

| Dataset | What it offers | Fits extensions such as |
| --- | --- | --- |
| [Oxford-IIIT Pet](https://www.robots.ox.ac.uk/~vgg/data/pets/) | 37 cat and dog breeds, about 7,400 images | fine-grained, hierarchical (species → breed) |
| [Stanford Dogs](http://vision.stanford.edu/aditya86/ImageNetDogs/) | 120 dog breeds from ImageNet | fine-grained, class imbalance |
| [Caltech-UCSD Birds-200-2011](https://www.vision.caltech.edu/datasets/cub_200_2011/) | 200 bird species with attributes | fine-grained, hierarchical |
| [Places365](http://places2.csail.mit.edu/) | 365 scene categories, indoor and outdoor | landscape vs. architecture subjects, hierarchical |
| [Intel Image Classification](https://www.kaggle.com/datasets/puneet6060/intel-image-classification) | 6 natural and urban scene classes | robustness, cross-dataset adaptation |
| [Food-101](https://data.vision.ee.ethz.ch/cvl/datasets_extra/food-101/) | 101 food categories | fine-grained, image quality |
| [COCO](https://cocodataset.org/) | everyday scenes with object labels | multi-label |
| [Open Images](https://storage.googleapis.com/openimages/web/index.html) | millions of images with image-level labels | multi-label, class imbalance |
| [Google Landmarks v2](https://github.com/cvdfoundation/google-landmark) | photos of specific landmarks | instance recognition |
| [Hugging Face image datasets](https://huggingface.co/datasets?task_categories=task_categories:image-classification) | searchable catalog; load with `datasets.load_dataset` | many tasks |

If the frozen-backbone baseline is already near perfect on the validation set, choose a harder dataset or task before fine-tuning.

### Style transfer (Part 2)

- **Paintings:** [WikiArt on Kaggle](https://www.kaggle.com/datasets/steubk/wikiart) (folder `Post_Impressionism/`), the [Art Institute of Chicago API](https://api.artic.edu/docs/), or [The Met open access](https://www.metmuseum.org/hubs/open-access). Prefer images with explicit public-domain or CC0 terms.
- **Content photos:** your own photos are encouraged. Openly licensed photos are available from [Wikimedia Commons](https://commons.wikimedia.org/) (check each file's license).

### Feature menu (Part 3)

| Feature | Example data |
| --- | --- |
| A Compact Gallery | any photo collection, for example the content photos above or [DIV2K](https://data.vision.ee.ethz.ch/cvl/DIV2K/) |
| B Semantic Curator | the painting gallery plus your own text queries with relevance judgments |
| C Vibe Matcher | [GoEmotions](https://huggingface.co/datasets/google-research-datasets/go_emotions), [dair-ai/emotion](https://huggingface.co/datasets/dair-ai/emotion), or [SST-2](https://huggingface.co/datasets/stanfordnlp/sst2) |
| D Style Advisor | your own ratings of about 50–100 content/style pairs, or existing labels you can justify |

## Pretrained weights

These download on first use. Do not commit them.

| Weights | How to get them |
| --- | --- |
| VGG-19, ImageNet | `torchvision.models.vgg19(weights=torchvision.models.VGG19_Weights.IMAGENET1K_V1)` |
| ResNet-18, ImageNet | `torchvision.models.resnet18(weights=torchvision.models.ResNet18_Weights.IMAGENET1K_V1)` |
| CLIP ViT-B-32, OpenAI | `open_clip.create_model_and_transforms("ViT-B-32", pretrained="openai")` |
| BERT-family text models | [Hugging Face models](https://huggingface.co/models?pipeline_tag=text-classification) |

These are examples. Use whichever pretrained models fit your design.
