# AI4EO final project: tree species classification
## About:
Project consists of 4 jupyter notebooks, covering different subtopics of the project.
Files: 
- 1_rf_experiment.ipynb : is a file with Random Forest model, and experiments.
- 2_MLP_experiment.ipynb : is a file with MLP model, and early and late fusion approaches. 
- 3_early_late_resnet.ipynb : is a file with Deep learning model ResNet-18, and early and late fusion approaches.
- 4_panopticon.ipynb : is a file with Panopticon model and its late fusion experiment. 

## Installation:
Required software:
````
python 3.13
numpy, rasterio, json, sklearn, torchgeo, torch, pandas, pytorch_lightning, torchvision
````
There is a need to have access to GPU, memory, and disk space.
## Dataset:
Dataset is not included in this repository, but can be downloaded from:
````
https://zenodo.org/records/6598391
````

Alternatively, code can be edited to download a dataset with torchgeo:
````
train_data = TreeSatAI(root=data_dir, split="train", sensors=["aerial", "s1", "s2"], download=True) # False changed to True
test_test  = TreeSatAI(root=data_dir, split="test", sensors=["aerial", "s1", "s2"], download=True) # False changed to True
````

## Running the code:
To run the code, Google colab can be used. 
Alternatively, code can be run on a local machine using Jupyter notebook.
1. Clone the repository
2. Open Jupyter notebook
3. Open the notebook you want to run
4. Ensure that the dataset is downloaded and data paths match data location on your computer
5. Run the cells from top to bottom

## License:
MIT license