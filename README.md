# Deep learning with TensorFlow

Three notebooks move from tabular prediction to image classification. They explore how inputs, model architecture and training strategy affect a classifier.

| Notebook | Focus |
| --- | --- |
| [A first neural network](Simple_NN.ipynb) | Prepare Titanic data, split the rows into training and test sets, standardize features and train a dense network. |
| [Image classification](lab_Task_3.ipynb) | Load images with OpenCV and compare convolutional architectures, including LeNet and VGG-style models. |
| [Transfer learning and augmentation](Tuning_with_Transfer_Learning_and_Augmentation.ipynb) | Start with VGG16, train a classification head and inspect the training and validation curves during fine-tuning. |

## Before running

Open a notebook in Google Colab and check the data-loading cells first. The examples use paths under `/content/` and Google Drive. Change them to match your own files. The first notebook also includes a Seaborn Titanic loader.

For the image exercises, check that the training and test paths point to separate directories with matching class names. A GPU runtime is useful for these experiments.
