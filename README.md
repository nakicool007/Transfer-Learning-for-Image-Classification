# DSCI 552 Final Project

I used transfer learning to classify images into seven outdoor scene categories. I compared ResNet50, ResNet101, EfficientNetB0, and VGG16 using pretrained ImageNet weights. My code, plots, and results are in the notebook. [Jupyter notebook](notebook/Kumbria_Nakul_final_project.ipynb)

## Run the notebook

1. Put the dataset in `data/seg_train/` and `data/seg_test/`. Keep the class folders inside each split. The dataset is left out of Git.
2. Install the packages in the same Python environment you use for Jupyter. I ran this with Python 3.14.4.

   ```sh
   python -m pip install -r requirements.txt
   ```

   If you have an NVIDIA GPU, install the CUDA version of PyTorch 2.14.1 before installing the requirements. I used a GPU because extracting features takes longer on a CPU. [PyTorch installation guide](https://pytorch.org/get-started/locally/)

3. Open the notebook, select that Python kernel, and run all cells. Keras downloads the pretrained weights the first time if you don’t already have them.

## What I found

ResNet50 had the highest test macro F1 (**0.9258**) and ResNet101 came close (**0.9244**). The adjusted confidence interval for that gap included zero, so the overall comparison was inconclusive. I used ResNet101 because it was the closest pretrained Keras model to the ResNet100 named in the assignment.
