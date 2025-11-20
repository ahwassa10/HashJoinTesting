# Hash Join Testing

This repository is for prototyping and benchmarking a new hash join implementation.

## General Design
* The build side is based on the unchained hashtable approach from the [Simple, Efficient, and Robust Hash Tables for Join Processing](https://dl.acm.org/doi/10.1145/3662010.3663442) paper.
* The probe side partially materializes tuples into a "tuple tumbler", with the goal being to better utilize CPU cache by staging small batches of tuples using [micro partitioning](https://dl.acm.org/doi/10.1145/3592980.3595310).
* Design a practical hash join that can be integrated into a vectorized query execution engine. Namely, we want to avoid fully materializing the probe side while still getting some of the cache benefits of partitioning.
* Take advantage of the more complex cache and memory situation on modern [chiplet CPU architectures](https://dl.acm.org/doi/10.14778/3681954.3682011).