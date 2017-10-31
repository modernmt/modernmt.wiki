# How to prepare your data

The easy way to increase the quality is to add more in-domain data.
MMT uses standard sentence aligned corpora, in the format of either TMX files or in couples of parallel files representing memories.  

Note: *by design, ModernMT requires corpora files to be UTF-8 encoded.* If your files are not already encoded in this format, please convert them to UTF-8 before trying to use them

Example:
```
data/microsoft.en
data/microsoft.fr
data/europarl.en
data/europarl.fr
data/wmt10.en
data/wmt10.fr
```

In general:
```
memory-name.(2 letters iso lang code|5 letters RFC3066)
```

Note: memory-name must be [a-zA-Z0-9] only, without spaces.  

## Add monolingual data

The MMT language model is created with the target of the parallel data and extra monolingual data provided by the user.

To add monolingual data just add a LM-NAME.target_lang to the train folder.

Example:
```
data/my_monolingual_data.fr
data/microsoft.en
data/microsoft.fr
data/europarl.en
data/europarl.fr
data/wmt10.en
data/wmt10.fr
```

## Get more data

If you need more data there is a good collection here:

* Parallel data: [Opus Website](http://opus.lingfil.uu.se) (moses format)
    * [Opus CLI](https://github.com/yonkornilov/opus-api)
* Monolingual data: [statmt.org](http://statmt.org/ngrams/)


# Creating a large translation model

You can create a 1B words phrase-based engine in around 3 hours of training using 16 Cores and 30GB of RAM.

If you want to try, you can download the [WMT 10 Corpus](http://www.statmt.org/wmt10/training-giga-fren.tar) corpus from here:

```
$ wget http://www.statmt.org/wmt10/training-giga-fren.tar
```

Untar the archive and place the unzipped giga-fren.release2.XX corpus in a training directory (eg. wmt-train-dir) and run:

```bash
$ ./mmt create en fr wmt-train-dir
```

The corpus contains 575,799,111 source tokens and 1,247,735,635 total words.

# Engine Creation
Once you have collected all the data you want to use for your engine, you need to create it.  

To create a *phrase-based engine*, just open a shell and run:
```bash
./mmt create <your_source_language> <your_target_language> /path/to/your/data
```

If, instead, you want to create a *neural engine*, run:
```bash
./mmt create <your_source_language> <your_target_language> /path/to/your/data --neural
```

If you want your engine to handle more than one language pair, change your `<your_mmt_home>/engines/<your_engine_name>/engine.xconf` configuration file adding under XML element `engine` a child element `languages` with the needed `pair` nodes.
You can find information and examples on this in our [[advanced configurations page|advanced-configurations]].

Then, start your engine and import into it the data for your new language pairs using [[the corresponding REST API|api-add-to-memory]].

If you want to manually set your neural network parameters, please read our [[neural configuration page|neural-network-configurations]]


# Engine Tuning (optional)

ModernMT engine translation quality can be increased by tuning its internal parameters providing unseen translation, called the `dev-set`. This process is very simple to run, but it can take several minutes, even hours depending on the size of the translation engine. 

To launch the tuning process just run this command:
```
$ ./mmt tune
```

With the example data shipped with MMT, the process will take few minutes.
After the tuning process has terminated, the engine will automatically use the new optimized parameters.
No other action required.

Tuning speed depends on many factors:
 - Translation speed (bigger model, slower translations);
 - Number of sentences as dev set for tuning;
 - Luck. How close the random initial parameters are to the convergence.

Expect a few hours for a 1B words model with 1000 sentences used for tuning.