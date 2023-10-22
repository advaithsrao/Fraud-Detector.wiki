# Repository Setup

- [Repository Setup](#repository-setup)
  - [Setup Environment](#setup-environment)
  - [Load Enron Data](#load-enron-data)
  - [Run Preprocessing Pipeline](#run-preprocessing-pipeline)
  - [Run Enron Labeler](#run-enron-labeler)
  - [Run a function in parallel jobs across different inputs](#run-a-function-in-parallel-jobs-across-different-inputs)


## Setup Environment

**Step 1: Install Poetry**

```shell
curl -sSL https://install.python-poetry.org | python3 - --git https://github.com/python-poetry/poetry.git@master
```

**Step 2: Scikit Learn Package Dependency Issue fix(Temporary)**

```shell
# issue with sklearn and spacy dependancy - temp fix
echo "export SKLEARN_ALLOW_DEPRECATED_SKLEARN_PACKAGE_INSTALL=True" >> ~/.zshrc

source ~/.zshrc
```

**Step 3: Install the Poetry Environment**

```shell
poetry install
```

**Step 4: Activate Poetry Shell**

```shell
poetry shell
```

## Load Enron Data

**Step 1: Use `LoadEnron()` util function to load enron data into a dataframe**

```python
from utils.data_fetch import LoadEnronData

data_loader = LoadEnronData()
data = data_loader()

#save data to csv
data.to_csv('<path_to_save_enron_data>.csv', index=False, sep=',', lineterminator='\n')
```

> **Note:** For the above `<path_to_save_enron_data.csv>`, give the path `data/enron/maildir/`, which is the recommended default path, but if you would like to save it in a different path and load it into a dataframe, then change the path in `config.ini -> [data][enron]`


## Run Preprocessing Pipeline

```python
from utils.cleanup import Preprocessor

preprocessor = Preprocessor()

clean_text = preprocessor(text)
```

## Run Enron Labeler

```python
from detector.labeler import EnronLabeler

labeler = EnronLabeler(data,needs_preprocessing = True)

data = labeler()
```

## Run a function in parallel jobs across different inputs

```python
from joblib import Parallel, delayed

inputs = [] #Inputs as a list

def func_to_run(param):
    #Function to run
    return param**2

outputs = Parallel(n_jobs=4)(
    delayed(func_to_run)(param, data['Body'].tolist()) for param in inputs
)
```
