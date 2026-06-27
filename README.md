# ⚡ Power Plant Energy Output Prediction using Artificial Neural Networks (PyTorch)

Predicting the electrical energy output of a Combined Cycle Power Plant using an **Artificial Neural Network (ANN)** built with **PyTorch**. This project demonstrates the complete deep learning workflow, from data preprocessing to model evaluation, following industry-standard practices such as validation monitoring and model checkpointing.

---

## 📌 Project Overview

The objective of this project is to build a regression-based Artificial Neural Network capable of predicting the electrical energy output of a power plant using environmental parameters.

The project covers the complete deep learning pipeline including:

* Data preprocessing
* Feature scaling
* Train-Test Split
* Tensor conversion
* ANN model development
* Model training
* Validation
* Best model checkpointing
* Model evaluation
* Performance visualization

---

## 📂 Dataset

The dataset contains operational data collected from a Combined Cycle Power Plant.

### Input Features

| Feature | Description         |
| ------- | ------------------- |
| AT      | Ambient Temperature |
| V       | Exhaust Vacuum      |
| AP      | Ambient Pressure    |
| RH      | Relative Humidity   |

### Target Variable

| Variable | Description              |
| -------- | ------------------------ |
| PE       | Electrical Energy Output |

---

## 🛠️ Technologies Used

* Python
* PyTorch
* Pandas
* NumPy
* Scikit-learn
* Matplotlib

---

# 🚀 Deep Learning Workflow

## 1. Data Preprocessing

* Loaded the dataset
* Checked for missing values
* Separated features and target variable
* Performed Train-Test Split

---

## 2. Feature Scaling

* Applied **StandardScaler**
* Standardized the input features before training

---

## 3. Tensor Conversion

Converted the processed NumPy arrays into PyTorch tensors for efficient model training.

---

## 4. Artificial Neural Network Architecture

Implemented a fully connected feedforward neural network using **PyTorch**.

Architecture:

```text
Input Layer (4 Features)
        │
        ▼
Hidden Layer (6 Neurons)
        │
      ReLU
        │
        ▼
Hidden Layer (6 Neurons)
        │
      ReLU
        │
        ▼
Output Layer (1 Neuron)
```

---

## 5. Model Training

The model was trained using:

* Forward Propagation
* Mean Squared Error (MSE) Loss
* Backpropagation
* Adam Optimizer
* Batch Training

---

## 6. Validation

After every training epoch:

* Validation loss was computed
* Training loss was recorded
* Validation loss was recorded

This allowed continuous monitoring of the model's learning performance.

---

## 7. Best Model Selection

Instead of using the model from the final epoch, the model with the **lowest validation loss** was automatically saved.

This ensures that the final model has the best generalization performance on unseen data.

---

## 8. Model Evaluation

The saved best model was evaluated on the test dataset using:

* Mean Squared Error (MSE)
* R² Score

The predicted values were also compared with the actual target values to analyze prediction accuracy.

---

## 9. Visualization

The project includes the following visualizations:

* 📉 Training Loss vs Validation Loss
* 📊 Actual Values vs Predicted Values

These plots help analyze the learning behavior of the neural network and its predictive performance.

---

# 📊 Evaluation Metrics

The ANN was evaluated using:

* Mean Squared Error (MSE)
* R² Score

A lower MSE and a higher R² score indicate better predictive performance.

---

# 📈 Results

This project successfully demonstrates:

* End-to-end ANN implementation for regression
* Efficient feature preprocessing
* Feature scaling using StandardScaler
* Tensor conversion using PyTorch
* Training and validation of neural networks
* Validation-based model checkpointing
* Regression model evaluation
* Prediction analysis using Actual vs Predicted values
* Visualization of training and validation loss

---

# 🎯 Key Learning Outcomes

Through this project, I gained practical experience in:

* Building Artificial Neural Networks using PyTorch
* Data preprocessing for deep learning
* Feature scaling
* Tensor manipulation
* Forward propagation
* Backpropagation
* Optimizer-based weight updates
* Validation during training
* Saving and loading the best-performing model
* Evaluating regression models using MSE and R² Score
* Visualizing model performance using Matplotlib

---

# 🔮 Future Improvements

* Hyperparameter tuning
* Early Stopping
* Learning Rate Scheduling
* Batch Normalization
* Dropout Regularization
* K-Fold Cross Validation
* Compare ANN performance with traditional Machine Learning regression models
* Deploy the trained model using Streamlit

---

# 📄 License

This project is intended for educational and learning purposes.

---

⭐ **If you found this project useful, consider giving it a star!**
