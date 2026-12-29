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

The classifier and basic GAN train on 112,320 images across all 26 letters. A seeded split reserves 480 images per letter (12,480 total) for validation. The classifier with the highest validation accuracy is evaluated on the untouched official test split.

The future one-shot GAN must train from scratch on A-T. U-W are reserved for development and X-Z for final evaluation. Only the independent evaluation classifier can see all letters in that experiment.

## Checkpoints and experiment results

Run from the project root. With a local kernel, each run writes directly to `checkpoints/run_<timestamp>/`. With a Colab kernel, the same path is on the temporary server. Google Drive is optional and is never mounted by this notebook.

1. With `TRAIN = True`, the latest model and optimizer states are updated each epoch. At epochs 10, 20 and 30 of a 30-epoch run, the notebook saves separate GAN weights, sample grids, plots and a row in `trials.csv`.
2. In VS Code, refresh the Colab file panel, right-click `checkpoints/run_<timestamp>.zip` and choose **Download...**. Extract the archive at the local repository root. Each archive contains all completed intervals for that run. Download before the remote session ends.
3. For local evaluation, select a local kernel, set `TRAIN = False` and run the notebook. To evaluate remotely in a fresh session, first upload the extracted run under `checkpoints/`. Loading does not resume training.

Use the notebook’s **Trials and errors** table to document each experiment, including failed runs, what changed and how the results informed the next attempt.
