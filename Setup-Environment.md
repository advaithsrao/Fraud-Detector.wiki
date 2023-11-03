- [Setup Repository](#setup-repository)
  - [**Step 1: Install Poetry**](#step-1-install-poetry)
  - [**Step 2: Install the Poetry Environment**](#step-2-install-the-poetry-environment)
  - [**Fix poety hang issue**](#fix-poety-hang-issue)
  - [**Step 3: Activate Poetry Shell**](#step-3-activate-poetry-shell)
  - [**Step 4: Store weight and biases keys to env**](#step-4-store-weight-and-biases-keys-to-env)


***

## Setup Repository

### **Step 1: Install Poetry**

```shell
curl -sSL https://install.python-poetry.org | python3 -
```

### **Step 2: Install the Poetry Environment**

```shell
poetry install
```

### **Fix poety hang issue**

> **Note:** If you face an issue of poetry hanging during installation (Specially on Ubuntu systems), do the below
> ```shell
> echo 'export PATH="~/.local/bin:$PATH"' >> ~/.bashrc
> echo 'export PYTHON_KEYRING_BACKEND=keyring.backends.null.Keyring' >> ~/.bashrc
> source ~/.bashrc
> poetry install
> ```


### **Step 3: Activate Poetry Shell**

```shell
poetry shell
```


### **Step 4: Store weight and biases keys to env**

Follow the steps [here](https://github.com/advaithsrao/Fraud-Detector/wiki/Integrate-weights-and-biases-api%E2%80%90key,-project-and-entity) to do so

***