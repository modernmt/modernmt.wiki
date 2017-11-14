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
  
  
### Q: I notice my engine is slower right after the startup, is there something I can do?
A: Yes, you can perform a warm-up before starting your engine.  
After your engine has been created, please run this command from your MMT root folder:
```bash
find engines/<your_engine_name>/models/ -type f -exec dd if={} of=/dev/null bs=1024000 \;
```
This will fill your OS RAM buffer with all the models for your engine.  
This way your models will be accessed faster, boosting your performances since the very beginning of the engine runtime.


### Q: Sometimes I have a problem with specific files when using them to train an engine, or when adding them to an already trained engine. Why does this happen? 

A: That may depend on the file structure or encoding.
If the file is a TMX, please make sure that it follows the TMX structure rules.
It may also depend on the file encoding; by design, ModernMT only supports UTF-8 encoded files. 
If your files are not already encoded with UTF-8, please convert them to UTF-8 before using them in MMT. 