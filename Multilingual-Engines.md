Starting from [release 2.0](https://github.com/ModernMT/MMT/releases/tag/v2.0), ModernMT supports multilingual engines. This means that you can use a single ModernMT system to handle multiple language directions.

Phrase-based engines do not fully support the multilingual feature; more in detail, a single phrase-based engine, by itself, can only translate from one single language to another.
Therefore, in a multilingual scenario we advice to employ neural engines. 


## Multilingual neural engine ##

Differently from phrase-based engines, a single neural engine can support *by itself* multiple language directions. The following example explains in detail how to create and deploy a multilingual neural engine.

Let's say you want to start an *en-it* and *en-de* engine.

### Train engines
First of all, open a shell in your ModernMT home folder.  
Create and train two separate neural engines like this:

```bash
./mmt create en it /path/to/your/en_it/files -e enit --neural
```

```bash
./mmt create en de /path/to/your/en_de/files -e ende --neural
```

### Create the filesystem structure for your engines
After that, create the new folders for your multilingual engine. For instance, let's call it `multilingual`: 
```bash 
mkdir -p engines/multilingual/models/aligner   \
      -p engines/multilingual/models/context   \
      -p engines/multilingual/models/db        \
      -p engines/multilingual/models/decoder
```


### Merge the *aligner* models.  
To do this, just copy the contents the `/models/aligner` folders of your original engines:
```bash 
cp -r engines/enit/models/aligner/* engines/multilingual/models/aligner
cp -r engines/ende/models/aligner/* engines/multilingual/models/aligner
```


### Merge the *decoder* models.  
To do this, just copy the contents the `/models/decoder` folders of your original engines:

```bash 
cp -r engines/enit/models/decoder/* engines/multilingual/models/decoder
cp -r engines/ende/models/decoder/* engines/multilingual/models/decoder
```

### Remove the *decoder* memories.  
To do this, remove the contents from `<your_mmt_home>/engines/multilingual/models/decoder/memory` folder:
```bash 
rm -r  engines/multilingual/models/decoder/memory/*
```


### Update the *decoder* configuration.  
To do this, edit your `engines/multilingual/models/decoder/model.conf` file.  
`model.conf` must contain a line that associates each language pair to the relative path of the corresponding model files name (all the model files for a pair have same name and different extensions).

```bash
srcLang__trgLang = relative/path/and/model/files/name
```

In our example, the en->it model files have name `model.en__it`, and the en->de model files have name `model.en__de`; they are all in the same folder as `model.conf`.  
Therefore, `model.conf` should look like this:
```bash
en__it = model.en__it
en__de = model.en__de
```

### Configuration file  
After that, it is necessary to  create the `engines/multilingual/engine.xconf` file. To write a valid `engine.xconf` file, please follow our [advanced configurations page](advanced-configurations).

It should look like this:

```xml
<node xsi:schemaLocation="http://www.modernmt.eu/schema/config mmt-config-1.0.xsd"
      xmlns="http://www.modernmt.eu/schema/config"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
   <engine type="neural">
      <languages>
          <pair source="en" target="it" />
          <pair source="en" target="de" />
      </languages>
      <!-- Assuming that alignment was disabled during the initial engines training; set to true otherwise -->
      <aligner enabled="false" />
   </engine>
</node>
```



### Test your multilingual engine
You can test it asking it to translate in any of the supported language pairs:
   * ```curl "http://localhost:8045/translate?q=hello&source=en&target=it" | python -mjson.tool```
   * ```curl "http://localhost:8045/translate?q=hello&source=en&target=de" | python -mjson.tool```

### What data does my multilingual engine contain now?
The `multilingual` engine created in this way has inherited from the original engines: 
- the decoder translation model
- and alignment model

It has not retained any of the original memories data for context analysis. To restore those memories for context analysis too, you can just import those memories back with the [specific import API](api-add-to-memory).