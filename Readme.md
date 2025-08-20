# Animal Image Classification Project

This project is an image classification solution for the Dicoding Machine Learning Intermediate submission. The goal is to classify animal images into 10 categories using deep learning techniques.

## Project Overview
- **Dataset:** Uses the Animals10 dataset from Kaggle, containing images of 10 animal classes in Italian. The dataset is downloaded and extracted automatically in the notebook.
- **Preprocessing:** Images are cleaned by removing corrupted, blurry, too dark, or too bright samples. The dataset is split into training, validation, and test sets (80:10:10 ratio) and translated to English class names.
- **Model:** A custom Convolutional Neural Network (CNN) is built using TensorFlow/Keras. Class weights are computed to handle class imbalance. The model is trained with early stopping and model checkpointing.
- **Evaluation:** Training history and performance metrics are visualized. The best model is evaluated on the test set.
- **Export:** The trained model is exported in multiple formats: Keras, TensorFlow.js, TFLite, and TensorFlow SavedModel. Class labels are saved for deployment.

## File Structure
- `animal-classification.ipynb`: Main notebook containing all code and explanations.
- `split_dataset/`: Cleaned and split dataset (train/val/test).
- `best_model.keras`: Saved best model in Keras format.
- `tfjs_model/`, `tflite/`, `saved_model/`: Exported models for deployment.
- `subplot_figure.png`: Training/validation loss and accuracy plot.
- `history/`: Training history in JSON format.
- `translate.py`: Translation dictionary for class names.

## How to Run
1. Open the notebook `animal-classification.ipynb` and run all cells sequentially.
2. Ensure required libraries are installed (see `requirements.txt`).
3. The notebook will download the dataset, preprocess images, train the model, evaluate, and export results.

## Author
- **Name:** Syarif Nur
- **Email:** syarif.nur92@gmail.com
- **Dicoding ID:** riften92
