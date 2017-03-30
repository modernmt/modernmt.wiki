# Frequently Asked Questions

### Q: How can I run multiple engines on the same machine?
A: It's very easy. First, you can create your engines one by one with the `mmt create` command. 
You must choose different names for the engines: if you don't, all engines will use the name "default" so each new engine will overwrite the previous one. You can choose engine names with the `-e` option in `mmt create`.
Example:

```bash
$ ./mmt create en it examples/data/train -e engine1
$ ./mmt create it en examples/data/train -e engine2

```

After that, you can start your engines one by one with the `./mmt start` command. 
Each engine must use different logic ports of your machine, so make sure to pass correct values for all the necessary options: 
`-p` (for API port; default value: 8045), 
`--cluster-port` (default value: 5016), 
`--datastream-port` (default value: 9092)
`--db-port` (default value: 9042) 

Example:

```bash
# this way engine1 will use the default values for all ports...
$ ./mmt start -e engine1
# ...and engine2 will use different values
$ ./mmt start -e engine2 -p 8046 --cluster-port 5017 --datastream-port 9093 --db-port 9043
```
