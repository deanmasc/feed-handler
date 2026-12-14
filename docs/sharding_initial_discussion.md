General Ideas
- The plan is to break the ITCH file down into groups of symbols, and then group the symbols into multicast channels. 
- The amount of multicast channels should more or less be the amount of cores on the machine, sos that each group can send via multicast in parallel
- On the feed handler side the amount of channel/multicast threads should also be the rough amount of cores on the machine, so all groups can be listened to and processed in parallel
- A clear issue to note here is that when running this locally the exchange and the feed handler are running on the same machine and therefore they are sharing cores, as this would not be the case in the real world, benchmarking will assume the data the feed handler would've got is already loaded, so the contention for cores is not a factor.
- In terms of how to benchmark this as a before and after, I guess the main one would be wall clock time for ITCH file to be fully processed, overall throughput (msg/sec), packets/messages dropped etc.
