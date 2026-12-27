# Encoding and scaling features in Python

How do you preserve the order of affluence levels without implying that one region ranks above another? This hands-on notebook uses a ten-row customer example to explore categorical encoding, compares two ways to scale numerical measurements from the Iris dataset, then combines both steps with a model in a scikit-learn pipeline.

[Open the notebook](<Data Pre-Processing (Encoding and Scaling Variables) - Python.ipynb>) · [View the Iris data](iris.csv)

## Choosing an encoding

The notebook creates the customer table in memory. Compare the original values with the new columns to see how each method represents a different kind of information.

| Field | Method | What to look for |
| --- | --- | --- |
| Gender | `OrdinalEncoder` with default order | The two observed categories become binary codes. The numbers carry no rank. |
| Affluency | Explicit ordinal mapping | Low, Medium and High map to 0, 1 and 2 in their natural order. |
| Region | One-hot encoding | Central, East and West each get an indicator column, avoiding an arbitrary ranking. |

## Scaling without data leakage

The notebook separates the four sepal and petal measurements from the class label, then splits 150 Iris records into 112 training rows and 38 test rows with `random_state=0`. Both scalers learn their parameters from the training set alone. The same transformations then apply to the held-out rows.

| Scaler | What it learns from each training feature |
| --- | --- |
| `StandardScaler` | The mean and standard deviation used to center and scale values. |
| `MinMaxScaler` | The minimum and maximum used to map the training range to [0, 1]. |

**Try it.** Compare the first five transformed rows in each example. A test value outside the training range can produce a min-max result below 0 or above 1. This is expected when the scaler uses only training data.

## Combining the steps in a pipeline

The final section generates 400 fictitious customers and uses a `ColumnTransformer` inside a `Pipeline` to encode, scale and classify them. Every step learns from the training rows alone. The fitted pipeline accepts raw data, including a region that was not in the training set.

The renewal label is simulated, so the accuracy score only demonstrates the workflow.

## Run locally

From the repository root, create a virtual environment with `python -m venv .venv`. Activate it with `.venv\Scripts\Activate.ps1` in Windows PowerShell or `source .venv/bin/activate` on macOS or Linux.

```sh
python -m pip install -r requirements.txt
python -m jupyter lab
```

Open the notebook in JupyterLab, select the environment's Python kernel and run the cells in order. Keep `iris.csv` beside the notebook. The [dependency list](requirements.txt) leaves versions open, so results may display differently across environments.
