- [Setup Repository](#setup-repository)
  - [**Step 1: Install Poetry**](#step-1-install-poetry)
  - [**Step 2: Install the Poetry Environment**](#step-2-install-the-poetry-environment)
  - [**Fix poety hang issue**](#fix-poety-hang-issue)
  - [**Step 3: Activate Poetry Shell**](#step-3-activate-poetry-shell)
  - [**Step 4: Store weight and biases keys to env**](#step-4-store-weight-and-biases-keys-to-env)
  - [**Step 5: For GPU-Specific Runs**](#step-5-for-gpu-specific-runs)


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


### **Step 5: For GPU-Specific Runs**

If you are running the fraud detector on a GPU job, kindly run the below line to update torch for GPU. We will be using CUDA=11.8 version of the package, so kindly upgrade your CUDA version to 11.8. You can check your CUDA version using `nvcc --version`.

```shell
poetry run pip3 uninstall scipy torch torchvision torchtext \
&& poetry run pip3 install --force-reinstall --no-cache-dir scipy==1.11.3 \
&& poetry run pip3 install --no-cache-dir --force-reinstall torch==2.1.0+cu118 torchvision==0.16.0+cu118 torchtext -f https://download.pytorch.org/whl/torch_stable.html

```

***
