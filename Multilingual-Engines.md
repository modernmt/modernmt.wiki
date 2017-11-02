Starting from [release 2.0](https://github.com/ModernMT/MMT/releases/tag/v2.0), ModernMT supports multilingual engines. This means that you can use a single ModernMT system to handle multiple language directions.

Phrase-based engines do not fully support the multilingual feature; more in detail, a single phrase-based engine, by itself, can only translate from one single language to another.
Therefore, in a multilingual scenario we advice to employ neural engines. 


## Multilingual neural engine ##

Differently from phrase-based engines, a single neural engine can support *by itself* multiple language directions. The following example should explain in detail how to create and deploy a multilingual neural engine.

Let's say you want to start an *en-it* and *en-de* engine.

- First of all, create and train two separate neural engines like this:
   * `./mmt create en it /path/to/your/en_it/files -e enit`
   * `./mmt create en de /path/to/your/en_de/files -e ende`

- After that, create the new folders for your multilingual engine. For instance, let's call it `multilingual`: 
   * `mkdir <your_mmt_home>/engines/multilingual`
   * `mkdir <your_mmt_home>/engines/multilingual/models`
   * `mkdir <your_mmt_home>/engines/multilingual/models/aligner`
   * `mkdir <your_mmt_home>/engines/multilingual/models/context`
   * `mkdir <your_mmt_home>/engines/multilingual/models/db`
   * `mkdir <your_mmt_home>/engines/multilingual/models/decoder`

- Merge the *aligner* models.  
To do this, just copy the contents the `/models/aligner` folders of your original engines:
   * `cp -R  <your_mmt_home>/engines/enit/models/aligner/* <your_mmt_home>/engines/multilingual/models/aligner`
   * `cp -R  <your_mmt_home>/engines/ende/models/aligner/* <your_mmt_home>/engines/multilingual/models/aligner`

- Merge the *decoder* models.  
To do this, just copy the contents the `/models/decoder` folders of your original engines:
   * `cp -R  <your_mmt_home>/engines/enit/models/decoder/* <your_mmt_home>/engines/multilingual/models/decoder`
   * `cp -R  <your_mmt_home>/engines/ende/models/decoder/* <your_mmt_home>/engines/multilingual/models/decoder`


- Remove the *decoder* memories.  
To do this, remove the contents from `<your_mmt_home>/engines/multilingual/models/decoder/memory` folder:
   * `rm -r  <your_mmt_home>/engines/multilingual/models/decoder/memory/*`


- Update the *decoder* configuration.  
To to this, edit your `<your_mmt_home>/engines/multilingual/models/decoder/model.conf` file to make it contain a line for each language pair you want to support:
   ```bash
      model.en__it = model.en__it
      model.en__de = model.en__de
   ```

- After that, create the `<your_mmt_home>/engines/multilingual/engine.xconf` file as described in our [advanced configurations page](advanced-configurations). It should look like this:

```bash
<node xsi:schemaLocation="http://www.modernmt.eu/schema/config mmt-config-1.0.xsd"
      xmlns="http://www.modernmt.eu/schema/config"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
   <engine type="neural">
      <languages>
          <pair source="en" target="it" />
          <pair source="en" target="de" />
      </languages>
   </engine>
</node>
```

- Start the `multilingual` engine:
`./mmt start -e multilingual`

Congratulations! You have just completed your new multilingual engine!

You can test it asking it to translate in any of the supported language pairs:
   * ```curl "http://localhost:8045/translate?q=hello&source=en&target=it" | python -mjson.tool```
   * ```curl "http://localhost:8045/translate?q=hello&source=en&target=de" | python -mjson.tool```

NOTE: the `multilingual` engine created in this way only contains the translation and alignment models from the original neural engines. It does not retain any of their memories for context analysis purposes.
To restore those memories for context analysis too, you can just import those memories back with the [specific import API](api-add-to-memory).