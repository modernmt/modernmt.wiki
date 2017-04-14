The advanced configuration of an MMT engine can be manually set through **the XML file engine.xconf** located in mmt/engines/<your_engine_name>/engine.xconf.

You will find below information on how to properly configure an engine through the engine.xconf file.
Or you can just [skip to some interesting configuration examples](#interesting-examples).

# Configuration 

The engine.xconf file is automatically generated during the engine creation and training (launched with the `./mmt create` command). By default it looks like this:

```xml
<node xsi:schemaLocation="http://www.modernmt.eu/schema/config mmt-config-1.0.xsd"
      xmlns="http://www.modernmt.eu/schema/config"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <engine source-language="en" target-language="it" name="my_engine" />
</node>
```

This engine.xconf file already provides a valid setting.
However it is possible to configure properties by adding XML elements and attributes under the element “node”. Here is an example of a fully configured file:

```xml
<node xsi:schemaLocation="http://www.modernmt.eu/schema/config mmt-config-1.0.xsd"
      xmlns="http://www.modernmt.eu/schema/config"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <engine source-language="en" target-language="it" name="my_engine">
        <decoder threads="5" />
    </engine>
    <network interface="10.5.10.237" port="5555">
         <api port="8000" root="test" />
         <join>
              <member host="200.200.200.200" port="5015" />
              <member host="210.210.210.210" port="5016" />
              <member host="220.220.220.220" port="5017" />
         </join>
 
    </network>
    <datastream enable="true"/>
    <db enable="true">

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

**The engine attributes are auto-generated at the engine creation and they should not be altered in any way**.

<table>
  <tr>
    <th>Attribute name</th>
    <th>Description</th>
    <th>Acceptable values</th>
    <th>Default value</th>
  </tr>
  <tr>
    <td valign="top"><b>name</b></td>
    <td>The engine name</td>
    <td> -- </td>
    <td> <i>'default'</i> </td>
  </tr>  
  <tr>
    <td valign="top"><b>source-language</b></td>
    <td> The original language to translate from </td>
    <td> -- </td>
    <td> -- </td>
  </tr>      
  <tr>
    <td valign="top"><b>target-language</b></td>
    <td> The language to translate to </td>
    <td> -- </td>
    <td> -- </td>
  </tr>           
</table>


It is possible to add XML elements to the "engine" XML element to configure certain specific components:

* **decoder**: adding a "decoder" element it is possible to set the features of the translatio decoder to employ. Valid decoder attributes include:
  <table>
  <tr>
    <th>Attribute name</th>
    <th>Description</th>
    <th>Acceptable values</th>
    <th>Default value</th>
  </tr>
  <tr>
    <td valign="top"><b>enabled</b></td>
    <td>It defines wether the engine should use a decoder or not</td>
    <td> 
      <ul>
        <li><i>true</i>: the engine launches and employs a MOSES decoder</li>         
        <li><i>false</i>: the engine does not employ any decoders </li>
      </ul>
    </td>
    <td> <i>true</i> </td>
  </tr>  
  <tr>
    <td valign="top"><b>threads</b></td>
    <td>the number of threads to allocate for the decoder</td>
    <td> -- </td>
    <td> if there is only one core, <i>one single thread</i>; 
         else as many threads as <i>2/3 of the cores number</i> </td>
   </tr>
   </table>
&nbsp;      
     
     
# Network Configuration

To define the network behaviour of the engine, add a **"network" XML element, child to the "node" XML element**.
The general network settings can be specified as attributes in the "network" node.

Valid network attributes are:

<table>
  <tr>
    <th>Attribute name</th>
    <th>Description</th>
    <th>Acceptable values</th>
    <th>Default value</th>
  </tr>
  <tr>
    <td valign="top"><b>interface</b></td>
    <td>The IP address of the network interface to employ for cluster communication</td>
    <td> -- </td>
    <td> The IP address of first available network offered by the OS </td>
  </tr>  
  <tr>
    <td valign="top"><b>port</b></td>
    <td> the cluster communications logic port </td>
    <td> -- </td>
    <td> <i>5016</i> </td>
  </tr>            
</table>

More specific network settings, such as the REST APIs and the cluster joining configurations, require the definition of additional XML elements as children to the "network" XML element.

* **api**: the configuration of the REST Server that this engine uses to expose REST APIs can be set in a new "api" XML element, child to the "network" element. 
Valid api attributes include:
  <table>
   <tr>
     <th>Attribute name</th>
     <th>Description</th>
     <th>Acceptable values</th>
     <th>Default value</th>
   </tr>
   <tr>
     <td valign="top"><b>enabled</b></td>
     <td>It defines wether the engine should expose REST APIs or not</td>
     <td> 
       <ul>
         <li><i>true</i>: the engine launches its REST server exposes its APIs</li>
         <li><i>false</i>: the engine does not expose any APIs</li>
       </ul>
     </td>
     <td> <i>true</i> </td>
   </tr>  
   <tr>
     <td valign="top"><b>port</b></td>
     <td>the REST APIs port</td>
     <td> -- </td>
     <td> <i>8045</i> </td>
    </tr>
   <tr>
     <td valign="top"><b>root</b></td>
     <td>the path in the host where REST APIs must be exposed.</td>
     <td> -- </td>
     <td> <i>None</i> </td>
   </tr>
   </table>


 * **join**: adding a "join" XML element as a child to the "network" element allows the configuration of an MMT cluster. More in detail, it is possible to specify a series of potential Leaders as "member" XML elements in the "join" element.     
   * **member**: the engine under configuration will try to connect to each member in order, and will consider as its Leader the first member that answers back. Each "member" element requires two attributes
&nbsp;  
                                           
      <table>
         <tr>
           <th>Attribute name</th>
           <th>Description</th>
           <th>Acceptable values</th>
           <th>Default value</th>
         </tr>
         <tr>
           <td valign="top"><b>host</b></td>
           <td>the current member IP address or hostname</td>
           <td> -- </td>
           <td> -- </td>
         </tr>  
         <tr>
           <td valign="top"><b>port</b></td>
           <td>the logic port on which the current member handles cluster communications</td>
           <td> -- </td>
           <td> -- </td>
         </tr>
      </table>  
&nbsp;     
           
        
# Data Stream Configuration
To define the way the engine should connect to a data stream, add a "datastream" XML element, child to the "node" XML element. Valid datastream attributes are:
  <table>
  <tr>
    <th>Attribute name</th>
    <th>Description</th>
    <th>Acceptable values</th>
    <th>Default value</th>
  </tr>          
  <tr>
    <td valign="top"><b>enabled</b></td>
    <td>it defines wether this engine should use a data stream</td>
    <td>  
      <ul>
        <li><i>true</i>: the engine launches or connects to a data stream server</li>
        <li><i>false</i>: the engine does not use any data streams</li>
    </td>
    <td> <i>true</i>
  </tr>
  <tr>
    <td valign="top"><b>type</b></td>
    <td>the kind of relationship between the data stream server and this engine</td>
    <td> 
      <ul>
        <li><i>embedded</i>: this engine node will either launch its own data strean server or it will
                             connect to a Leader node data strean if the join option is set
        <li><i>standalone</i>: the engine will connect to a data stream server running in a separate machine,
                                without joining it in a MMT cluster</li>
      </ul>
    </td> 
    <td> <i>embedded</i> </td>
  </tr>
  <tr>
    <td valign="top"><b>host</b></td>
    <td>the the data stream host IP address or hostname </td>.
    <td> -- </td> 
    <td> <i>localhost"</i></td>
  </tr>
  <tr>
    <td valign="top"><b>port</b></td>
    <td>the data stream port</td>. 
    <td> -- </td> 
    <td> <i>9092</i></td>
  </tr>
  </table>  
&nbsp;     
          
                
# Database Configuration

To define the way the engine should connect to the Database, add a "db" XML element, child to the "node" XML element. Valid db attributes are:
  <table>
    <tr>
       <th>Attribute name</th>
       <th>Description</th>
       <th>Acceptable values</th>
       <th>Default value</th>
    </tr>

    <td valign="top"><b>enabled</b></td>
    <td>it defines wether this engine should use a database</td>
    <td>  
      <ul>
        <li><i>true</i>: the engine launches or connects to a database instance</li>
        <li><i>false</i>: the engine does not use any database</li>
      </ul>
    </td>
    <td> <i>true</i> </td>
  </tr>
  <tr>
    <td valign="top"><b>type</b></td>
    <td>the kind of relationship between the database server and this engine</td>
    <td> 
      <ul>
        <li><i>embedded</i>: this engine node will either launch its own database or it will
                             connect to a Leader node database if the join option is set
        <li><i>standalone</i>: the engine will connect to a database running in a separate machine,
                                without joining it in a MMT cluster</li>
      </ul>
    </td> 
    <td> <i>embedded</i> </td>
  </tr>
  <tr>
    <td valign="top"><b>host</b></td>
    <td>the database host IP address or hostname </td>.
    <td> -- </td> 
    <td> <i>localhost</i></td>
  </tr>
  <tr>
    <td valign="top"><b>port</b></td>
    <td>the database port</td>. 
    <td> -- </td> 
    <td> <i>9042</i> </td>
  </tr>
  <tr>
    <td valign="top"><b>name</b></td>
    <td>the name of the database this engine should interact with</td>
    <td> -- </td> 
    <td> 
      <ul>
        <li><i>'default'</i> if type is <i>embedded</i> </li>
        <li><i>&lt;engine_name&gt;_&lt;src_lang&gt;_&lt;trg_lang&gt;</i> if type is <i>standalone</i></li>
      </ul>
  </tr>
  </table>
&nbsp;  
&nbsp;  
&nbsp;  
   
   
# Interesting Examples

Here are some examples of engine.xconf configuration files.


