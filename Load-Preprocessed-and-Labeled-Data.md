- [Load Preprocessed and Labeled Data from sources](#load-preprocessed-and-labeled-data-from-sources)
- [Load Only Enron Data](#load-only-enron-data)
- [Run Preprocessing Pipeline](#run-preprocessing-pipeline)
- [Run Enron Labeler](#run-enron-labeler)


## Load Preprocessed and Labeled Data from sources

**The same steps can be found in scripts/load_data.py**

```python
import pandas as pd
from utils.data_fetch import LoadEnronData, LoadPhishingData, LoadSocEnggData
from utils.cleanup import Preprocessor
from detector.labeler import EnronLabeler, sha256_hash

import swifter

data = {
    loader.__name__: loader().__call__() for loader in [LoadEnronData, LoadPhishingData, LoadSocEnggData]
}

#Run Enron Labeler
data['LoadEnronData'] = EnronLabeler(data['LoadEnronData'], needs_preprocessing=True)()

#Preprocess the other 2 datasets
data['LoadPhishingData']['Body'] = data['LoadPhishingData']['Body'].swifter.apply(Preprocessor())
data['LoadSocEnggData']['Body'] = data['LoadSocEnggData']['Body'].swifter.apply(Preprocessor())

#Note down source of data
data['LoadEnronData']['Source'] = 'Enron'
data['LoadPhishingData']['Source'] = 'Phishing'
data['LoadSocEngg']['Source'] = 'Social Engineering'


#Concatenate the 3 data sources into 1
data = pd.concat(
    [
        df for df in data.values()
    ], 
    axis=0, 
    ignore_index=True
)

data['Mail_ID'] = data['Body'].swifter.apply(sha256_hash)

#save data to csv
data.to_csv('<path_to_save_data>.csv', index=False, sep=',', lineterminator='\n')

```

***

## Load Only Enron Data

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

## Run Preprocessing Pipeline

```python
from utils.cleanup import Preprocessor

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
