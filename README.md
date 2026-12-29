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

Start with the data split. If you plan to attempt the 5.0 extension, reserve whole letter classes before training so the GAN never sees those letters during training.

Use the notebook’s **Trials and errors** table to document each experiment, including failed runs, what changed and how the results informed the next attempt.
