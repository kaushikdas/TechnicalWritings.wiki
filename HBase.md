### HBase Architecture
<div><img src="https://github.com/kaushikdas/resources/blob/master/HBaseArch.png" width="70%" align="center"></div>

At the core of HBase, it is split into `Region Server`s that take care of something like horizontal sharding or range partitioning and automatically adapts to increase in data by repartitioning the data. To achieve this _auto-sharding_ HBase follows a complex mechanism that involves write-ahead commit logs, merging things together over time asynchronously. These Region Servers sit on top of HDFS.