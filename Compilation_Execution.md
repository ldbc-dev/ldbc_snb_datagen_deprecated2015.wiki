#Compilation and Execution

##Compilation

The compilation uses [Apache Maven 3](http://maven.apache.org) to automatically detect and download the necessary dependencies. We provide a run.sh script that both automatically compiles and executes the generator.

##Generator parameters

The LDBC data generator is configured by means of the params.init file, which is found at the LDBC data generator root folder. Set the parameters properly to meet your needs. This file has the following format.

```
	numtotalUser: #The number of users the social network will have. It shoud be bigger than 1000.
	startYear: #The first year.
	numYears: #The period of years.
	serializerType: #The serializer type has to be one of this three values: ttl (Turtle format), n3 (N3 format), csv (coma separated value), csv_merge_foreign (coma separated value).
	exportText: #**true** to generate the text for post and comments. **false** otherwise.
    enableCompression: #**true** to generate gzipped output files. **false** otherwise.
```
	
This configuration will generate a database for the startYear-01-01 to the (startYear+numYears)-01-01 period activity in the simulated social network for the amount of users configurated.

##Execution

To execute the LDBC data generator just type: 
```
$ sh run.sh
```
You can find instructions on how to setup the run.sh script in the [Configuration](https://github.com/ldbc/ldbc_socialnet_bm/wiki/Configuration) section.

If you are running the LDBC data generator in Pseudo-Distributed mode, you will have to format and execute Hadoop services first. To format the Hadoop file system, go to your Hadoop installation folder and execute the following commands:

```
$ cd bin
$ ./hadoop namenode -format
```
To start the Hadoop services, go to your Hadoop installation folder and type:

```
$ cd bin
$ sh start-all.sh
```

Now, you can run the run.sh script. Finally, to stop Hadoop, type:

```
$ sh stop-all.sh
```

The generated network will be output at the social_network folder hanging from the output folder set in the run.sh script.