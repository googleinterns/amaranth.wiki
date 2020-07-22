## Introduction

The goal of the Amaranth ML model is to classify dishes as low calorie or high calorie based on their title. To train this model, we made use of the [FDC Dataset](https://fdc.nal.usda.gov/download-datasets.html), which provides nutritional info on a multitude of products and dishes. Originally, this model was to be continually revised and updated to accommodate additional input modalities such as images, as well as additional outputs such as high/low fat, vegetable dense or not, etc. However, due to time constraints, we've opted to forego additions to the ML model in favor of a practical application of the model: the Amaranth Chrome Extension. More info about that coming soon.

[What is "high calorie" and what is "low calorie"?](https://github.com/googleinterns/amaranth/wiki/Amaranth-ML:-Data-Analysis#what-is-low-calorie-and-what-is-high-calorie)

## Design

![Amaranth ML Model Design Diagram](https://raw.githubusercontent.com/googleinterns/amaranth/master/docs/img/model.png)

###### *The ‘?’ in input & output dimensions denotes batch size and can be ignored.*

The input for the model is up to 43 words (zero-padded if needed) which are encoded with one-hot encoding. The size of the OHE vector is based on the number of unique words which occur in the FDC dataset, currently calculated to be about 270,000 after data cleaning. These words are all converted into a dense embedding in 21 dimensions, which was picked based on an empirical rule of thumb in Google’s [Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course): dimensions = (possible values)1/4. The embedding is then flattened, fed through 2 more dense layers, and finally connected to the 3 output nodes. One output node represents the probability that a dish is high-calorie, one output represents average-calorie, and one output represents low-calorie. These outputs are processed by a softmax function, and the highest probability output is chosen. In total, the model has over four million trainable parameters.
The optimizer used for this model is [Adam](https://www.tensorflow.org/api_docs/python/tf/keras/optimizers/Adam). The chosen loss function is [Categorical Cross Entropy](https://www.tensorflow.org/api_docs/python/tf/keras/losses/CategoricalCrossentropy) to account for the multi-class classification nature of the model and it’s outputs. Currently, the metrics being tracked by this model are Accuracy, specifically [Categorical Accuracy](https://www.tensorflow.org/api_docs/python/tf/keras/metrics/CategoricalAccuracy), [Precision](https://www.tensorflow.org/api_docs/python/tf/keras/metrics/Precision), [Recall](https://www.tensorflow.org/api_docs/python/tf/keras/metrics/Recall), [F1 Score and per-category F1 Score](https://www.tensorflow.org/addons/api_docs/python/tfa/metrics/F1Score). The confusion matrix of the model's performance on the held-out set is also tracked.

## Performance

After training for ten epochs, the model achieved the following performance on the held-out testing data set:

### Metrics

- Categorical Accuracy: 83%
- Precision: 0.84
- Recall: 0.82
- F1 Score: 0.82
- Per-Category F1 Score:
  - Low-Calorie: 0.83
  - Average-Calorie: 0.76
  - High-Calorie: 0.88

### Confusion Matrix on held-out set

| | Predicted Low-Calorie | Predicted Average-Calorie | Predicted High-Calorie |
| --- | --- | --- | --- |
| **Actual Low-Calorie** | 11220 | 1510 | 690 |
| **Actual Average-Calorie** | 1728 | 12418 | 2629 |
| **Actual High-Calorie** | 701 | 1945 | 21505 |

## Areas for future improvement

- Model structure: Output format may have to be re-visited if more nutrition predictions are added to the model.
- Optimizer: Adam was chosen for no particular reason. More research and benchmarking should be done to determine which optimizers would be best for this model.
- Regularization: There is currently no incentive to keep the model simple.