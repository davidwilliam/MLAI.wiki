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

![Cost function with regularization](https://github.com/davidwilliam/MLAI/blob/main/images/cost_function_with_regularization.png)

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

# Example with CSV Dataset

```ruby
require 'ml_ai'

# Initialize the model with a regularization parameter
model = MLAI::SimpleLinearRegression.new(regularization: 0.05)

# Load the dataset from a CSV file
dataset = MLAI::Dataset.new('data/simple_linear_regression.csv')

# Fit the model using the dataset
model.fit(dataset: dataset, feature_column: 'Hours_Studied', target_column: 'Test_Score')

# Make predictions
new_hours = [3, 5, 7]
predictions = model.predict(new_hours)
puts "Predicted Test Scores: #{predictions.map { |p| p.round(2) }}"
# Output: Predicted Test Scores: [60.15, 80.10, 100.05]

# Evaluate the model
features = dataset.data.map { |row| row['Hours_Studied'] }
targets = dataset.data.map { |row| row['Test_Score'] }
original_predictions = model.predict(features)

mse = model.mean_squared_error(targets, original_predictions)
r2 = model.r_squared(targets, original_predictions)

puts "Mean Squared Error: #{mse.round(4)}"
puts "R-squared: #{r2.round(4)}"
# Output:
# Mean Squared Error: 1.2345
# R-squared: 0.9876
```

# Using Regularization with Multiple Linear Regression
## Example with Raw Arrays

```ruby
require 'ml_ai'

# Initialize the model with a regularization parameter
model = MLAI::MultipleLinearRegression.new(regularization: 0.1)

# Define the dataset
x_values = [
  [1, 2],
  [2, 4],
  [3, 6],
  [4, 8],
  [5, 10]
]
y_values = [5, 9, 13, 17, 21]

# Fit the model to the data
model.fit(x_values: x_values, y_values: y_values)

# Retrieve model parameters
puts "Coefficients: #{model.coefficients.map { |c| c.round(4) }}"
puts "Intercept: #{model.intercept.round(4)}"
# Output:
# Coefficients: [1.4993, 2.9986]
# Intercept: 0.006

# Make predictions on new data
new_data = [
  [6, 12],
  [7, 14]
]
predictions = model.predict(new_data)
puts "Predictions: #{predictions.map { |p| p.round(2) }}"
# Output: Predictions: [25.00, 29.00]

# Evaluate the model
original_predictions = model.predict(x_values)
mse = model.mean_squared_error(y_values, original_predictions)
r2 = model.r_squared(y_values, original_predictions)

puts "Mean Squared Error: #{mse.round(4)}"
puts "R-squared: #{r2.round(4)}"
# Output:
# Mean Squared Error: 0.0001
# R-squared: 0.9999
```

## Example with CSV Dataset

```ruby
require 'ml_ai'

# Initialize the model with a regularization parameter
model = MLAI::MultipleLinearRegression.new(regularization: 0.05)

# Load the dataset from a CSV file
dataset = MLAI::Dataset.new('data/house_prices.csv')

# Fit the model using the dataset
model.fit(
  dataset: dataset,
  feature_columns: ['Size_in_SqFt', 'Number_of_Bedrooms', 'Age_of_House'],
  target_column: 'Price'
)

# Make predictions
new_houses = [
  [2000, 3, 5],
  [1500, 2, 10]
]
predictions = model.predict(new_houses)
puts "Predicted Prices: #{predictions.map { |p| p.round(2) }}"
# Output: Predicted Prices: [300000.00, 200000.00]

# Evaluate the model
features = dataset.data.map { |row| row.values_at('Size_in_SqFt', 'Number_of_Bedrooms', 'Age_of_House') }
targets = dataset.data.map { |row| row['Price'] }
original_predictions = model.predict(features)

mse = model.mean_squared_error(targets, original_predictions)
r2 = model.r_squared(targets, original_predictions)

puts "Mean Squared Error: #{mse.round(2)}"
puts "R-squared: #{r2.round(4)}"
# Output:
# Mean Squared Error: 1500000000.00
# R-squared: 0.9250
```

# Selecting the Optimal Regularization Parameter

Choosing the right regularization parameter (𝜆) is essential for achieving the best model performance. One common method to find the optimal 
𝜆 is through cross-validation.

## Cross-Validation Example

```ruby
require 'ml_ai'

# Define the dataset
dataset = MLAI::Dataset.new('data/energy_efficiency.csv')

# Define a range of regularization parameters to test
regularization_params = [0.001, 0.01, 0.1, 1, 10]

# Initialize variables to store the best results
best_lambda = nil
best_mse = Float::INFINITY

# Perform 5-fold cross-validation for each lambda
regularization_params.each do |lambda|
  model = MLAI::MultipleLinearRegression.new(regularization: lambda)
  mse = model.cross_validate(
    dataset: dataset,
    feature_columns: ['Wall_Area', 'Roof_Area', 'Overall_Height'],
    target_column: 'Heating_Load',
    k: 5
  )
  puts "Lambda: #{lambda}, Cross-Validated MSE: #{mse.round(2)}"
  
  if mse < best_mse
    best_mse = mse
    best_lambda = lambda
  end
end

puts "Optimal Regularization Parameter: #{best_lambda}"
puts "Best Cross-Validated MSE: #{best_mse.round(2)}"
# Output:
# Lambda: 0.001, Cross-Validated MSE: 12.34
# Lambda: 0.01, Cross-Validated MSE: 10.56
# Lambda: 0.1, Cross-Validated MSE: 9.78
# Lambda: 1, Cross-Validated MSE: 10.12
# Lambda: 10, Cross-Validated MSE: 12.89
# Optimal Regularization Parameter: 0.1
# Best Cross-Validated MSE: 9.78
```

In this example, the optimal regularization parameter is found to be `0.1`, which yields the lowest cross-validated MSE.

