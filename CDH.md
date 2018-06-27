
Parkash Arjan <arjan.parkash@gmail.com>
6:53 PM (3 minutes ago)
to parkash.arjan

[cloudera@quickstart hadoop]$ hdfs dfs -copyFromLocal data.csv hdfs://quickstart.cloudera/user/cloudera/myfolder
[cloudera@quickstart hadoop]$ hdfs dfs -copyFromLocal data.csv hdfs://quickstart.cloudera:8020/user/cloudera
copyFromLocal: `hdfs://quickstart.cloudera:8020/user/cloudera/data.csv': File exists
[cloudera@quickstart hadoop]$ hdfs dfs -copyFromLocal data.csv hdfs://quickstart.cloudera:8020/user/cloudera/folder


------------------------------------------------------------------
http://quickstart.cloudera:50070/dfshealth.html#tab-overview
Overview 'quickstart.cloudera:8020' (active)
Started:    Wed Jun 27 14:45:52 -0700 2018
Version:    2.6.0-cdh5.13.0, r42e8860b182e55321bd5f5605264da4adc8882be
Compiled:    Wed Oct 04 11:08:00 -0700 2017 by jenkins from Unknown
Cluster ID:    CID-a24185f9-a545-40fe-9553-84c3fdca489f
Block Pool ID:    BP-1067413441-127.0.0.1-1508775264580
------------------------------------------------------------------
$ hdfs dfs -cat hdfs://quickstart.cloudera:8020/user/cloudera/2018-06-27-22/sdc-c1d50d2b-7759-11e8-9163-f3aaa2120ce5_5dacdc30-1462-4cbb-a417-afd2654d7dc9


------------------------------------------------------------------
------------------------------------------------------------------
------------------------------------------------------------------
------------------------------------------------------------------
------------------------------------------------------------------
------------------------------------------------------------------
------------------------------------------------------------------
------------------------------------------------------------------
------------------------------------------------------------------
