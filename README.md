# DSCI 552 Final Project

I used transfer learning to classify images into seven outdoor scene categories. I compared ResNet50, ResNet101, EfficientNetB0, and VGG16 using pretrained ImageNet weights. My code, plots, and results are in the notebook. [Jupyter notebook](notebook/Kumbria_Nakul_final_project.ipynb)

## Run the notebook

1. Obtain the assignment dataset separately. The Git repository does not include the images. From the project root, put the images in `data/seg_train/<class>/` and `data/seg_test/<class>/`. Both splits should contain the same seven class folders: `buildings`, `desert`, `forest`, `glacier`, `mountain`, `sea`, and `street`. The original splits used here contain 16,034 training images and 3,400 test images.
2. From the project root, create a virtual environment with Python 3.14 and install the dependencies. On Windows PowerShell:

   ```powershell
   py -3.14 -m venv .venv
   .\.venv\Scripts\python.exe -m pip install -r requirements.txt
   ```

   On macOS or Linux:

   ```sh
   python3.14 -m venv .venv
   .venv/bin/python -m pip install -r requirements.txt
   ```

   An NVIDIA GPU is optional. To use one, install a CUDA build of PyTorch 2.14.1 in the virtual environment before installing the requirements. The four model runs took about 39 minutes combined on the GPU in the saved run. Expect a longer run on CPU. [PyTorch installation guide](https://pytorch.org/get-started/locally/)

3. Open the notebook in VS Code with the Python and Jupyter extensions, or in another Jupyter frontend. Select the Python interpreter from `.venv` as the kernel and run all cells. The first cell prints the Keras and PyTorch versions and the selected device. The model cells download the pretrained ImageNet weights on the first run, so internet access is required unless the weights are already cached.

## What I found

ResNet50 had the highest test macro F1 (**0.9258**) and ResNet101 came close (**0.9244**). The adjusted confidence interval for that gap included zero, so the overall comparison was inconclusive. I used ResNet101 because it was the closest pretrained Keras model to the ResNet100 named in the assignment.
