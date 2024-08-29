# Regularization Techniques

Regularization is a crucial technique in machine learning used to prevent overfitting by adding a penalty term to the loss function. This penalty discourages the model from learning complex patterns that do not generalize well to unseen data. The `MLAI` gem supports regularization in both simple and multiple linear regression models through L2 regularization, commonly known as Ridge Regression.

## Why Regularization?

- **Prevent Overfitting**: Regularization adds a complexity penalty to the model, ensuring it doesn't fit the noise in the training data.
- **Improve Generalization**: Models with regularization tend to perform better on new, unseen data.
- **Handle Multicollinearity**: Regularization can mitigate issues arising from highly correlated features.
- **Simplify Models**: It encourages smaller coefficient values, leading to simpler and more interpretable models.

## Implementing Regularization in MLAI

In the `MLAI` gem, regularization is implemented by adding an L2 penalty term to the cost function during the training process. You can control the strength of the regularization by setting the `regularization` parameter when initializing the regression model. A higher value indicates stronger regularization.

### Formula

The cost function with L2 regularization is defined as:

\[
J(\theta) = \frac{1}{2m} \sum_{i=1}^{m} (y^{(i)} - \hat{y}^{(i)})^2 + \frac{\lambda}{2m} \sum_{j=1}^{n} \theta_j^2
\]

- \( m \): Number of samples
- \( n \): Number of features
- \( \lambda \): Regularization parameter
- \( \theta \): Model coefficients

## Using Regularization with Simple Linear Regression

### Example with Raw Arrays

```ruby
require 'ml_ai'

# Initialize the model with a regularization parameter
model = MLAI::SimpleLinearRegression.new(regularization: 0.1)

# Define the dataset
x_values = [1, 2, 3, 4, 5]
y_values = [2, 4, 6, 8, 10]

# Fit the model to the data
model.fit(x_values: x_values, y_values: y_values)

# Retrieve model parameters
puts "Coefficient: #{model.coefficient.round(4)}"
puts "Intercept: #{model.intercept.round(4)}"
# Output:
# Coefficient: 1.999
# Intercept: 0.0198

# Make predictions on new data
new_data = [6, 7]
predictions = model.predict(new_data)
puts "Predictions: #{predictions.map { |p| p.round(2) }}"
# Output: Predictions: [12.02, 14.02]

# Evaluate the model
original_predictions = model.predict(x_values)
mse = model.mean_squared_error(y_values, original_predictions)
r2 = model.r_squared(y_values, original_predictions)

puts "Mean Squared Error: #{mse.round(4)}"
puts "R-squared: #{r2.round(4)}"
# Output:
# Mean Squared Error: 0.0004
# R-squared: 0.9999
```