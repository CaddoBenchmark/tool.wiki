# Settings file

This benchmark is configured via simple configuration file. This file should be place in folder from which benchamark is started and named `settings.yaml`

## Semantics

`data.path` - place from which read `.caddo` file

`modules.model_initializer` - file with function to initialize model

`modules.data_preprocessor` - file with function to preprocess data

`modules.model_trainer` - file with function to train model

`modules.model_tester` - file with function to test model

`model.model_evaluator` - file with function to evaluate model

#### Sample
```yaml
data:
  path: 'sample-data/data'

modules:
  model_initializer: 'sample-data.wrapper-sample'
  data_preprocessor: 'sample-data.wrapper-sample'
  model_trainer: 'sample-data.wrapper-sample'
  model_tester: 'sample-data.wrapper-sample'
  model_evaluator: 'sample-data.wrapper-sample'
```

#### Note about directories
In python semantics nested directories are noted as dots (`.`) not slashes `/`