# RaftCloud
A fault-tolerant cloud based storage system. A distributed file store (similar to iCloud) implemented with consistent hashing for efficient data storage and retrieval. This system was built using the RAFT consensus algorithm for leader election, log replication, and fault recovery.

At a high level, RaftCloud is a distributed, fault-tolerant object / chunk store with a small metadata service that is strongly consistent
(via RAFT). The goal is to allow many clients to upload/download files reliably even when nodes crash or networks partition.

