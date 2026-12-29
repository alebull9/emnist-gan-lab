# EMNIST Letters GAN

This deep learning lab explores how a generative adversarial network (GAN) can create images of handwritten letters using EMNIST Letters.

## Lab objectives

The [assignment](task.txt) defines three cumulative goals.

| Maximum grade | Goal | Evidence to collect |
| --- | --- | --- |
| 3.0 | Train a basic GAN to generate handwritten letters. | Sample grids from fixed noise at several epochs. |
| 4.0 | Let the user choose a letter to generate. | Multiple samples grouped by requested letter. |
| 5.0 | Generate a letter excluded from GAN training using one example at generation time. | The reference image, generated variants and a record of the held-out classes. |

## Getting started

Open [emnist_gan.ipynb](emnist_gan.ipynb) in Google Colab and run sections 1 and 2, including the sanity checks. The setup checks the packages in [requirements.txt](requirements.txt) and uses CUDA when available.

Torchvision downloads EMNIST into `data/` on first use. The Letters split contains 124,800 training and 20,800 test images. The loaders return upright grayscale tensors scaled to [-1, 1] and labels from 0 (A) to 25 (Z). The preview shows three examples per letter.

## Data partition

The classifier and basic GAN train on 112,320 images across all 26 letters. A seeded split reserves 480 images per letter (12,480 total) for validation. The classifier with the highest validation accuracy is evaluated on the untouched official test split. Checkpoints for this split use a separate Drive folder.

The future one-shot GAN must train from scratch on A-T. U-W are reserved for development and X-Z for final evaluation. Only the independent evaluation classifier can see all letters in that experiment.

Use the notebook’s **Trials and errors** table to document each experiment, including failed runs, what changed and how the results informed the next attempt.
