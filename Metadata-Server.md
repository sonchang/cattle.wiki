Basically, the metadata server will just be a key/value store.
There are many popular ones currently available:

- `etcd`
  - provides a DNS based service discovery for clustering (in addition to just using a static configuration).  There's also a registry-based service discovery available.
  - allows us to specify a specific size for the cluster
  - additional etcd processes can act as proxy nodes with the option of just providing `readonly` privileges
  - written in golang
- `zookeeper`
- `consul`

Docker's `libkv` tries to abstract this into a general kv library.

