- [RoBERTa model training](#roberta-model-training)

***

Kindly follow the relevant steps below for the experiment you would like to run

> `**Note:**` Please make sure to setup everything before running the desired experiment. [Setup Steps](https://github.com/advaithsrao/Fraud-Detector/wiki/Setup-Environment)

## RoBERTa model training

```python3
#from the main repository folder, do

poetry run python3 -m pipelines.roberta_trainer --num_epochs 40 --batch_size 128 --num_labels 2

```

***