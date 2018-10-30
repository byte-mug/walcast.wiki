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

# Algorithm

A node is always in one of three states:
* ALONE: Node has neighter a master, nor a slave
* MASTER: Node has at least one slave.
* SLAVE: Node has a master.

Hashicorp's Memberlist notifies the application whether a node has joined or left.
If a node notices that another node joined, it will take action depending on the following aspects:
1. In which state is the current node
2. What is the startup timestamp of the joined node

If the newly joined node is older than the current:
* An `ALONE` node will try to hook itself up to the newly joined node.
* A `MASTER` node will ~~try to migrate it's slaves to the new node.~~ ignore it.
* A `SLAVE` node will ignore it.

If a node notices that another node left (or died):
* An `ALONE` node will ignore it.
* A `MASTER` node will check whether one of it's slaves died.
* A `SLAVE` node will check whether it's master died.

If a node becomes `ALONE` after it was a `MASTER` or a `SLAVE`, the node will try to join the oldest of the remaining node (excluding itself and nodes older than itself) in the Memberlist managed by the Gossip-based Membership protocol, that is actually reachable.

### ~~Migration of slaves~~

~~If a `MASTER` migrates it's slaves to another node, depending on it's state the following happens:~~
* ~~If the target is `ALONE` the slaves are just assigned and the target becomes the new master. The target must merge its local data into the cluster.~~
* ~~If the target is `MASTER` the slaves must merge into the new cluster, together with a data merge.~~
* ~~If the target is a `SLAVE` the request is redirected to it's respective master.~~

### Hooking up alone nodes

If an `ALONE` node hooks itself up to another node, depending on it's state the following happens:
* If the target is `ALONE`, the target becomes the `MASTER` and the hooking node becomes it's `SLAVE`.
* If the target is `MASTER`, the hooking node becomes it's `SLAVE`.
* If the target is `SLAVE` the request is redirected to it's respective master.