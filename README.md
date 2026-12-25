# About Good Weather in Dordogne

![Alt text](https://www.whatwouldaithink.com/static/article2/IconArticle2.svg)

This repository provides Jupyter notebooks for sky segmentation and AI-driven sky manipulation in natural images using PyTorch.
The result of the analysis is published on my website [whatwouldaithink.com](https://www.whatwouldaithink.com/articles/article2)

## Run the jupyter notebooks

### Clone the repository and install python libraries

Install Python 3.14.
I suggest to create a virtual environment.
Install the python libraries with pip.
The requirements file contain all libraries to run the jupyter notebooks.

```bash
pip install -r requirements_Python_3_14.txt
```

### Unzip the folder 'input.tar.gz' with the input images.

```bash
.
├── input
│   ├── chateau_de_beynac.jpg
│   ├── drawing_medieval_city.jpg
│   ├── jardins_de_marqueyssac.jpg
│   ├── landscape_blue_sky.jpg
│   └── LICENSE
├── jupyter_notebooks
│   ├── definitions.ipynb
│   ├── inpainting.ipynb
│   ├── LICENSE
│   ├── neural_style_transfer.ipynb
│   ├── overlay_images.ipynb
│   └── sky_segmentation.ipynb
├── LICENSE
├── README.md
└── requirements_Python_3_14.txt
```

Now you can run the jupyter notebooks.

## Hardware Limitations
I run all jupyter notebooks on an NVIDIA RTX A500 Laptop GPU with 4 GB of memory.

# Licensing & Attribution

This repository contains different components, each governed by its own license:

## 1. Photography
All original photos in this repository were taken by me and are licensed under the 
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License][cc-by-nc-sa].

[![CC BY-NC-SA 4.0][cc-by-nc-sa-shield]][cc-by-nc-sa]

[![CC BY-NC-SA 4.0][cc-by-nc-sa-image]][cc-by-nc-sa]

[cc-by-nc-sa]: http://creativecommons.org/licenses/by-nc-sa/4.0/
[cc-by-nc-sa-image]: https://licensebuttons.net/l/by-nc-sa/4.0/88x31.png
[cc-by-nc-sa-shield]: https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg

## 2. Jupyter Notebooks
The code and notebooks are licensed under the 
[Creative Commons Attribution-NonCommercial-NoDerivs 4.0 International License][cc-by-nc-nd].

[![CC BY-NC-ND 4.0][cc-by-nc-nd-shield]][cc-by-nc-nd]

[![CC BY-NC-ND 4.0][cc-by-nc-nd-image]][cc-by-nc-nd]

[cc-by-nc-nd]: http://creativecommons.org/licenses/by-nc-nd/4.0/
[cc-by-nc-nd-image]: https://licensebuttons.net/l/by-nc-nd/4.0/88x31.png
[cc-by-nc-nd-shield]: https://img.shields.io/badge/License-CC%20BY--NC--ND%204.0-lightgrey.svg

## 3. Model Usage (SegFormer)
This project uses the **SegFormer** model **[nvidia/segformer-b5-finetuned-ade-640-640](https://huggingface.co/nvidia/segformer-b5-finetuned-ade-640-640)** developed by NVIDIA. 
- **License:** The model is released under the **[NVIDIA Source Code License](https://github.com/NVlabs/SegFormer/blob/master/LICENSE)**.
- **Restriction:** Usage is limited to **non-commercial** research and evaluation purposes.
- **Note:** This repository does not host the model weights; they are loaded via the Hugging Face Transformers library.

## 4. Inpainting Model (ControlNet)
The image inpainting step uses the **[ControlNet v1.1 Inpaint](https://huggingface.co/lllyasviel/control_v11p_sd15_inpaint)** model based on Stable Diffusion v1.5.
- **License:** The model is released under the **[CreativeML Open RAIL-M](https://huggingface.co/spaces/CompVis/stable-diffusion-license)**.
- **Restriction:** Users are responsible for ensuring their use complies with the ethical guidelines and restrictions defined in the license.
- **Note:** This repository does not host the model weights; they are loaded via the Hugging Face Transformers library.

## 5. Inpainting Models (Stable Diffusion)
The image inpainting step also uses the:                            
- **[Stable Diffusion v1.5](https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-v1-5)** model and the
- **[Stable Diffusion Inpainting](https://huggingface.co/stable-diffusion-v1-5/stable-diffusion-inpainting)** model
- **License:** Both models are released under the **[CreativeML Open RAIL-M](https://huggingface.co/spaces/CompVis/stable-diffusion-license)**.
- **Restriction:** Users are responsible for ensuring their use complies with the ethical guidelines and restrictions defined in the license.
- **Note:** This repository does not host the model weights; they are loaded via the Hugging Face Transformers library.

