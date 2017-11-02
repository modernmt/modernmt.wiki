Starting from [release 2.0](https://github.com/ModernMT/MMT/releases/tag/v2.0), ModernMT supports multilingual engines. This means that you can use a single ModernMT system to handle multiple language directions.

Phrase-based engines do not fully support the multilingual feature; more in detail, a single phrase-based engine, by itself, can only translate from one single language to another.
Therefore, in a multilingual scenario we advice to employ neural engines. 


## Multilingual neural engine ##

Differently from phrase-based engines, a single neural engine can support *by itself* multiple language directions.

To create and deploy a multilingual neural engine:

- For each translation direction you want to support, create and train a separate neural engine

- Create in your `<your_mmt_home>/engines` a new empty folder for your neural engine; for the sake of simplicity, let's call it `neural`.

- Create the following folders:
   * `<your_mmt_home>/engines/neural/models`
   * `<your_mmt_home>/engines/neural/models/aligner`
   * `<your_mmt_home>/engines/neural/models/context`
   * `<your_mmt_home>/engines/neural/models/db`
   * `<your_mmt_home>/engines/neural/models/decoder`

- Merge the *aligner* models.  
To do this, for each engine you have trained, copy the content of its `/models/aligner` folder in the `<your_mmt_home>/engines/neural/models/aligner` folder;

- Merge the *decoder* models.  
To do this, for each engine you have trained, copy the content of its `/models/decoder` folder in the `<your_mmt_home>/engines/neural/models/decoder` folder;

- Remove the *decoder* memories.  
To do this, remove the `<your_mmt_home>/engines/neural/models/decoder/memory` folder;

- Update the *decoder* configuration.  
To to this, edit your `<your_mmt_home>/engines/neural/models/decoder/model.conf` file:
for each language pair you want to support, add in the file a new line 
`model.<src_lang>__<trg_lang> = model.<src_lang>__<trg_lang>`.  

- After that, create the `<your_mmt_home>/engines/neural/engine.xconf` file of your `neural` engine as described in our [advanced configurations page](advanced-configurations).

- Start the `neural` engine.

Congratulations! Your multilingual neural ModernMT engine should now be working.  
You can test it by making separate translation requests for each of your language pairs.