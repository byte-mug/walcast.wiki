Walcast is meant to be a framework for IMDG or IMDG-like services, inspired by Hazelcast.

In a go Application, for membership we will naturally use [github.com/hashicorp/memberlist](https://github.com/hashicorp/memberlist), an eventually consistent, masterless Membership detection system, based upon a Gossip protocol.

Hazelcast, on the other hand is a different beast, if it comes to cluster management: **The oldest member of the cluster** is responsible for managing the member list, which is then replicated to the other nodes of the cluster. The oldest node is also responsible for other dynamic cluster configurations like partition and shard-management, again with replication to the other nodes. This makes this technique a master-slave-like membership protocol with automatic master-determination, which results in a consistent configuration-system.

Walcast should have the Hazelcast-style oldest-member-model of managing cluster configuration but not give-up the use of `github.com/hashicorp/memberlist` for cluster-discovery.
The meta-data for each node needs to contain a start-up timestamp to determine it's age, and an RPC-port, since piping all of the Peer-to-peer communication through _Memberlist_ is not a good idea.

```
{
  "port": <<RPC Port>>,
  "startup": <<Startup Timestamp>>
}
```
