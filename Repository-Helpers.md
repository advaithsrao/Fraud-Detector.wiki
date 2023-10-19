# Repository Setup

- [Repository Setup](#repository-setup)
  - [Setup Environment](#setup-environment)
  - [Load Enron Data](#load-enron-data)
  - [Run Preprocessing Pipeline](#run-preprocessing-pipeline)
  - [Run a function in parallel jobs across different inputs](#run-a-function-in-parallel-jobs-across-different-inputs)

## Setup Environment

**Step 1: Install Poetry**

```shell
pip3 install poetry
```

**Step 2: Install the Poetry Environment**

```shell
poetry install
```

**Step 3: Activate Poetry Shell**

```shell
poetry shell
```

## Load Enron Data

**Step 1: Download Data from Enron Download URL**

```shell
https://www.cs.cmu.edu/~enron/enron_mail_20150507.tar.gz <- Download Data from this path
```

**Step 2: Unzip the folder to some path <path_to_enron> and reference the path in `config.ini`**

```ini
;in config file
[data]
enron = <path_to_enron>
```

**Step 3: Use `LoadEnron()` util function to load enron data into a dataframe**

```python
from utils.data_fetch import LoadEnronData

data_loader = LoadEnronData()
data = data_loader()

#save data to csv
data.to_csv('<path_to_save_enron_data>.csv', index=False, sep=',', lineterminator='\n')
```

## Run Preprocessing Pipeline

```python
from utils.cleanup import Preprocessor

preprocessor = Preprocessor()

clean_text = preprocessor(text)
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
