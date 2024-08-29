# Simple Linear Regression

The `SimpleLinearRegression` class in the `MLAI` gem allows you to fit a linear model with a single feature, make predictions, and evaluate the model using metrics like Mean Squared Error (MSE) and R-squared. This guide will cover how to use this class with both raw arrays and CSV datasets.

## Using Raw Arrays

Below is an example of how to use the `SimpleLinearRegression` class with raw arrays.

```ruby
require 'ml_ai'

# Initialize the model
model = MLAI::SimpleLinearRegression.new

# Define the dataset with a single feature
x_values = [1, 2, 3, 4, 5]
y_values = [3, 5, 7, 9, 11]

# Fit the model to the data
model.fit(x_values: x_values, y_values: y_values)

# Make predictions on the original data
predictions = model.predict(x_values)
puts "Predictions: #{predictions}"
# Output: Predictions: [3.0, 5.0, 7.0, 9.0, 11.0]

# Make predictions on new data
new_data = [6, 7]
new_predictions = model.predict(new_data)
puts "New Predictions: #{new_predictions}"
# Output: New Predictions: [13.0, 15.0]

# Calculate evaluation metrics
mse = model.mean_squared_error(y_values, predictions)
r2 = model.r_squared(y_values, predictions)

puts "Mean Squared Error: #{mse}"
# Output: Mean Squared Error: 0.0

puts "R-squared: #{r2}"
# Output: R-squared: 1.0
```

# Using a CSV Dataset

You can also use the `SimpleLinearRegression` class with a CSV dataset by leveraging the Dataset class. Here's how:

```ruby
require 'ml_ai'

# Initialize the model
model = MLAI::SimpleLinearRegression.new

# Create a Dataset from a CSV file
dataset = MLAI::Dataset.new('data/simple_linear_regression_data.csv')

# Fit the model using the Dataset
model.fit(dataset: dataset, feature_column: 'Feature', target_column: 'Target')

# Make predictions on new feature values
new_features = [6, 7]
new_predictions = model.predict(new_features)
puts "New Predictions: #{new_predictions}"
# Output: New Predictions: [13.0, 15.0]

# Evaluate the model using the original dataset
original_features = dataset.data.map { |row| row[0] } # Assuming 'Feature' is the first column
original_targets = dataset.data.map { |row| row[1] } # Assuming 'Target' is the second column
original_predictions = model.predict(original_features)

mse = model.mean_squared_error(original_targets, original_predictions)
r2 = model.r_squared(original_targets, original_predictions)

puts "Mean Squared Error: #{mse}"
# Output: Mean Squared Error: 0.0

puts "R-squared: #{r2}"
# Output: R-squared: 1.0
```

# Benchmark

To check the Ruby implementation, you can run the Python benchmark using the same data:

```bash
$ python3 benchmarks/simple_linear_regression_benchmark.py
```

# Example: Predicting House Prices

Here is a real-world example of how `SimpleLinearRegression` can be used. Imagine you're working in real estate and want to predict the price of a house based on its size. You have gathered data from various houses, including their sizes in square feet and their prices in thousands of dollars. You can use this data to predict the price of new houses based on their size.

Run this example using the following command:

```bash
$ ruby examples/house_price_prediction.rb
```

And you can check the results with the following benchmark in Python:

```bash
$ python3 benchmarks/house_price_prediction_benchmark.py
```