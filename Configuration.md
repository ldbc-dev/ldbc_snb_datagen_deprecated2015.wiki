#Configuration

##Setup Hadoop
The LDBC data generator uses Apache Hadoop version 1.2.1 and we not guarantee compatibility with newer releases. You can download Hadoop 1.2.1 from [here](http://archive.apache.org/dist/hadoop/core/hadoop-1.2.1/hadoop-1.2.1.tar.gz).

To install Hadoop, untar the hadoop-1.2.1.tar.gz to your /home/user folder (we will use /home/user for this example, but you can choose the folder that best fits your needs):
```
cd /home/user
tar cvfz hadoop-1.2.1.tar.gz
```
This will create a directory named hadoop-1.2.1 in your home folder. Hadoop can be configured to run in three different modes: Standalone, Pseudo-Distributed and Distributed modes.

###Standalone###

Standalone mode is typically used for debugging purposes. It is a single threaded mode that runs on a single node machine, and uses the local filesystem instead of HDFS to run. By default, Hadoop is configured to run on Standalone mode, and we suggest to use this mode the first time you run the data generator, to test everything works. Standalone mode is suitable to generate datasets of up to 100K Persons and 3 years of activity. To generate larger datasets, it is desirable to configure Hadoop to run on Pseudo-Distributed or Distributed mode. 

###Pseudo-Distributed###

If your machine consists of a single node, with multiple cores/cpus and you want to take advantage of them, then we suggest to configure Hadoop in Pseudo-Distributed mode. This will increase the speed of data generation, to target larger datasets. Hadoop is configured by means of the files found into the /home/user/hadoop-1.2.1/conf folder.

To Configure your hadoop machine or cluster, please visit here.