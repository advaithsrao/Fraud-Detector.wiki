# Repository Setup

- [Repository Setup](#repository-setup)
  - [Setup Repository](#setup-repository)
  - [Load Preprocessed and Labeled Data from sources](#load-preprocessed-and-labeled-data-from-sources)
    - [Load Only Enron Data](#load-only-enron-data)
    - [Run Preprocessing Pipeline](#run-preprocessing-pipeline)
    - [Run Enron Labeler](#run-enron-labeler)
  - [Run a function in parallel jobs across different inputs](#run-a-function-in-parallel-jobs-across-different-inputs)
  - [Git Upload Large Files](#git-upload-large-files)



***

## Setup Repository

**Step 1: Install Poetry**

```shell
curl -sSL https://install.python-poetry.org | python3 -
```

**Step 2: Install the Poetry Environment**

```shell
poetry install
```


> **Note:** If you face an issue of poetry hanging during installation (Specially on Ubuntu systems), do the below
> ```shell
> echo 'export PATH="~/.local/bin:$PATH"' >> ~/.bashrc
> echo 'export PYTHON_KEYRING_BACKEND=keyring.backends.null.Keyring' >> ~/.bashrc
> source ~/.bashrc
> poetry install
> ```


**Step 3: Activate Poetry Shell**

```shell
poetry shell
```

***

## Load Preprocessed and Labeled Data from sources

```python
from utils.data_fetch import LoadEnronData, LoadPhishingData, LoadSocEnggData
from detector.labeler import EnronLabeler
from utils.cleanup import Preprocessor
import swifter

data = {
    loader.__name__: loader().__call__() for loader in [LoadEnronData, LoadPhishingData, LoadSocEnggData]
}

#Run Enron Labeler
data['LoadEnronData'] = EnronLabeler(data['LoadEnronData'], needs_preprocessing=True)()

#Preprocess the other 2 datasets
data['LoadPhishingData']['Body'] = data['LoadPhishingData']['Body'].swifter.apply(Preprocessor())
data['LoadSocEnggData']['Body'] = data['LoadSocEnggData']['Body'].swifter.apply(Preprocessor())

#Concatenate the 3 data sources into 1
data = pd.concat(
    [
        df for df in data.values()
    ], 
    axis=0, 
    ignore_index=True
)

```

***

### Load Only Enron Data

**Step 1: Use `LoadEnron()` util function to load enron data into a dataframe**

```python
from utils.data_fetch import LoadEnronData

data_loader = LoadEnronData()
data = data_loader()

#save data to csv
data.to_csv('<path_to_save_enron_data>.csv', index=False, sep=',', lineterminator='\n')
```

> **Note:** For the above `<path_to_save_enron_data.csv>`, give the path `data/enron/maildir/`, which is the recommended default path, but if you would like to save it in a different path and load it into a dataframe, then change the path in `config.ini -> [data][enron]`


***

### Run Preprocessing Pipeline

```python
from utils.cleanup import Preprocessor

preprocessor = Preprocessor()

clean_text = preprocessor(text)
```

***

### Run Enron Labeler

```python
from detector.labeler import EnronLabeler

labeler = EnronLabeler(data,needs_preprocessing = True)

data = labeler()
```

***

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

***

## Git Upload Large Files

1. Download and Install Git LFS Extension

```bash
git lfs install
```

2. Track Large Files

Use the git lfs track command to specify which files should be tracked by Git LFS. Replace <file_name> with the name of the file you want to track. If you need to track all files within a folder, use git lfs track <folder_name>/*.

```bash
git lfs track <file_name>

#or for folders

git lfs track <folder_name>/*
```

3. Add .gitattributes File:

```bash
git add .gitattributes
```

4. Add and Commit Files
   
Use git add to stage the files you want to commit. Replace <files> with the specific file names or paths you want to add.

```bash
git add <file_name>
git commit -m "Add <file_name>"
```

5. Push to Remote Branch:

Push your changes to a remote branch using git push. Replace origin with your remote repository name and branch with the name of the branch to which you want to push your changes.

```bash
git push origin branch
```