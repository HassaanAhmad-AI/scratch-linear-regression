
# Simple Linear Regression via Manual Gradient Descent

### **Overview**
A complete, scratch-built implementation of a Simple Linear Regression model using manual gradient descent without relying on external ML libraries. This project demonstrates the foundational calculus and matrix operations required for machine learning optimization.

### **Business Value**
Proves a fundamental understanding of underlying model mechanics, ensuring that optimization, loss tracking, and hyperparameter tuning are treated as mathematical engineering rather than black-box framework calls.

### **Tech Stack**
* **Python 3**
* **NumPy:** For vectorized operations and matrix manipulations.
* **Matplotlib:** For generating training loss telemetry and regression visualizations.

### **Architectural Logic**
* **Optimization Engine:** Implements manual gradient descent by calculating the Mean Squared Error (MSE) and computing partial derivatives for weight ($w$) and bias ($b$).
* **The Update Rule:** Iteratively updates parameters using the learning rate ($\alpha$) via $W = W - \alpha \cdot dW$.
* **Verification:** Includes an embedded `matplotlib` script that tracks MSE across epochs to prove mathematical convergence, overlaying the final predicted line of best fit against continuous noisy data points.
