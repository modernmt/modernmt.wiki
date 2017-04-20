A MMT cluster is a group of machines running separate instances of the same translation engine, working together to increase the stability and speed of the translation, tuning and evaluation processes.

Each machine in the cluster exposes the same [REST APIs](https://github.com/ModernMT/MMT/wiki/API-Documentation) as a standalone MMT instance. When a member of the cluster receives an HTTP request, however, it redirects it across the whole cluster in order to improve performances and prevent the presence of single-points-of-failures.

**Note that:** MMT release 0.14.x did not support MMT cluster.  
This issue was solved in release 0.15. 


# Setting up a MMT cluster

Let's set up a simple MMT cluster with just two machines.

First of all, you should set up on each machine a separate instance of the same translation engine.
Make sure ports 5016, 8045, 9092 and 9042 are open on both machines:
- port 8045 is employed to expose the REST APIs 
- port 5016 will be employed for cluster inter-node communication 
- port 9092 is employed for interacting with the data strean server
- port 9045 is employed for interacting with the database

**The engine instances on the two machines must have the same name, source language, target language and models.** As a consequence you may execute the engine training on a single node:
```bash 
./mmt create <source_lang> <target_lang> <training_data_path> -e <your_engine_name>
```
and then copy the resulting model folder (```ModernMT/engines/<your_engine_name>/models```) into all the other machines. This way, they all will use the same language model and translation model.

After the engines creation, you can start the engines and have them join the cluster.
Engines can form clusters in two main styles: Leader-Followers and Peer-To-Peer.


## Leader-Followers cluster

In a Leader-Followers cluster, one node plays the role of the central Leader while all the others are Followers, joining it and using it as a reference.

### Cluster Architecture

The MMT Leader, in additon to its engine, hosts the central data stream and the database that all Followers interact with. More in detail:
- nodes store new objects direcly in the Leader's database, so they are immediately visible to the entire cluster. 
- nodes write contributions (e.g. TMX files) directly in the Leader's data stream, so all the other nodes will receive them as well.

When initially connecting to the Leader, a new Follower reads all the messages in the data stream. 
As a consequence, as long as its initial configuration is compatible to the Leader's initial configuration, the new Follower will be updated to the cluster current state.

<img align="middle" src="https://cloud.githubusercontent.com/assets/6909990/25183771/d2b034fe-2518-11e7-8847-30bdc93a184e.png" width="300"> 
  
  
### Start a Leader-Followers Cluster

Since the default configuration includes launching embedded data stream and database processes, you can start the Leader with just the basic command:
```bash 
./mmt start -e <your_engine_name>
```

Wait till the Leader is running, then login into your Follower machine and run the start command specifying the Leader's IP address.
```bash 
./mmt start --join-leader <leader_IP_address>
```
**Congratulations! You have now set up your MMT cluster!**

You can now query the [REST APIs](https://github.com/ModernMT/MMT/wiki/API-Documentation) on both machines, check that they answer correctly and that all updates are propagated to both of them.
```bash
curl "http://31.41.59.1:8045/translate?q=world&context=computer" | python -mjson.tool
curl "http://localhost:8045/translate?q=world&context=computer" | python -mjson.tool
```

You can also create more Followers and add them to the cluster joining them to the Leader as already described.
  
&nbsp;  
   
## MMT Peer-To-Peer cluster
  
In a Peer-To-Peer cluster all nodes to have the same roles and responsibilities.   
  
### Peer-To-Peer cluster architecture

It is possible to run both the cluster data stream and the database on separate machines that do not host any engines and do not belong directly to the MMT cluster.
All nodes interact with the remote data stream and database. To join the cluster, a node just need to contact *any cluster member* as an access-point. 

This way, since there is no Leader, the cluster has no single-points-of-failure. 
Furthermore, the data stream and database host may hide replication and load balancing techniques, improving the cluster fault-tolerance.

It is even possible to make separate MMT clusters use the same database and data stream processes (employing, of course, different instances and channels).

As in the Leaders-Follwer architecture, when initially connecting to the data stream, a new node will read all the messages in the data stream, thus updating to the cluster current state.
  
<img src="https://cloud.githubusercontent.com/assets/6909990/25183772/d2cb7c6e-2518-11e7-9469-fcb9209af89d.png" width="450">


### Start a Peer-To-Peer cluster

To start a Peer-To-Peer clusters, you need to update the nodes engine.xconf configuration file specifying the host and ports of the database and datastream, and of the cluster members to join:

```xml
<node xsi:schemaLocation="http://www.modernmt.eu/schema/config mmt-config-1.0.xsd"
      xmlns="http://www.modernmt.eu/schema/config"
      xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
    <engine source-language="<your_src_lang>" target-language="<your_trg_lang>" name="<your_engine_name>" />
    <network>
         <join>
              <member host="<cluster_member_1_IP>" port="<cluster_member_1_port>" />
              <member host="<cluster_member_2_IP>" port="<cluster_member_2_port>" />
              ...
         </join> 
    </network>
    <datastream host="<data_stream_host>" port="<data_stream_port>" />
    <db host="<database_host>" port="<database_port>" />
</node>
```
      
&nbsp;   

Please note that when the first node of the cluster is started there are no members to join. therefore that node does not need the <join> property.

You can now start all the nodes with the basic command:
```bash 
./mmt start -e <your_engine_name>
```
**Congratulations! You have now set up your MMT cluster!**

You can find more information on the [advanced configurations wiki page](https://github.com/ModernMT/MMT/wiki/Advanced-Configurations), and in particular in the [Peer-To-Peer cluster example](https://github.com/ModernMT/MMT/wiki/Advanced-Configurations#example-3-peer-to-peer-cluster).
  
&nbsp;  
  
  
## Advices for AWS users

If you're running your experiments using *Amazon EC2 instances*, remember that:

- when executing the join command, **you must use the leader machine private ip**, not the public one (nor the elastic ip if present);
- make sure that two machines belong to the same **security group** and that its settings allow TCP communication on the above mentionend ports;

otherwise you won't be able to connect the instances.