*Warning: the neural network configuration should only be altered by experienced users with advanced knowledge in neural networks.*

As reported in [[our readme|https://github.com/ModernMT/MMT/blob/master/README.md]], to create a neural engine and train it with your data you can use command `./mmt create` with `--neural` option.
This will create a neural decoder, and train it with the data in the specified folder. 

It is possible to set the neural network structure and its training parameters by editing a text configuration file, which can be loaded when you start the training using `--metadata` option.

First of all, create your configuration file as a simple text file. 
For instance, you can create it with command  
`touch <your_mmt_home>/engines/your_engine/config_file`

Then you need to fill the configuration file with the properties you want to set.
The  `config_file` file has a simple key-value syntax where each line is in the format `option = value`.  

Here is an example of configuration file (default values were used):

```bash
layers = 2
rnn_type = LSTM
rnn_size = 500
word_vec_size = 500
brnn_merge = sum
brnn = True
dropout = 0.3
max_grad_norm = 5
input_feed = 1
optim = sgd
tuning_max_learning_rate = 0.2
tuning_max_epochs = 10
```

Your `create` command will then look like this:

```bash
./mmt create en it /path/to/your/data --neural --metadata /path/to/your/config_file

```

In the table below you will find the list of all the parameters that can be manually set in the configuration file:

<table>
  <tr>
    <th>Attribute name</th>
    <th>Description</th>
    <th>Valid Values</th>
    <th>Default Value</th>
  </tr>
  <tr>
    <td valign="top"><b>layers</b></td>
    <td>The amount of layers in the neural network</td>
    <td> -- </td>
    <td><i>2</i></td>
  </tr>  
  <tr>
    <td valign="top"><b>rnn_type</b></td>
    <td>The type of recurrent neural network to build</td>
    <td><i>LSTM</i> or <i>GRU</i></td>
    <td><i>LSTM</i></td>
  </tr>      
  <tr>
    <td valign="top"><b>rnn_size</b></td>
    <td>The hidden size of the recurrent unit</td>
    <td> -- </td>
    <td><i>500</i></td>
  </tr>      

  <tr>
    <td valign="top"><b>word_vec_size</b></td>
    <td>The size of the word vectors to use</td>
    <td> -- </td>
    <td><i>500</i></td>
  </tr>           
  <tr>
    <td valign="top"><b>brnn</b></td>
    <td>Define whether the recurrent neural network is bidirectional or not </td>
    <td><i>true</i> or <i>false</i></td>
    <td><i>true</i></td>
  </tr>           
  <tr>
    <td valign="top"><b>brnn_merge</b></td>
    <td>The merge action for the bidirectional states</td>
    <td><i>concat</i> or <i>sum</i></td>
    <td><i>sum</i></td>
  </tr>
  <tr>
    <td valign="top"><b>dropout</b></td>
    <td>Dropout probability applied between recurrent layers</td>
    <td> -- </td>
    <td><i>0.3</i></td>
  </tr>           
  <tr>
    <td valign="top"><b>max_grad_norm</b></td>
    <td>Clip the gradients L2-norm to this value. Set to 0 to disable</td>
    <td> -- </td>
    <td><i>5</i></td>
  </tr>
  <tr>
    <td valign="top"><b>input_feed</b></td>
    <td>Feed the context vector at each step as additional input</td>
    <td> -- </td>
    <td><i>1</i></td>
  </tr>
  <tr>
    <td valign="top"><b>optim</b></td>
    <td>The function used for optimization</td>
    <td><i>sgd</i>, <i>adagrad</i>, <i>adadelta</i>, <i>adam</i></td>
    <td><i>sgd</i></td>
  </tr>           
  <tr>
    <td valign="top"><b>tuning_max_learning_rate</b></td>
    <td>The maximum learning rate to use to tune the network</td>
    <td> -- </td>
    <td><i>0.2</i></td>
  </tr>           
  <tr>
    <td valign="top"><b>tuning_max_epochs</b></td>
    <td>The maximum epochs to perform to tune the network</td>
    <td> -- </td>
    <td><i>10</i></td>
  </tr>           
</table>