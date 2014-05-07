#Throubleshooting

The goal of this page is to frequent issues when executing the generator, and their workarounds.

** java.lang.throwable child error**

This error arises specially when generating large datasets. Hadoop internally creates several files, threads and its memory footprint is often large. This issue usually appears when the linux ulimit settings are not set appropriately. To solve this problem, try to increase the limit in stack size, number of opened files and the number of created threads.

** java.lang.OutOfMemoryError **

This error can be cause for both the reasons explained for the error above, but also for not setting the java options correclty. To increase the amount of memory java can allocate for each children, go to the 
mapred-site.xml file, which can be found into the conf folder of Hadoop, and set the following option to a larger value:

```
 <property>
     <name>mapred.child.java.opts</name>
    <value>-Xmx4096m</value>
 </property>
```

