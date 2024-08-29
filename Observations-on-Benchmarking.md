# Observations on Benchmarking

Benchmarking the `MLAI` gem against `scikit-learn` in Python has provided several valuable insights, especially when comparing the two implementations side by side. This section outlines key observations made during the benchmarking process.

## Intermediary Results

Throughout the development process, a series of cases were encountered where intermediary computations—such as matrix operations and inversions—differed between the two implementations, sometimes significantly. However, these differences often had no impact on the final results, such as predictions, Mean Squared Error (MSE), or R-squared values. The underlying reason for this lies in how numerical computations are handled in each language.

## Language-Specific Matrix Computations and Precision Matters

The way matrices are computed and inverted can vary between Ruby and Python, especially considering the libraries and methods used. Differences in how these operations are optimized and executed can lead to slight variations in intermediate results. Additionally, floating-point arithmetic is handled differently in each language, influenced by factors such as precision, rounding methods, and how numbers are represented internally. Ruby and Python might employ distinct strategies to manage these computations, leading to the observed differences.

## Theory vs. Practice

These differences highlight the importance of understanding that while numerical algorithms are deterministic in theory, their practical implementations can introduce variability due to the intricacies of the programming languages and their respective libraries. Despite these variations, the ability of both implementations to yield virtually identical final results speaks to the robustness of the underlying mathematical principles. This also emphasizes the value of cross-referencing implementations in different environments to ensure the reliability and accuracy of the models developed.
