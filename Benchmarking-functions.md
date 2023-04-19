# Benchamrking functions

To provide as much flexibility as possible each user has to implement few functions that are responsible for handling functionalities specific for each model under benchmark.

Mentioned functions could be stashed in one big file, or scattered around in few smaller files. For better reusability we suggest to put each function into separate file.

It is worth to mention that each function has access to `attributes` variable, more about this variable and attributes idea could be read [here](https://github.com/CaddoBenchmark/tool/wiki/Attributes).

Sample file with all functions could be found in `sample-data` directory. This file can be used as template to implement own functionalities.

## 🪠 `preprocess` function

This function provide place to make all needed preprocessing on data. As and input function is provided with `X_RAW` and `Y_RAW`. They can be obtained from `attributes` variable via proper keys. Only output expected is to write some data into X and Y keys in `attributes` variable.

The simplest implementation is to rewrite `X_RAW` and `Y_RAW` into `X` and `Y`.

```python
def preprocess(attributes) -> {}:
    from caddo_tool.modules import Attributes
    attributes[Attributes.X] = attributes[Attributes.X_RAW]
    attributes[Attributes.Y] = attributes[Attributes.Y_RAW]
    return attributes
```

Available attributes: **X_RAW**, **Y_RAW**, **RUNS**, **STORE**

Attributes to add as result of this function: **X**, **Y**


## ✏️ `init_model` function

In this place user is asked to provide fully initialized model, which will be trained and tested later on.

Sample implementation:
```python
def init_model(attributes) -> {}:
    from sklearn.tree import DecisionTreeClassifier
    from caddo_tool.modules import Attributes
    attributes[Attributes.MODEL] = DecisionTreeClassifier()
    return attributes
```

Available attributes: **X_RAW**, **Y_RAW**, **RUNS**, **X**, **Y**, **STORE**

Attributes to add as result of this function: **MODEL**


## ⚔️ `train` function

Now user has to implement function that will make training on previously prepared data and model. As input to this function only subset of `X` and `Y` is provided. For each fold this subset will be different, but can be accessed via this same `attributes` variable.

Sample implementation to use with `DecisionTree`
```python
def train(attributes) -> {}:
    from caddo_tool.modules import Attributes
    attributes[Attributes.MODEL].fit(attributes[Attributes.X], attributes[Attributes.Y])
    return attributes
```

Available attributes: **X**, **Y**, **MODEL**, **STORE**

Attributes to add as result of this function: **NONE**


## 🧪 `test` function

Implementation of this function is responsible for testing results of training made in previous step. This function is provided with `MODEL` and  subset of X in `attributes` variable - different than used in `train` function. User is responsible for providing `Y`s predicted by `MODEL`

Sample implementation for `DecissionTree`
```python
def test(attributes) -> {}:
    from caddo_tool.modules import Attributes
    attributes[Attributes.Y] = attributes[Attributes.MODEL].predict(attributes[Attributes.X])
    return attributes
```

Available attributes: **X**, **MODEL**, **STORE**

Attributes to add as result of this function: **Y**


# 📊 `evaluate` function

Last function to implement by user it `evaluate` function. In this function user can write his / her own method of measuring quality of results provided by `MODEL`. User is provided with predicted `Y`s real Y `Y_TRUE`, `X` and `MODEL`. This step is fired after each `test` step

Sample implementation for `DecisionTree` to calculate accuracy:

```python
def evaluate(attributes):
    acc = accuracy_score(attributes[Attributes.Y_TRUE], attributes[Attributes.Y]) - random.randint(3, 9) / 50
    if 'acc' not in attributes[Attributes.STORE]:
        attributes[Attributes.STORE]['acc'] = [acc]
    else:
        attributes[Attributes.STORE]['acc'].append(acc)
    return attributes
```

Available attributes: **X**, **Y**, **Y_TRUE**, **MODEL**, **STORE**

Attributes to add as result of this function: **NONE_REQUIRED** (but probably you want to save metrics into `STORE` attribute)

# 📊 `summarize` function
This function is run after all tests and give you access to all data collected during testing and training. This step allows you to summarize all tests made (you will be interested in metrics you have saved in `evaluate` the most). Here for example you can generate some figures or pdfs.

Sample implementation generating and saving figures (not that `acc` and `rec` metrics must be calculated in `evaluate` step)

```python
def summarize(attributes):
    from caddo_tool.modules.attributes import Attributes
    import matplotlib.pyplot as plt
    acc = attributes[Attributes.STORE]['acc']
    runs = [x for x in range(len(acc))]
    print(acc)
    plt.plot(runs, acc)
    plt.savefig('fig.png')
```

Available attributes: **X**, **Y**, **MODEL**, **STORE**

Attributes to add as result of this function: **NONE_REQUIRED**