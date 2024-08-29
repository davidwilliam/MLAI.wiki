# Working with CSV Datasets

The `MLAI` gem provides support for working with CSV datasets, making it easy to load data directly from CSV files and use them for model training, predictions, and evaluation.

## Creating a Dataset

To create a dataset from a CSV file, use the `Dataset` class provided by the `MLAI` gem. The CSV file should have headers for each column, and these headers will be used to reference the feature and target columns.

### Example

Let's say you have a CSV file `data/simple_linear_regression_data.csv` with the following content:

```csv
Feature,Target
1,3
2,5
3,7
4,9
5,11
```

You can load this dataset into a `Dataset` object as follows:

```ruby
require 'ml_ai'

# Create a Dataset from the CSV file
dataset = MLAI::Dataset.new('data/simple_linear_regression_data.csv')

# Access the data
puts dataset.headers # => ["Feature", "Target"]
puts dataset.data    # => [[1, 3], [2, 5], [3, 7], [4, 9], [5, 11]]
```

# Using CSV Datasets with Models

Once the dataset is loaded, it can be used directly with the SimpleLinearRegression and MultipleLinearRegression models. You can specify the feature and target columns when fitting the model.

## Example: Simple Linear Regression

```ruby
require 'ml_ai'

# Initialize the model
model = MLAI::SimpleLinearRegression.new

# Fit the model using the Dataset
model.fit(dataset: dataset, feature_column: 'Feature', target_column: 'Target')

# Make predictions
predictions = model.predict([6, 7])
puts "Predictions: #{predictions}" # => [13.0, 15.0]
```

## Example: Multiple Linear Regression

Assume you have a CSV file `data/multiple_linear_regression_data.csv` with the following content:

```csv
Feature1,Feature2,Target
1,2,5
2,3,7
3,4,9
4,5,11
5,6,13
```

You can load this dataset and use it with the `MultipleLinearRegression` model:

```ruby
require 'ml_ai'

# Create a Dataset from the CSV file
dataset = MLAI::Dataset.new('data/multiple_linear_regression_data.csv')

# Initialize the model
model = MLAI::MultipleLinearRegression.new

# Fit the model using the Dataset
model.fit(dataset: dataset, feature_columns: ['Feature1', 'Feature2'], target_column: 'Target')

# Make predictions
new_features = [[6, 7], [7, 8]]
new_predictions = model.predict(new_features)
puts "New Predictions: #{new_predictions}" # => [15.0, 17.0]
```

## Example: Cross-Validation with CSV Dataset

Cross-validation is also supported when working with CSV datasets. Here's how to perform cross-validation on a dataset:

```ruby
require 'ml_ai'

# Initialize the model
model = MLAI::MultipleLinearRegression.new(regularization: 0.01)

# Perform 3-fold cross-validation
average_mse = model.cross_validate(dataset: dataset, feature_columns: ["Feature1", "Feature2"], target_column: "Target", k: 3)
puts "Average Mean Squared Error across 3 folds: #{average_mse.round(4)}"
```
