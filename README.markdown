# MNIST CNN Classifier

## Overview
This project implements a Convolutional Neural Network (CNN) to classify handwritten digits (0-9) from the MNIST dataset using TensorFlow 2. The code is designed for a programming assignment in a deep learning course, aiming to achieve a test accuracy of >98% to meet autograder requirements.

## Features
- Loads and preprocesses the MNIST dataset (normalization, reshaping, one-hot encoding).
- Builds a CNN with two convolutional layers, max-pooling, dropout, and dense layers.
- Trains the model for 10 epochs with a batch size of 128 and 20% validation split.
- Evaluates the model on the test set and visualizes training/validation metrics.
- Displays predictions for sample test images.

## Requirements
- Python 3.8 or higher
- Libraries:
  - `tensorflow` (>=2.0)
  - `numpy`
  - `matplotlib`
- Install dependencies using:
  ```bash
  pip install tensorflow numpy matplotlib
  ```

## Usage
1. **Save the Code**:
   - Save the provided `mnist_cnn_classifier.py` file.

2. **Convert to Jupyter Notebook** (required for assignment submission):
   - Open Jupyter Notebook or Google Colab.
   - Create a new notebook and copy the code from `mnist_cnn_classifier.py` into one or more code cells.
   - Optionally, add markdown cells with headings (e.g., `# CNN Classifier for MNIST Dataset`, `## Step 1: Load and Preprocess`) for clarity.
   - Run all cells to generate outputs (model summary, accuracy, plots).

3. **Run the Code**:
   - Execute the notebook cells in Jupyter Notebook or Google Colab.
   - Ensure the required libraries are installed.
   - The code will:
     - Load and preprocess the MNIST dataset.
     - Train the CNN model.
     - Evaluate and display test accuracy/loss.
     - Plot training/validation accuracy and loss.
     - Show predictions for 5 test images.

4. **Download the Notebook**:
   - In Jupyter Notebook: Go to **File > Download as > Notebook (.ipynb)**.
   - In Google Colab: Go to **File > Download > Download .ipynb**.
   - Save as `mnist_cnn_classifier.ipynb`.

## Submission Instructions
1. **Upload to Course Platform**:
   - Log in to your course platform (e.g., Coursera, edX).
   - Navigate to the "My submission" tab for the "CNN Classifier for MNIST Dataset" assignment.
   - Upload the `mnist_cnn_classifier.ipynb` file.
   - Click the **Submit Assignment** button.

2. **Verify Submission**:
   - Confirm the file was uploaded correctly.
   - Check autograder feedback to ensure the test accuracy meets the >98% requirement.

3. **Note on Deadline**:
   - The assignment deadline was September 7, 2025, 11:59 PM PKT. As of September 10, 2025, 11:57 PM PKT, verify with the course platform if late submissions are accepted, as the assignment allows passing before the course ends.

## Expected Output
- Training data shape: (60000, 28, 28, 1)
- Test data shape: (10000, 28, 28, 1)
- Test accuracy: >98% (typically 98.5%–99.0% after 10 epochs)
- Visualizations: Sample images, training/validation accuracy/loss plots, and prediction results.

## Troubleshooting
- **Environment Issues**: Ensure you're running the code in a Python environment (Jupyter Notebook or Google Colab), not a Bash shell.
- **Library Errors**: Install missing libraries using the pip command above.
- **Low Accuracy**: If test accuracy is below 98%, try increasing the number of epochs (e.g., to 15) or adjusting the model architecture (e.g., adding another Conv2D layer).

## License
This code is provided for educational purposes as part of a deep learning course assignment.