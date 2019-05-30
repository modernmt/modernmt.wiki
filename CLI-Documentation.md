ModernMT comes with a Command Line Interface (CLI) that allows the user to control most of the features of MMT via a simple and powerful interface.

## Commands
All commands are called from a shell as follows:
```
mmt [-h] ACTION [args]
```
where the parameters `args` depend on the specific `ACTION`.

### Train
* [[mmt create|CLI mmt create]]: create an engine

### Handle engines
* [[mmt start| CLI mmt start]]: start an engine
* [[mmt stop|CLI mmt stop]]: stop an engine
* [[mmt status|CLI mmt status]]: monitor the status of the engines

### Translate
* [[mmt translate|CLI mmt translate]]: translate a given input
* [[mmt evaluate|CLI mmt evaluate]]: evaluate the performance on a given test set

### Handle memories
* [[mmt memory|CLI mmt memory]]: handle the engine [memories](https://github.com/modernmt/modernmt/wiki#memory)