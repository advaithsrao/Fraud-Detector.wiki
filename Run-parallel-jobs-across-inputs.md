- [Run a function in parallel jobs across different inputs](#run-a-function-in-parallel-jobs-across-different-inputs)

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