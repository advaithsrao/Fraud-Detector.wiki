- [Load Preprocessed and Labeled Data from all sources](#load-preprocessed-and-labeled-data-from-all-sources)
- [Load Only Enron Data](#load-only-enron-data)
- [Run Preprocessing Pipeline](#run-preprocessing-pipeline)
- [Run Enron Labeler](#run-enron-labeler)
- [Run Mismatch Labeler](#run-mismatch-labeler)


## Load Preprocessed and Labeled Data from all sources

**The same steps can be found in scripts/load_data.py**

```python
import pandas as pd
from detector.preprocessor import Preprocessor
from detector.data_loader import LoadEnronData, LoadPhishingData, LoadSocEnggData
from detector.labeler import EnronLabeler, MismatchLabeler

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

# Run Mismatch Labeler
data = MismatchLabeler(data)()

# Run Data Splits
gold_fraud = pd.concat(
    [
        data[data['Source'] == 'Phishing Data'][data['Label'] == 1].head(500),
        data[data['Source'] == 'Social Engineering Data'][data['Label'] == 1].head(500)
    ],
    axis=0,
    ignore_index=True
)
gold_fraud['Split'] = 'Gold Fraud'

# For sanity_set, take first 5000 emails with Sender-Type = 'Internal'
sanity = data[
    (data['Sender-Type'] == 'Internal') & (data['Source'] == 'Enron Data')
].head(200000)
sanity['Split'] = 'Sanity'

# For train_set, take all data not in gold_fraud_set and sanity_set
train = data[
    ~data['Mail-ID'].isin(gold_fraud['Mail-ID']) & ~data['Mail-ID'].isin(sanity['Mail-ID'])
]

train['Split'] = 'Train'

#Concat data sources
data = pd.concat([gold_fraud, sanity, train], axis=0, ignore_index=True)

#Save data to csv
data.to_csv('<path_to_save_data>.csv', index=False, sep=',', lineterminator='\n')

```

***

## Load Only Enron Data

**Step 1: Use `LoadEnron()` util function to load enron data into a dataframe**

```python
from detector.data_loader import LoadEnronData

data_loader = LoadEnronData()
data = data_loader()

#save data to csv
data.to_csv('<path_to_save_enron_data>.csv', index=False, sep=',', lineterminator='\n')
```

> **Note:** For the above `<path_to_save_enron_data.csv>`, give the path `data/enron/maildir/`, which is the recommended default path, but if you would like to save it in a different path and load it into a dataframe, then change the path in `config.ini -> [data][enron]`


***

## Run Preprocessing Pipeline

```python
from detector.preprocessor import Preprocessor

preprocessor = Preprocessor()

clean_text = preprocessor(text)
```

***

## Run Enron Labeler

```python
from detector.labeler import EnronLabeler

labeler = EnronLabeler(data,needs_preprocessing = True)

data = labeler()
```

***

## Run Mismatch Labeler

```python
from detector.labeler import MismatchLabeler

labeler = MismatchLabeler(data)

data = labeler()
```
