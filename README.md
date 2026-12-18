# Barkley Sound Data Lab
## Overview

This repository contains Jupyter notebooks and supporting files for the Barkley Sound Data Lab project. The materials are organized as a guided, notebook-based workflow focused on working with Ocean Networks Canada data from Barkley Sound.

The notebooks were developed for use in Deepnote and may require some adaptation to run in other IDEs or local Jupyter environments.

### You can find the original project here:

Participant:
https://deepnote.com/workspace/Ocean-Networks-Canadas-Workspace-d8a1a703-3320-4724-96bc-7195228468db/project/BMSC-2025-Participant-ade8ed14-1fe0-4dd8-a068-473cbde195a5/notebook/1-Glossary-5cd019a646c2409891b9175de9b87843?utm_source=share-modal&utm_medium=product-shared-content&utm_campaign=notebook&utm_content=ade8ed14-1fe0-4dd8-a068-473cbde195a5

Complete:
https://deepnote.com/workspace/ocean_networks_canada-d8a1a703-3320-4724-96bc-7195228468db/project/BMSC-2025-Complete-925b81e8-0463-4b76-8568-a11fbcf77052/notebook/1-Glossary-ef7ccaae9a4040d6ac874d838867f259?utm_source=share-modal&utm_medium=product-shared-content&utm_campaign=notebook&utm_content=925b81e8-0463-4b76-8568-a11fbcf77052

Instructor:
https://deepnote.com/workspace/Ocean-Networks-Canadas-Workspace-d8a1a703-3320-4724-96bc-7195228468db/project/BMSC-2025-Instructor-890ba78e-eed8-4349-8067-7ca4e958455f/notebook/3-Folger-Passage-2021-Instructor-f7a27f10abd141c597411ab60454cb1b?utm_source=share-modal&utm_medium=product-shared-content&utm_campaign=notebook&utm_content=890ba78e-eed8-4349-8067-7ca4e958455f

## Repository Structure

This repository contains the following top-level folder(s):

participant-version/

complete-notebooks/


The participant folder contains the entire project, including notebooks (with uncomplete interactive sections), helper files, and image assets. The complete folder contains the complete versions of each notebook.

BMSC-2026-Complete

BMSC-2026-Participant

The 2026 folders contain the revised version of the workshop from 2026. The main distinctions are the replacement of the Plotting Tutorial with a Python Tutorial (aimed at students with no programming experience) and several changes to the Folger passage and Phytoplankton Bloom notebooks, adding detail, self-guided exercises, and bug fixes.

### the 2026 folders contain all images, helper functions, and other resources required to run them. The Particpant notebooks are set up to be completed by a student while the Complete notebooks are fully completed. 

## Notebook Order

This project contains four notebooks, numbered and intended to be completed sequentially:

Glossary.ipynb
Reference material for terminology, variables, and concepts used throughout the project.

(2) Plotting-Tutorial.ipynb
A tutorial introducing plotting and visualization techniques used throughout the project.

(3) Folger-Passage-Low-Oxygen.ipynb
A case study examining low-oxygen conditions in Folger Passage.

(4) Barkley-Sound-Phytoplankton-Bloom.ipynb
A case study focused on phytoplankton bloom dynamics in Barkley Sound.

The notebooks are designed to be completed in order.


Helper Files

This project includes the following helper Python files, which are imported by the notebooks as needed:

ONC_client.py

onc_plotting.py

summer_helper.py

These files are not intended to be run directly.


Image Assets

Three notebooks include image blocks:

(2) Plotting-Tutorial.ipynb

(3) Folger-Passage-Low-Oxygen.ipynb

(4) Barkley-Sound-Phytoplankton-Bloom.ipynb

For each notebook:

Images are stored in dedicated directories alongside the notebooks.

Each image directory includes an image_order.txt file that documents the intended image sequence.

Depending on how the repository is downloaded, opened, or moved between environments, images may not automatically render in the notebooks. If this occurs, images may need to be re-inserted into the notebook image cells. The image_order.txt files are provided to make it easy to restore the correct image order.


Environment Notes

The notebooks are designed and tested in Deepnote.

Running them in other environments may require adjusting file paths, installing dependencies, or modifying environment setup cells.
