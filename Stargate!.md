# 5. Stargate!

Access K8assandra using the Stargate APIs
Stargate provides APIs, data types and access methods that bring new capabilities to existing databases. Currently Stargate adds Document, REST and GraphQL APIs for CRUD access to data stored in Apache Cassandra® and there are many more APIs coming soon. Separating compute and storage also has benefits for maximizing resource consumption in cloud environments. When using Stargate with Cassandra, you can offload the request coordination overhead from your storage instances onto Stargate instances which has shown latency improvements in preliminary testing.

To access K8ssandra using Stargate, generate a Stargate access token replacing <k8ssandra-username> and <k8ssandra-password> with the values you retrieved in the previous step:

```
curl -L -X POST 'http://<YOURADDRESS>:8081/v1/auth' -H 'Content-Type: application/json' --data-raw '{"username": "<k8ssandra-username>", "password": "<k8ssandra-password>"}'
```

*📃 output*
```
{"authToken":"<access-token>"}     
```



## Next Step

Proceed to the [Step VI](https://github.com/datastaxdevs/k8ssandra-workshop/wiki/Running-Repairs)