# Fashion-MNIST CNN

A French-language Jupyter notebook that builds and evaluates a convolutional
neural network for Fashion-MNIST image classification using TensorFlow/Keras.
It includes preprocessing, model training, and a confusion matrix.

## Run

Install Python, Jupyter, and the notebook dependencies:

```bash
python -m pip install jupyter tensorflow numpy matplotlib scikit-learn seaborn
jupyter lab
```

Open `fashion_mnist_cnn.ipynb` and run its cells. Keras downloads Fashion-MNIST
automatically the first time the dataset is loaded.

## Notes on evaluation

The notebook uses 20% of the Keras test split for validation and the remaining
80% for its reported evaluation. The optimizer experiments also train the same
model instance sequentially, so their results are not independent comparisons.
