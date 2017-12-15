The advanced configuration of an MMT engine can be manually set through **the XML file engine.xconf** located in `<your_mmt_home>/engines/<your_engine_name>/engine.xconf`.

You will find below information on how to properly configure an engine through the engine.xconf file.
Or you can just [skip to some interesting configuration examples](#interesting-examples).

# Configuration 

The engine.xconf file is automatically generated during the engine creation and training (launched with the `./mmt create` command). By default it looks like this and it already provides a valid configuration.

```xml
<node xsi:schemaLocation="http://www.modernmt.eu/schema/config mmt-config-1.0.xsd"
      xmlns="http://www.modernmt.eu/schema/config"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <engine source-language="en" target-language="it" type="phrase_based"/>
</node>
```

It is possible to configure properties by adding XML elements and attributes under the element “node”. 
Here is an example of a configured file:

```xml
<node xsi:schemaLocation="http://www.modernmt.eu/schema/config mmt-config-1.0.xsd"
      xmlns="http://www.modernmt.eu/schema/config"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <engine source-language="en" target-language="it" name="my_engine" type="phrase_based">
        <decoder threads="5" />
    </engine>
    <network>
         <api port="8000"/>
         <join>
              <member host="16.51.99.2" port="5015" />
         </join> 
    </network>
    <datastream embedded="false" host="16.51.99.2"/>
    <db embedded="false" host="16.51.99.2" />
</node>
```

Customizable properties include:
 * [Engine Configuration](#engine-configuration)
 * [Network Configuration](#network-configuration)
 * [Datastream Configuration](#data-stream-configuration)
 * [Database Configuration](#database-configuration)

Some of these settings can also be passed as command line arguments; in case of conflicts the command line arguments are considered to have higher priority.
In case a property is defined neither in the configuration file nor by command line, its default value will be employed. 

Please note that, if you launch again the `./mmt create` command for a certain engine, the existing configuration of that engine will be overwritten with the basic default one.     
&nbsp;      
     
     
# Engine Configuration

The general features of the engine are described in the **auto-generated "engine" XML element, child to the "node" XML element**.

Here is an example of a fully configured "engine" XML element for a phrase based engine:
```xml
  <node>
    ...
    <engine source-language="en" target-language="it" name="my_engine" type="phrase_based">
        <decoder enabled="true" threads="8" />
        <aligner enabled="true" />
    </engine>
    ...
  </node>
```  

And here is an example of a fully configured "engine" XML element for a neural engine:
```xml
  <node>
    ...
    <engine source-language="en" target-language="it" name="my_engine" type="neural">
        <decoder enabled="true" gpus="1,3,5" />
        <aligner enabled="false" />
    </engine>
    ...
  </node>
```  


<table>
  <tr>
    <th>Attribute name</th>
    <th>Description</th>
    <th>Valid Values</th>
    <th>Default Value</th>
  </tr>
  <tr>
    <td valign="top"><b>name</b></td>
    <td>The engine name</td>
    <td> -- </td>
    <td> <i>'default'</i> </td>
  </tr>  
  <tr>
    <td valign="top"><b>source-language</b></td>
    <td> 
       The original language to translate from. <br>
       <i>NOTE: this field must not be used if the <languages> child is present</i>
    </td>
    <td> -- </td>
    <td> -- </td>
  </tr>      
  <tr>
    <td valign="top"><b>target-language</b></td>
    <td> The language to translate to </td>
    <td> -- </td>
    <td> -- </td>
  </tr>           
  <tr>
    <td valign="top"><b>type</b></td>
    <td> The engine type </td>
    <td> <i>'neural'</i> or <i>'phrase_based'</i> </td>
    <td> -- </td>
  </tr>           
</table>

**The `name` and `type` attributes are auto-generated at the engine creation and they should not be altered in any way**.
&nbsp;      


## Languages
ModernMT supports multilingual engines, meaning that a single engine can handle multiple (unidirectional) language pairs.

If you want to enable multiple language pairs, you need to:
- erase the default `source-language` and `target-language` attributes in your `<engine>` node;  
- add a new `<languages>` child to your your `<engine>` node;  
- add to `<languages>` as many `<pair>` nodes as the language pairs you want to enable, and set their `source` and `target` attributes to the corresponding language tags.

### Pair
Each `<pair>` child under the `<languages>` node of `<engine>` represents a language pair that must be enabled for this engine. Valid pair attributes include: 
Valid decoder attributes include:
  <table>
  <tr>
    <th>Attribute name</th>
    <th>Description</th>
    <th>Valid Values</th>
    <th>Default value</th>
  </tr>
  <tr>
    <td valign="top"><b>source</b></td>
    <td>The language tag of the source language of this pair</td>
    <td> -- </td>
    <td> -- </td>
  </tr>  
  <tr>
    <td valign="top"><b>target</b></td>
    <td>The language tag of the target language of this pair</td>
    <td> -- </td>
    <td> -- </td>
  </tr>  
  </table>
&nbsp;      


## Decoder

Adding a "decoder" element allows to set the features of the translation decoder to use. 
Valid decoder attributes include:
  <table>
  <tr>
    <th>Attribute name</th>
    <th>Description</th>
    <th>Valid Values</th>
    <th>Default value</th>
  </tr>
  <tr>
    <td valign="top"><b>enabled</b></td>
    <td>It defines whether the engine should use a decoder or not</td>
    <td><i>true</i> or <i>false</i></td>
    <td><i>true</i></td>
  </tr>  
  <tr>
    <td valign="top"><b>threads</b></td>
    <td>
      If the engine type is <i>phrase-based</i>, the decoder will use this amount of threads.<br>
      If the engine type is <i>neural</i>, the decoder will run on CPU using this amount of threads.<br>
      <i>NOTE: If the engine type is <i>neural</i>, in order to specify that it must run on CPUs it is also mandatory to set the <code>gpus</code> attribute to "none".</i>
    </td>
    <td> -- </td>
    <td>With N cores, <i>2xN/3</i> (and at least <i>1</i>)</td>
   </tr>
  <tr>
    <td valign="top"><b>gpus</b></td>
    <td>Comma-separated list of the ids of the GPUS that the neural decoder will use.<br>
     Example: <i>1,3,5</i><br>
     <i>NOTE: This attribute can only be used if the engine type is "neural"</i>
   </td>
    <td>A single GPU id or a comma-separated list of GPU ids;<br>
       '<i>none</i>' if no GPUs must be used</td>
    <td> 
       All the available GPUs
    </td>
   </tr>
   </table>
&nbsp;      
     

## Aligner

Adding an "aligner" element allows to set the features of the aligner component to use. 
Valid aligner attributes include:
  <table>
  <tr>
    <th>Attribute name</th>
    <th>Description</th>
    <th>Valid Values</th>
    <th>Default value</th>
  </tr>
  <tr>
    <td valign="top"><b>enabled</b></td>
    <td>It defines whether the engine should use a separate aligner.<br>
      <i>NOTE: The aligner should not be disabled unless the engine type is "neural" (in that case, it is possible to employ the neural internal model for alignment)</i>
    </td>
    <td><i>true</i> or <i>false</i></td>
    <td><i>true</i></td>
  </tr>  
   </table>
&nbsp;      
     

# Network Configuration

To define the network behaviour of the engine, add a **"network" XML element under "node"**.

Here is an example of a fully configured "network" element.
```xml
<node>
    ...
    <network  host="10.5.10.237" port="5000" interface="eth0">
         <api port="8888" root="test" />
         <join>
              <member host="31.41.59.1" port="5015"/>
              <member host="31.41.59.2" port="5016"/>
              <member host="31.41.59.3" port="5017"/>
         </join> 
    </network>
    ...
</node>
```

The attributes in the "**network**" node can be used to specify the general network settings:

<table>
  <tr>
    <th>Attribute name</th>
    <th>Description</th>
    <th>Valid Values</th>
    <th>Default value</th>
  </tr>
  <tr>
    <td valign="top"><b>host</b></td>
    <td>The IP address that this machine must be reachable at by the other cluster nodes</td>
    <td> -- </td>
    <td><i>The Ipv4 address of this machine</i></td>
  </tr>            
  <tr>
    <td valign="top"><b>port</b></td>
    <td>The cluster communications logic port</td>
    <td> -- </td>
    <td><i>5016</i></td>
  </tr>            
  <tr>
    <td valign="top"><b>interface</b></td>
    <td>The network interface where this machine will listen to cluster communication messages </td>
    <td> -- </td>
    <td>null</td>
  </tr>  
</table>
  
&nbsp;     
 

More specific network settings, such as the REST APIs and the cluster joining configurations, require the definition of specific XML elements under "network":
&nbsp;      
   
  
## REST APIs server

The configuration of the REST Server used to expose APIs can be set in a new "api" XML element under "network". Valid attributes for element "**api**" include:

<ul>
<table>
   <tr>
     <th>Attribute name</th>
     <th>Description</th>
     <th>Valid Values</th>
     <th>Default value</th>
   </tr>
   <tr>
     <td valign="top"><b>enabled</b></td>
     <td>It defines whether the engine should expose REST APIs or not</td>
     <td> 
       <ul>
         <li><i>true</i>: launch the REST server and expose APIs</li>
         <li><i>false</i>: do not expose any REST APIs</li>
       </ul>
     </td>
     <td><i>true</i></td>
   </tr>  
   <tr>
     <td valign="top"><b>port</b></td>
     <td>the REST APIs port</td>
     <td> -- </td>
     <td><i>8045</i></td>
    </tr>
   <tr>
     <td valign="top"><b>root</b></td>
     <td>the path in the host where REST APIs must be exposed.</td>
     <td> -- </td>
     <td> <i>None</i> </td>
   </tr>
   </table>
</ul>  
    
   
## Join 
Adding a "join" XML element under "network" allows the configuration of an MMT cluster. 
In "**join**" it is possible to specify a series of "member" children elements.
Each member is a potential entry point to the cluster: this engine will contact them in order until one of them answers back.
Each "**member**" element requires two attributes:
<ul>                                           
   <table>
      <tr>
        <th>Attribute name</th>
        <th>Description</th>
        <th>Valid Values</th>
        <th>Default Value</th>
      </tr>
      <tr>
        <td valign="top"><b>host</b></td>
        <td>the current member IP address or hostname</td>
        <td> -- </td>
        <td> -- </td>
      </tr>  
      <tr>
        <td valign="top"><b>port</b></td>
        <td>the cluster communication port</td>
        <td> -- </td>
        <td> -- </td>
     </tr>
  </table>
</ul>  
&nbsp;     
           
   
# Data Stream Configuration

To define the way the engine should connect to a data stream, add a "datastream" XML element, child to the "node" XML element. 

Here is an example of a fully configured "datastream" element:
```xml
<node>
   ...
   <datastream enabled="true" embedded="false" host="31.41.59.1" port="9999"/>
   ...
</node>
```

Valid "**datastream**" attributes are:

<table>
  <tr>
    <th>Attribute name</th>
    <th>Description</th>
    <th>Valid Values</th>
    <th>Default value</th>
  </tr>          
  <tr>
    <td valign="top"><b>enabled</b></td>
    <td>it defines whether this engine should use a data stream</td>
    <td>  
      <ul>
        <li><i>true</i>: the engine launches or connects to a data stream</li>
        <li><i>false</i>: the engine does not use any data streams</li>
    </td>
    <td> <i>true</i>
  </tr>
  <tr>
    <td valign="top"><b>embedded</b></td>
    <td>it defines whether the data stream belongs to an MMT engine or is a separate process</td>
    <td> 
      <ul>
        <li><i>true</i>: the data stream server is embedded in an engine. 
                         If host is <i>localhost<i>, this engine will launch the data stream itself </li>
        <li><i>false</i>: this engine will connect to a running, separate data stream server</li>
      </ul>
    </td> 
    <td><i>true</i></td>
  </tr>
  <tr>
    <td valign="top"><b>host</b></td>
    <td>the the data stream host IP address or hostname</td>
    <td> -- </td> 
    <td><i>localhost</i></td>
  </tr>
  <tr>
    <td valign="top"><b>port</b></td>
    <td>the data stream port</td>
    <td> -- </td> 
    <td><i>9092</i></td>
  </tr>
  <tr>
    <td valign="top"><b>name</b></td>
    <td>The name of the data stream this engine should interact with.</td>
    <td> -- </td> 
    <td> 
      <ul>
        <li>if <i>embedded</i> is <i>true</i>, the default name is an empty string <code>""</code>;</li>
        <li>if <i>embedded</i> is <i>false</i> the name is mandatory;</li>
       </ul>
    </td>
  </tr>
</table>  
&nbsp;     
          
                
# Database Configuration

To define the way the engine should connect to the Database, add a "db" XML element, child to the "node" XML element. 

Here is an example of a fully configured "db" element:
```xml
<node>
   ...
   <db enabled="true" embedded="false" host="31.41.59.1" port="9444" type="mysql" name="mmtDB"/>
   ...
</node>
```

Valid "**db**" attributes are:

<table>
    <tr>
       <th>Attribute name</th>
       <th>Description</th>
       <th>Valid Values</th>
       <th>Default Value</th>
    </tr>
    <tr>
      <td valign="top"><b>enabled</b></td>
      <td>It defines whether the engine should connect with a DB or not</td>
      <td> 
        <ul>
          <li><i>true</i>: this engine must try to use a DB </li>
          <li><i>false</i>: this engine must not try to use a DB</li>
        </ul>
      </td> 
      <td><i>true</i></td>
    </tr>
    <tr>
       <td valign="top"><b>host</b></td>
       <td>the database host IP address or hostname</td>
       <td> -- </td> 
       <td><i>localhost</i></td>
    </tr>
    <tr>
       <td valign="top"><b>port</b></td>
       <td>the database port</td>
       <td> -- </td> 
       <td><i>9042</i></td>
    </tr>
    <tr>
       <td valign="top"><b>name</b></td>
       <td>the name of the database this engine should interact with</td>
       <td> -- </td> 
       <td> 
         <ul>
           <li>if <i>embedded</i> is <i>true</i>, the default name is <code>"default"</code>;</li>
           <li>if <i>embedded</i> is <i>false</i> the database name is mandatory;</li>
         </ul>
       </td>
     </tr>
    <tr>
      <td valign="top"><b>embedded</b></td>
      <td>it defines whether the database belongs to an MMT engine or is a separate process</td>
      <td> 
        <ul>
          <li>
             <i>true</i>: the database is embedded in an of the cluster.<br>
                         If <code>host</code> is <i>localhost</i> this engine will launch the database itself.
                         Only Cassandra DBs can be <i>embedded</i>.  
          </li>
          <li><i>false</i>: this engine will connect to a running, separate database server</li>
        </ul>
      </td> 
      <td><i>true</i></td>
    </tr>
    <tr>
       <td valign="top"><b>type</b></td>
       <td>the type of the DB to interact with</td>
       <td>
          <ul>
             <li>
                <i>mysql</i>:try to connect to a MySQL DB.<br>
                 <i>MySQL interaction is only allowed for external DBs. 
                    If <code>type</code> is "mysql", <code>embedded</code> must be false</i> 
             </li>
             <li><i>cassandra: try to connect to a Cassandra DB</i></li>
          <ul>
       </td> 
       <td><i>cassandra</i></td>
    </tr>

</table>
&nbsp;  
&nbsp;  
&nbsp;  
   
   
# Interesting Examples

Here are some examples of how engine.xconf files can be used to configure nodes for various scenarios.
  
&nbsp;     
  
## Example 1: Single Node

This is a sample configuration for an MMT engine named 'default' working alone and exposing its REST APIs on port 8045. During the execution of `./mmt start`, the engine itself launches the database process with port 8042 and the data stream process with port 8092; during the execution of `./mmt stop`, these processes are stopped as well.

```xml
<node xsi:schemaLocation="http://www.modernmt.eu/schema/config mmt-config-1.0.xsd"
      xmlns="http://www.modernmt.eu/schema/config"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <engine source-language="<your_src_lang>" target-language="<your_trg_lang>" type="<your_type"/>
</node>
```

<img align="middle" src="https://cloud.githubusercontent.com/assets/6909990/25183773/d2da241c-2518-11e7-9986-bd471bf0b148.png" width="250">
    
&nbsp;   
      

As an alternative, you may want your MMT engine to use already launched database and data stream instances running on your machine.  
You can set the database and datastream as **not embedded** and you can also specify their ports, that may be different from the default ones: 

```xml
<node xsi:schemaLocation="http://www.modernmt.eu/schema/config mmt-config-1.0.xsd"
      xmlns="http://www.modernmt.eu/schema/config"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <engine source-language="<your_src_lang>" target-language="<your_trg_lang>" type="<your_type"/>
    <datastream embedded="false" port="<your_data_stream_port>" />
    <db embedded="false" port="<your_db_port>" />
</node>
```

That's it!
Of course, if a service is running as not embedded, it will not be stopped by the `./mmt stop` command.
  
&nbsp;     
    
   
## Example 2: Leader-Followers Cluster

In an MMT cluster with a Leader-Followers style:
 - the Leader is a node that hosts, in addition to an engine, both the database process and the data stream process.
 - the Followers join the cluster using any of its members as an entry point, and connect directly to the Leader's database and data stream.

Using an MMT cluster lets nodes propagate translation knowledge and jobs, leading to better scalability and fault-tolerance. Separate engine instances should run on different machines.
  
  
The Leader may be configured as shown in [Example 1](#example-1-single-node), and it should be started as first in order to make sure the Database and data stream processes are running when the Followers try to connect.
     
The Followers, on the contrary, require a slightly different configuration.
For sake of simplicity let's say that all nodes use default ports and names, and that Followers will use as an entry point the Leader (this it's not mandatory: they may use any node that already is a cluster member):

```xml
<node xsi:schemaLocation="http://www.modernmt.eu/schema/config mmt-config-1.0.xsd"
      xmlns="http://www.modernmt.eu/schema/config"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <engine source-language="<your_src_lang>" target-language="<your_trg_lang>" type="<your_type"/>
    <network>
         <join>
              <member host="31.41.59.3" port="5016" />
         </join> 
    </network>
    <datastream host="31.41.59.3" />
    <db host="31.41.59.3" />
</node>
```
   
<img align="middle" src="https://cloud.githubusercontent.com/assets/6909990/25183771/d2b034fe-2518-11e7-8847-30bdc93a184e.png" width="300">
  
&nbsp;   
      
**Note that the database and datastream, that are embedded in the Leader node, are considered embedded by the Followers too (and since the default "embedded" value is "true" it is not necessary to add that attribute).**
    
    
As an alternative to the previous configuration, Followers can keep the default engine.xconf configuration and be started with the -join--leader options set to the Leader host:
```./mmt start -join--leader 31.41.59.3```
    
&nbsp;     
  
## Example 3: Peer-to-Peer Cluster
In an MMT cluster with Peer-to-Peer style, the database and the data stream processes run in a cluster member, but separate machines.
Therefore all nodes have the same role, and the Leader's single-point-of-failure is avoided.
Moreover, the specified database and data stream hosts may hide replication and load balancing techniques, ensuring fault-tolerance of the system.
  
As before, for sake of simplicity let's use default ports and names; moreover, let's consider node 31.41.59.1 as the first node to start and the one that everyone tries to join to.
  
Note that when the first node is started there are no cluster members to join. As a consequence, the first node does not need any <join> nodes, and all the other nodes may use the first one as an entry point to the cluster (again, this is not mandatory: they may use any node that already is a cluster member).

Here is the configuration of any node but the first:

```xml
<node xsi:schemaLocation="http://www.modernmt.eu/schema/config mmt-config-1.0.xsd"
      xmlns="http://www.modernmt.eu/schema/config"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <engine source-language="<your_src_lang>" target-language="<your_trg_lang>" type="<your_type"/>
    <network>
         <join>
              <member host="31.41.59.1" port="5016" />
         </join> 
    </network>
    <datastream embedded="false" host="27.18.28.2" name="<your_data_stream_name>"/>
    <db embedded="false" host="27.18.28.1" name="<your_database_name>"/>
</node>
```
   
<img src="https://cloud.githubusercontent.com/assets/6909990/25183772/d2cb7c6e-2518-11e7-9469-fcb9209af89d.png" width="450">
   
&nbsp;   
   
**Note that, in opposition to the [Example 2](#example-2-leader-followers-cluster), the datastream and database are now specified as not embedded. It is thus necessary to set their names too.**

