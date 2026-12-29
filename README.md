# Pneumonia Detection from Chest X-Ray Images

Classifies paediatric chest X-rays as **Normal** or **Pneumonia** using a baseline CNN, an improved (regularised) CNN, and a pre-trained DenseNet121 with Grad-CAM explanations.

## Contents
- `Pneumonia_Classification.ipynb`: full code (data loading, augmentation, training, evaluation, Grad-CAM)
- `Pneumonia_IEEE_Report.docx`: IEEE-format project report

## Dataset
Chest X-Ray Images (Pneumonia), Kermany et al., available on Kaggle:
https://www.kaggle.com/datasets/paultimothymooney/chest-xray-pneumonia

Download it and extract it so the folders are at `data/chest_xray/{train,val,test}/{NORMAL,PNEUMONIA}`.

## Running
Open `Pneumonia_Classification.ipynb` in Jupyter or VS Code and run all cells.
