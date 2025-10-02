# Galaxy Zoo Classification with Quantum CNN 🚀

This project uses a Quantum Convolutional Neural Network (QCNN) to classify galaxy morphologies from the Kaggle Galaxy Zoo Challenge dataset. It demonstrates a hybrid quantum-classical approach to a real-world computer vision problem using **Qiskit**.

## Description

The Galaxy Zoo Challenge asks participants to classify galaxies based on their visual appearance. This repository implements a solution using a QCNN, where quantum circuits built with **Qiskit** are used as convolutional filters to extract features from the galaxy images. The main logic is orchestrated in a Jupyter Notebook which imports custom modules for data handling and the QCNN model definition.

-----

## File Structure

The repository is organized as follows:

```
.
├── Galaxy_Zoo_QCNN.ipynb  # Main notebook with data loading, model training, and evaluation.
├── QCNN.py                # Contains the implementation of the Quantum CNN layers using Qiskit.
├── ImageRead.py           # Utility script for reading and preprocessing the image data.
├── data/                    # Directory to store the Galaxy Zoo dataset (create this folder).
└── README.md              # This file.
```

This modular structure keeps the code organized: `ImageRead.py` handles all data-related tasks, `QCNN.py` defines the quantum model, and the main notebook orchestrates the entire workflow.

-----

## Getting Started

Follow these instructions to set up and run the project on your local machine.

### Prerequisites

Make sure you have Python 3.8+ installed. The required libraries are listed below.

  * **Quantum Framework:** **Qiskit**, **Qiskit Machine Learning**
  * **ML/DL Framework:** `tensorflow` or `pytorch`
  * **Data Science Libraries:** `numpy`, `pandas`, `matplotlib`, `scikit-learn`, `opencv-python`
  * **Jupyter:** `jupyterlab` or `notebook`

### Installation & Setup

1.  **Clone the repository:**

    ```sh
    git clone https://github.com/your-username/galaxy-zoo-qcnn.git
    cd galaxy-zoo-qcnn
    ```

2.  **Install the required packages:**

    ```sh
    pip install qiskit qiskit-machine-learning tensorflow numpy pandas matplotlib scikit-learn opencv-python notebook
    ```

3.  **Download the dataset:**

      * Download the dataset from the [Kaggle Galaxy Zoo Challenge](https://www.google.com/search?q=https://www.kaggle.com/c/galaxy-zoo-the-galaxy-challenge/data).
      * Create a `data/` folder in the root of the project directory.
      * Unzip the contents and place the images and solution files inside the `data/` folder.

-----

## How to Run Jupyter Notebook

1.  **Start the Jupyter server from your terminal:**
    ```sh
    jupyter notebook
    ```
2.  **Run the notebook:**
    Open the `Galaxy_Zoo_QCNN.ipynb` file and execute the cells sequentially.

### Inside the Notebook: Importing Modules 🧩

The first code cell in the notebook is crucial for importing the necessary helper scripts.

```python
import ImageRead
import QCNN
```

By placing `ImageRead.py` and `QCNN.py` in the same directory, the main notebook can import them directly. This allows you to use their functions and classes as follows:

**Example Usage:**

```python
# Use a function from the ImageRead.py module to load data
train_images, train_labels = ImageRead.load_images(path_to_data, dataset_type='train')

# Use a function from the QCNN.py module to create your quantum model
qcnn_model = QCNN.create_model(input_shape=train_images.shape[1:])

# Now you can proceed with training the model
# qcnn_model.fit(train_images, train_labels, ...)
```

If you encounter a `ModuleNotFoundError`, ensure that your notebook, `QCNN.py`, and `ImageRead.py` are all in the same folder.

-----

## Model Architecture: Quantum CNN (QCNN) 🌌

This project uses a hybrid quantum-classical model.

  * **Classical Preprocessing:** The `ImageRead.py` script handles loading, resizing, and normalizing the galaxy images. It also performs dimensionality reduction to prepare the data for the quantum circuit.
  * **Quantum Convolutional Layer:** The core of the model is defined in `QCNN.py`. This module implements a quantum circuit in **Qiskit** that acts as a convolutional filter. Quantum phenomena like superposition and entanglement are used to extract complex features from the input data.
  * **Classical Output Layer:** The measurements from the quantum circuit are passed to a classical fully connected neural network for the final classification task.

-----

## License

This project is licensed under the MIT License.

-----

## Acknowledgments

  * Special thanks to the **Galaxy Zoo project** and **Kaggle** for providing this fantastic dataset.
  * The QCNN architecture is inspired by various works in the field of Quantum Machine Learning.
