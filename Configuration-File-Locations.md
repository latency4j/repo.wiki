
###Default Location
By default, Latency4J will attempt to initialise from a file called [`latency4j.xml` under the root of the application's classpath]
(http://latency4j.github.io/repo/org/latency4j/Latency4JConstants.html#DEFAULT_CONFIGURATION_RESOURCE_NAME).

###System Property
The system property [`latency4j.config`](http://latency4j.github.io/repo/org/latency4j/Latency4JConstants.html#CONFIG_FILE_VM_PROP) 
can be used to specify the path to the [Latency4J configuration](Latency4J.ConfigurationFileStructure).
However, bear in mind that this property will be ignored if there is a [configuration-file](Configuration-File-Structure) in the 
[default location](http://latency4j.github.io/repo/org/latency4j/Latency4JConstants.html#DEFAULT_CONFIGURATION_RESOURCE_NAME).

###Custom Initialisation
Please see the example on custom initialisation in the quick-start section. These not
only cover initialisation using the [Latency4J API](Quick-Start-Direct-API-CustomInit), but also injection into 
[Spring](Quick-Start-Spring-Examples-CustomInit) applications.
