- [Standalone RoBERTa model training](#standalone-roberta-model-training)
- [SLURM RoBERTa model training for GPU](#slurm-roberta-model-training-for-GPU)
  - [Step 1: Create a shell script file to run using SLURM manager with the following contents](#step-1-create-a-shell-script-file-to-run-using-slurm-manager-with-the-following-contents)
  - [Step 2: Run the shell script using `sbatch`](#step-2-run-the-shell-script-using-sbatch)
- [Standalone SVM model training](#standalone-svm-model-training)

***

Kindly follow the relevant steps below for the experiment you would like to run

> `Note:` Please make sure to setup everything before running the desired experiment. [Setup Steps](https://github.com/advaithsrao/Fraud-Detector/wiki/Setup-Environment)

## Standalone RoBERTa model training

```python3
#from the main repository folder, do
poetry run python3 -m pipelines.roberta_trainer --num_epochs 40 --batch_size 128 --num_labels 2 --device 'cpu'

```

***

## SLURM RoBERTa model training for GPU

### Step 1: Create a shell script file to run using SLURM manager with the following contents

```shell
#!/bin/bash -l
#SBATCH -G 2
#SBATCH --output=roberta_fraud_detector.log
#SBATCH --time=7-00:00:00
#SBATCH --mem=80G 

cd <path_to_fraud_detector>
poetry shell
python3 -m pipelines.roberta_trainer --num_epochs 20 --batch_size 8 --num_labels 2 --device 'cuda'
```

### Step 2: Run the shell script using `sbatch`

```shell
sbatch <shell_file_from_step1>.sh
```

> `Note:` You can use `squeue` to view the status of your SLURM batch run 


***

## Standalone SVM model training

```python3
#from the main repository folder, do
poetry run python3 -m pipelines.svm_trainer --num_labels 2 --C 10 --kernel 'rbf'

```
