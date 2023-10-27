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
