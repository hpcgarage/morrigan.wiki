Kingsley is designed to work with mesh topologies. However, there are some unspecified assumptions that should be address. This page contains my notes on changes I've made to accommodate the following changes:

1. Kingeley requires at least 2 nodes in each dimension. I will remove this requirement.
2. It's unclear if a jagged mesh is supported, but I don't believe it is. I will attempt to relax the topology so that any acyclic mesh topology is allowed. 