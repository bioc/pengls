
# 0.1.0

First release

# 1.1.1

- Also apply spatial correction to intercept

# 1.1.2

- Allow penalty.factor to be user supplied

# 1.3.1

- Extend to MSE loss function
- Random fold splitting results in more even folds

# 1.3.2

- Show correct loss function when cv.pengls object is printed

# 1.15.1

- Return named coefficients

# 1.15.2

- Include citation to publication through CITATION file

# 1.21.1

 - Correct bug in 1-SE rule, which divided by number of observations rather than folds
 - Pass exclude correctly to pengls()
 - Attach xNames to cv.pengls too
 - Pass coords to makeBlockFolds to get correct spatial cross-validation
