# Optimizer Comparison: MLP vs CNN

Rock, paper, scissors image classification (TensorFlow Datasets).

## Method
* Images resized to 100x100, pixels scaled to 0 to 1
* Optimizers: SGD, SGD with momentum, Adagrad, RMSProp, Adam
* 5 epochs each, 90% train and 10% validation, separate test set
* Best model per architecture chosen by validation accuracy

## Results
| Model | Optimizer      | Validation accuracy | Test accuracy |
|-------|----------------|---------------------|---------------|
| MLP   | Adagrad        | 78.97%              | 34.68%        |
| CNN   | SGD + momentum | 100.00%             | 81.45%        |

## Takeaways
* The CNN generalizes far better than the MLP.
* Validation accuracy overstates performance, likely because validation images closely resemble training images.
* Several CNN optimizers reached 100% validation accuracy, so validation cannot rank them.

## How to run
Open the notebook in Google Colab, select a GPU runtime and run all cells.
