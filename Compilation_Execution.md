#Compilation and Execution

##Compilation

The compilation uses [Apache Maven 3](http://maven.apache.org) to automatically detect and download the necessary dependencies. We provide a run.sh script that both automatically compiles and executes the generator.

##Generator parameters

The LDBC data generator is configured by means of the params.ini file, which is found at the LDBC data generator root folder. Set the parameters properly to meet your needs. There are two ways to configure the size of the desired data output: by setting the scale factor or by setting the number of persons, starting year and the number of years the data generated span. The params.ini file should look like the following:


| Option      | Default | Description |
| ----------- |:-------:| :---------- |
| scaleFactor | 1       | The scale factor of the data to generate.|
| serializer  | csv     | The format of the output data. Options are: csv, csv_merge_foreign, ttl|
| compressed  | false   | Specifies to compress the output data in gzip. |
| outputDir   | ./      | Specifies the folder to output the data.|
| updateStreams | true  | Specifies to generate the update streams of the network. If set to false, then the update portion of the network is output as static |
   
| Tables        | Are           | Cool   |
| ------------- |:-------------:| :----- |
| col 3 is      | right-aligned | $1600  |
| col 2 is      | centered      |   $12 |
| zebra stripes | are neat      |    $1 |
### by Scale Factor

```
scaleFactor: #The scale factor of the generated data (1, 10, 100, etc ...)
serializerType: #The serializer type has to be one of this three values: ttl (Turtle format), n3 (N3 format), csv (coma separated value), csv_merge_foreign (coma separated value).
enableCompression: #**true** to generate gzipped output files. **false** otherwise.
```

### by Number of persons, start year and number of years.

```
numPersons: #The number of persons the data generated will have.
startYear: #The start activity year of the generated social network.
numYears: #The number of years the generated activity will span.
serializerType: #The serializer type has to be one of this three values: ttl (Turtle format), n3 (N3 format), csv (coma separated value), csv_merge_foreign (coma separated value).
enableCompression: #**true** to generate gzipped output files. **false** otherwise.
```

If both the scale factor and the number of persons, start year and number of years are set, the scale factor option have a larger priority.

##Execution

To execute the LDBC data generator just type: 
```
$ sh run.sh
```
You can find instructions on how to setup the run.sh script in the [Configuration](https://github.com/ldbc/ldbc_socialnet_bm/wiki/Configuration) section.

### Pseudo-Distributed mode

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
For more information, please visit this **[page](http://hadoop.apache.org/docs/r1.2.1/single_node_setup.html)**