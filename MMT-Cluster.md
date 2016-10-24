You can run MMT on a cluster in order to increase speed performance of the translation, tuning and evaluate processes. The MMT Cluster is able to automatically load balance the translation requests to the whole cluster, without single-point-of-failure.

***

**IMPORTANT NOTE ON 0.14-ALPHA RELEASE**

The current version of MMT, release 0.14-alpha, does not support MMT Cluster. This is just a temporary problem and it will be solved in the official MMT v0.14 release.

***

Let's distribute MMT to a second machine. First, make sure ports 5016, 5017 and 8045 are open on both machines

Login into the new machine and run

```bash 
./mmt start --join 172.31.40.212
```

Where *172.31.40.212* is the IP address of the first MMT machine - the one that was already running.

If you're running your experiments on *Amazon*, **you must use your machine's private ip**, not the public one (nor elastic ip if present) otherwise you won't be able to connect the two instances.

You can query the REST API on both machines, the requests are load balanced across the whole cluster:

```
curl "http://172.31.40.212:8045/translate?q=world&context=computer" | python -mjson.tool
curl "http://localhost:8045/translate?q=world&context=computer" | python -mjson.tool
```

## Distributed MMT Notes

The engine files will be synced from one instance to the other and translation requests will be load balanced across the whole cluster.

If you updated the model on a machine, just stop and start the nodes specifying the up-to-date host in the *--join* option and the model data will be rsynced again.