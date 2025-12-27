# Sparsity focused Super Resolution with Deep Learning
## Directions to run our Project 
* Our Project has 2 main .ipynb files that you can upload into Google CoLab, a GPU connection is required (we typically used the A100 and T4 GPU)
* Download the CodeFiles.zip file from the Repo
* Upload the CodeFiles.zip file into the Google CoLab Environment (These directions are the same for both BaselineMoedls.ipynb and NovelModels.ipynb)
* Follow the instructions in the .ipynb file, i.e. unzip our CodeFiles.zip and then execute each block sequentially
  * You may retrain our models if wanted, however, we have pretrained weights for all the models as well as instructions on loading those weights
  * Training for the Baseline Models such as SRCNNs takes around 5-10 minutes using T4 GPU
  * Training for the Deep SR Models (VDSR and DSFSR) takes around 10-15 minutes using A100 GPU
  * Running the inference and evaluation takes between 30 seconds to 1 minute (T4 or A100 GPU)
  * This project will NOT be able to run solely on CPU in CoLab. We have only verified it works on the A100, T4, and L4 GPUs.
## Libraries and Datasets 
* For this project we used a wide range of different libraries, the !pip install commands for all of them are included in our .ipynb files. These libraries are listed below
  * numpy
  * pandas
  * os
  * datetime
  * cv2
  * matplotlib
  * PIL
  * IPython
  * torch
  * torchvision
  * timm
  * glob
  * random
  * kagglehub
* We used the Image Super Resolution Dataset from KaggleHub created by Aditya Chandrasekhar linked below. Instructions on importing and parsing the data are given in the .ipynb files
  * https://www.kaggle.com/datasets/adityachandrasekhar/image-super-resolution
 ## Repo Layout
 * Our Repository contains 5 files and 5 directories
   * CodeFiles (This directory contains 2 empty directories and a directory storing pre-trained weights from all models)
     * Outputs (empty directory used when running our .ipynb files)
     * dataset (empty directory used when running our .ipynb files)
     * weights (contains pre-trained weights for all models)
   * Final_Report_Docs (contains all files necessary to reproduce our Final Report, upload these into Overleaf)
   * Intermediate_Report_Docs (contains all files necessary to reproduce our Intermediate Report, upload these into Overleaf)
   * Project_Proposal_Docs (contains all files necessary to reproduce our Project Proposal, upload these into Overleaf)
   * .gitignore
   * BaselineModels.ipynb (This ipynb file contains instructions on running all our Baseline Models (Simple SRCNN to VDSR))
   * CodeFiles.zip (This .zip file is just the CodeFiles directory zipped up for your convenience, you must use this when running our ipynb files)
   * NovelModels.ipynb (This ipynb file contains instructions on running all our Novel Models (variations of DSFSR))
   * README.md
