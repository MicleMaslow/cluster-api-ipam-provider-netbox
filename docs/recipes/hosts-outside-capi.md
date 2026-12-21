# Hosts outside Cluster API

Goal: hosts that Cluster API does not create, such as bare-metal nodes joined by hand, take addresses inside a cluster's prefix, and no pool, group or VIP of the network ever takes those addresses.

A network keeps off every NetBox child prefix inside its prefix: pools, groups and a picked VIP never land in it, free addresses included, a group never adopts the addresses inside it, and an `InClusterIPPool` does not hand them out. An address without a key outside a child prefix is kept off only while it exists, a group placed for the first time may adopt it ([Reserved addresses](../guides/networks.md#reserved-addresses)), and inside a pool it is only reported (`status.layout.pools[].unmanaged`). So the hosts go in a child prefix, made before their addresses.

The cluster `demo` has the network `demo` with the prefix `10.10.0.64/26` in the L2 network `10.10.0.0/22`.

## Steps

1. **Pick a block** inside the prefix that no machine holds an address in, outside the ranges of the pools if you can:

   ```bash
   kubectl -n demo get netboxnetwork demo -o jsonpath='{.status.layout}'
   ```

   Addresses get the mask of the L2 network, so every address of a `/30` is usable.

2. **Make the block a network of its own,** so that it lives with the cluster. A prefix created by hand in NetBox works the same:

   ```yaml
   apiVersion: ipam.cluster.x-k8s.io/v1alpha1
   kind: NetBoxNetwork
   metadata: {name: demo-static, namespace: demo}
   spec:
     clusterName: demo
     parentPrefix: 10.10.0.64/26
     prefix: 10.10.0.120/30
     gateway: 10.10.0.1
     addressPrefixLength: 22
   ```

   It has no pools. `deletionPolicy` stays `Retain`: a network with `prefix` cannot use `Delete`, and the prefix stays in NetBox until it is deleted there.

3. **Record the hosts** inside the block, with whatever writes them to NetBox. The provider does not write them.

4. **A block inside a pool.** The pool keeps its ranges; at the next check against NetBox its `InClusterIPPool` stops handing out the addresses of the block that no `IPAddress` holds (`status.layout.pools[].foreign`, the Event `ForeignAddressesExcluded`). A `rest` pool placed again moves its ranges off the block. With the `NetBox` allocator only the addresses NetBox holds are skipped, so keep the block outside the pools there.

## Check

```bash
kubectl -n demo get netboxnetwork demo-static
kubectl -n demo get netboxnetwork demo -o jsonpath='{.status.layout.pools[*].foreign}'
```

`demo-static` is `Ready` and its prefix is in NetBox. A block inside a pool shows in `foreign`; one outside the pools does not.

## Next

- [Networks](../guides/networks.md): how the layout counts free addresses.
- [In-cluster allocator](../guides/in-cluster.md#what-the-network-writes): foreign addresses inside a pool.
