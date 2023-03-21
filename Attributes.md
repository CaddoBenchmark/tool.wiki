# Attributes

During each phase of benchmarking there is different subset of available *Attributes* to use. User is free to change them as benchmark goes.


## Attributes per phase


| Phase | Attributes available |
|------|---------------------|
| Preprocessing | RUNS, X_RAW, Y_RAW, X, Y |
| Init Model | RUNS, X_RAW, Y_RAW, X, Y, MODEL |
| Train | X (selected), Y (selected), MODEL |
| Test | X (selected), Y, MODEL |
| Evaluate | X (selected), Y, Y_TRUE, MODEL |

## Attributes usage

Attributes are implemented via simple Python `map`. This mean user can change them during runtime, however doing this reckless can cause falsified results.

To access attributes in any phase just use:
```python
attributes[Attributes.X] = ....
```