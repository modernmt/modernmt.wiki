The advanced configuration of an MMT engine can be manually set through **the XML file engine.xconf** located in mmt/engines/<your_engine_name>/engine.xconf.

You will find below information on how to properly configure an engine through the engine.xconf file.

Or you can just [skip to some interesting configuration examples](#interesting-examples).


# Basic Configuration

The engine.xconf file is automatically generated during the engine creation and training (launched with the `./mmt create` command) and by default it looks like this:

```
<node xsi:schemaLocation="http://www.modernmt.eu/schema/config mmt-config-1.0.xsd"
      xmlns="http://www.modernmt.eu/schema/config"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <engine source-language="en" target-language="it" />
</node>
```

It is possible to define new properties adding new XML elements under the element “node”.

Customizable properties include:
 - [Network Configuration](#network-configuration)
 - [Datastream Configuration](#datastream-configuration)
 - [Database Configuration](#database-configuration)

Some of these settings can also be passed as command line arguments; in case of conflicts the command line arguments are considered to have higher priority.

Please note that, if you launch again the `./mmt create` command for a certain engine, the existing configuration of that engine will be overwritten with the basic default one.


# Network Configuration

To define the network behaviour of the engine, add a "network" XML child to the "node" XML element.
The general network settings can be specified as attributes in the network node.
The valid network attributes are:
- *interface*: the IP address of the network interface to employ for cluster communication.
If not set, by default it is the IP of first available network returned by the Operative System
- *port*: the logic port to employ for cluster communications with other engines. By default it is 5016.

More specific network settings, such as the REST APIs and the cluster joining configurations, require the definition of additional XML elements as children to the network XML element.

- **api**: the configuration of the REST Server that this engine uses to expose REST APIs can be set in a new "api" XML element, child to the already mentioned "network" XML element. The valid api attributes include:
    * *enabled*: it defines wether the engine launches its REST Server or not. By default it is "true"; if set to "false", the engine does not launch the REST server, so it does not expose any APIs.
    * *port*: the port on which the engine must expose its REST APIs
    * *root*: the path under which the engine must expose its REST APIs


- **join**:  
    * **member**:
        * *host*:
        * *port*:

# Datastream Configuration

# Database Configuration

# Interesting Examples


