#Output

The SNDG can serialize the following formats: 
* **[Turtle](http://www.w3.org/TR/turtle/)** (ttl).
* **[N3](http://www.w3.org/DesignIssues/Notation3)** (n3).
* **[CSV](https://github.com/ldbc/ldbc_socialnet_bm/wiki/Generated-CSV-Files)** (csv).
* **[CSV_MERGE_FOREIGN](https://github.com/ldbc/ldbc_socialnet_bm/wiki/Generated-CSV-MERGE-FOREIGN-Files)** (csv_merge_foreign)

The generated network will be output at the **social_network** folder, hanging from the output folder set in the params.ini file. Additionally, DATAGEN creates a **substitution_parameters** folder at LDBC_SNB_DATAGEN_HOME folder, containing the substitution parameter files needed by the driver to execute the workload.

**IMPORTANT:** DATAGEN, automatically outputs the data into HDFS. If there is not a HDFS filesystem mounted in your machine, then the data will be output into your local filesystem.

To copy the dataset from HDFS to your local file system, type:
```
/home/user/hadoop-1.2.1/bin/hadoop fs -copyToLocal src dst
```