# Benchmarking with Python

Benchmarking your Ruby implementations against established libraries like `scikit-learn` in Python can provide valuable insights into the performance and accuracy of your models. This section covers how to set up and run benchmarks to compare your `MLAI` models with those from `scikit-learn`.

## Why Benchmark with Python?

`scikit-learn` is one of the most widely used libraries for machine learning in Python. By benchmarking your Ruby models against `scikit-learn`, you can ensure that your models are performing accurately and efficiently. This process also helps in identifying any discrepancies between implementations and allows you to make necessary adjustments.

## Setting Up the Python Environment

Before running benchmarks, ensure that you have Python installed along with `scikit-learn`. You can install `scikit-learn` using `pip`:

```bash
$ pip install scikit-learn
```

# Running a Benchmark

For each Ruby example provided in the `MLAI` gem, there is a corresponding Python benchmark script that uses `scikit-learn`. These scripts are located in the `benchmarks` directory of the project.

## Example: Simple Linear Regression

Here’s how you can run a Python benchmark for a simple linear regression model:

```bash
$ python3 benchmarks/simple_linear_regression_benchmark.py
```

This script will output the coefficients, predictions, and evaluation metrics (e.g., Mean Squared Error, R-squared) for comparison with the Ruby implementation.

## Example: Multiple Linear Regression

Similarly, to benchmark a multiple linear regression model, you can run:

```bash
$ python3 benchmarks/multiple_linear_regression_benchmark.py
```

## Example: Cross-Validation

For models that use cross-validation, you can run the corresponding Python benchmark:

```bash
$ python3 benchmarks/energy_consumption_prediction_benchmark.py
```

# Interpreting the Results

After running the benchmarks, you can compare the outputs from the Ruby and Python implementations. Look for similarities in the final predictions, Mean Squared Error (MSE), and R-squared values. While intermediary computations (such as matrix operations) might differ between the two languages, the final results should align closely.

## Example Output Comparison

```bash
# Python Output
Coefficients: [ 0. 50. 50.]
Intercept: 1500.0
Predictions: [3000. 3500. 4000. 4500. 5000. 5500. 6000. 6500. 7000. 7500.]
MSE: 0.0
R-squared: 1.0
Predicted energy consumption for the new building: 8000.0 kWh

# Ruby Output
Coefficients: [0.0, 50.0, 50.0]
Intercept: 1500.0
Predictions: [3000.0, 3500.0, 4000.0, 4500.0, 5000.0, 5500.0, 6000.0, 6500.0, 7000.0, 7500.0]
MSE: 0.0
R-squared: 1.0
Predicted energy consumption for the new building: 8000.0 kWh
```

There are examples available in the `examples` directory. For instance:

```bash
ruby examples/energy_consumption_prediction.rb
```