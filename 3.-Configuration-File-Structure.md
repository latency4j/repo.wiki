In this section, we describe the various elements and attributes type that define the structure of an [Latency4J](http://github.com/latency4j/repo/wiki) configuration-file. 
An [Latency4J](http://github.com/latency4j/repo/wiki) configuration consists of two main sections, the first encapsulating the 
[alert-handler](http://latency4j.github.io/repo/org/latency4j/AlertHandler.html) definitions for the runtime, and the 
second encapsulating the latency requirements to be monitored. This is evident from the top-level elements in the configuration 
structure: `<alertHandlers>` and `<latencyRequirements>`.

### Outline
1. [`<latency4j>`](#user-content-latency4j)
2. [`<alertHandlers>`](#user-content-alerthandlers)
	1. [`<alertHandler>`](#user-content-alerthandlers)
3. [`<latencyRequirements>`](#user-content-latencyrequirements)
	1. [Common Elements](#common-elements)
	2. [Requirement Types](#requirement-types)
		1. [`<cappedRequirement>`](#user-content-cappedrequirement)
		2. [`<statisticalRequirement>`](#user-content-statisticalrequirement)
4. [Sample File](#sample-file)

####`<latency4j>`
This is the root element of the [Latency4J](http://github.com/latency4j/repo/wiki) configuration.

```
<latency4j	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
		xsi:noNamespaceSchemaLocation="latency4j.xsd">
```

####`<alertHandlers>`

Where specified, this element consists of one or more `<alertHandler>` elements, each of which should result in
an [alert-handler](http://latency4j.github.io/repo/org/latency4j/AlertHandler.html) instance
when the [Latency4J runtime](http://github.com/latency4j/repo/wiki) is initialised. The following subsection
describes the elements and attributes of which an `<alertHandler>` node is comprised.

#####`<alertHandler>` 

######Attributes

|Name|Type|Optional|Description|
|------|:----:|:-------:|:-----------|
|`alertHandlerId`|String|False|The [identifier of the alert-handler](http://latency4j.github.io/repo/org/latency4j/AlertHandler.html#getAlertHandlerId--) instance to which the node relates. Each [handler](http://latency4j.github.io/repo/org/latency4j/AlertHandler.html) declared within the configuration file is expected to have a unique identifier.
|className|String|False|The type of [alert-handler](http://latency4j.github.io/repo/org/latency4j/AlertHandler.html) to be created and initialised from the information contained in the `<alertHandler>` node.

######Elements
**`<parameters>`**

Encapsulates [the parameters, where relevant, with which the declared alert-handler is to be initialised](
http://latency4j.github.io/repo/org/latency4j/AlertHandler.html#init--).
Where specified, this element consists of 1 or more `<entry>` elements, which in turn can consist of at most one
`<key>` and/or a `<value>`  text nodes. **Note** that either the `<key>` or `<value>` element can be
omitted from the entry. This enables support for `null` keys and values.

The `<parameters>` element thus models a map, where each entry of the map consists of a key-value pair, where
either the key or value can be `null`. However, note that the value of `<key> elements should be unique within
the context of the enclosing `<parameters>` node.`

**Example**

The following listing provides an example use of the `<alertHandler>` element:

```
<alertHandler alertHandlerId="alertLogger0" className="org.latency4j.alert.MissedTargetAlertLogger">
	<parameters>
		<entry>
			<key>logLevel</key>
			<value>INFO</value>
		</entry>
		<entry>
			<key>logger.category</key>
			<value>Latency4J-Test-Logger</value>
		</entry>
	</parameters>
</alertHandler>
```

####`<latencyRequirements>`

The structure of this element mirrors the two types of [latency requirement](http://latency4j.github.io/repo/org/latency4j/LatencyRequirement.html) 
supported by [Latency4J](http://github.com/latency4j/repo/wiki), in that it can consist of zero to many 
[`<cappedRequirement>`](http://latency4j.github.io/repo/org/latency4j/CappedLatencyRequirement.html) 
and/or [`<statisticalRequirement>`](http://latency4j.github.io/repo/org/latency4j/StatisticalLatencyRequirement.html)
elements. Also, in the same way that both types of [requirement](http://latency4j.github.io/repo/org/latency4j/LatencyRequirement.html) share some
fundamental structures, these two elements also share common attributes and sub-elements, which are described below.

#####Common Attributes
|Name|Type|Optional|Description|
|------|:----:|:-------:|:-----------|
|`ignoreErrors`|Boolean|True|When set to `true`, [monitors](http://latency4j.github.io/repo/org/latency4j/LatencyMonitor.html) of the defined requirement will not issue notifications for exceptions or abnormal terminations of monitored operations.
|`persistenceManagerClass`|Java class name (String)|True|The fully qualified class-name of the [persistence manager](http://latency4j.github.io/repo/org/latency4j/persistence/WorkDurationPersistenceManager.html) that will be used to persist the [duration](http://latency4j.github.io/repo/org/latency4j/WorkDuration.html) of [operations](http://latency4j.github.io/repo/org/latency4j/LatencyRequirement.html#getWorkCategory--) covered by the [requirement](http://latency4j.github.io/repo/org/latency4j/LatencyRequirement.html).
|`workCategory`|String|False|The [category](http://latency4j.github.io/repo/org/latency4j/LatencyRequirement.html#getWorkCategory--) of work/operations/tasks to which the [requirement](http://latency4j.github.io/repo/org/latency4j/LatencyRequirement.html) is associated.

#####Common Elements

######`<persistenceManagerParameters>`

An optional element which encapsulates the 
[parameters map with which the persistence manager](http://latency4j.github.io/repo/org/latency4j/persistence/WorkDurationPersistenceManager.html), 
as specified by the value of the attribute `persistenceManagerClass`, will be initialised. 
This element is applicable where the specified 
[persistence manager](http://latency4j.github.io/repo/org/latency4j/persistence/WorkDurationPersistenceManager.html) 
supports or requires configuration parameters.

This element is identical in structure to the [`<parameters>`](#attributes) element described earlier. 
It too consists of 1 or more `<entry>` elements, which in turn can consist of at most one `<key>` 
and/or a `<value>`  text nodes. Also, either the `<key>` or `<value>` element can be omitted from the `<entry>`.
This enables support for `null` map keys and values.

The following listing provides an example of this element.

``` 
<persistenceManagerParameters>
	<entry>
		<key>max.file.bytes</key>
		<value>2000000</value>
	</entry>
</persistenceManagerParameters>
```

######`<alertHandlerId>`

Specifies an [alert-handler](http://latency4j.github.io/repo/org/latency4j/AlertHandler.html) which
will [receive and process notifications](http://latency4j.github.io/repo/org/latency4j/AlertHandler.html) related
to the enclosing [requirement](http://latency4j.github.io/repo/org/latency4j/LatencyRequirement.html). 
Each [requirement](http://latency4j.github.io/repo/org/latency4j/LatencyRequirement.html) declaration
supports zero to many occurrences of this element. Its value must match the value of the attribute
`"alertHandlerId"` from an [alert-handler declaration](#`<alertHandler>`) in
the same configuration-file. Put differently, its value must match the 
[identifier](http://latency4j.github.io/repo/org/latency4j/AlertHandler.html#getAlertHandlerId--) of a defined [alert-handler](Latency4J.ConfigurationFileStructure#H3CalertHandler3E)--as specified by
an [`<alertHandler>`](#`<alertHandler>`) element.

#####Requirement Types

######`<cappedRequirement>`
Defines a [capped requirement](http://latency4j.github.io/repo/org/latency4j/CappedLatencyRequirement.html). 
In addition to the [common attribute set](Latency4J.ConfigurationFileStructure#HCommonAttributes) defined above, 
this element also supports an `"expectedLatency"` attribute. This specifies the 
[maximum amount of time (inmilliseconds)](http://latency4j.github.io/repo/org/latency4j/CappedLatencyRequirement.html#getExpectedLatency--) 
that a unit of execution falling under the [requirement](http://latency4j.github.io/repo/org/latency4j/CappedLatencyRequirement.html) is
expected to take. Where the [duration](http://latency4j.github.io/repo/org/latency4j/WorkDuration.html) of an execution
exceeds this limit, the [alert-handler(s)](http://latency4j.github.io/repo/org/latency4j/AlertHandler.html) attached
to this [requirement](http://latency4j.github.io/repo/org/latency4j/CappedLatencyRequirement.html), as
given by the element(s) `<alertHandlerId>`, will issue 
[a notification to indicate so](http://latency4j.github.io/repo/org/latency4j/AlertHandler.html#latencyExceededCap(org.latency4j.CappedLatencyRequirement, org.latency4j.WorkDuration)). 
When not specified, this attribute is set to a [default value (click here for Javadoc)](http://latency4j.github.io/repo/org/latency4j/CappedLatencyRequirement.html#DEFAULT_EXPECTED_LATENCY).

**Example**

```
<cappedRequirement      workCategory="fixedRequirement0" 
                        ignoreErrors="false" 
                        expectedLatency="1" 
                        persistenceManagerClass="org.latency4j.persistence.DefaultWorkDurationPersistenceManager">
	<persistenceManagerParameters>
		<entry>
			<key>max.file.bytes</key>
			<value>2000000</value>
		</entry>
	</persistenceManagerParameters>
	<alertHandlerId>alertLogger0</alertHandlerId>
</cappedRequirement>
```

######`<statisticalRequirement>`

Used to define a [statistical requirement](http://latency4j.github.io/repo/org/latency4j/StatisticalLatencyRequirement.html).
In addition to the [common attribute set](#common-attributes) specified previously, this element also supports the following optional attributes.

|Name|Type|Default Value|Description|
|------|:----:|:-------|:-----------|
|`observationsSignificanceBarrier`|Integer|[Click here for Javadoc](http://latency4j.github.io/repo/org/latency4j/StatisticalLatencyRequirement.html#DEFAULT_SIGNIFICANCE_BARRIER) |The [number of invocations/observations](http://latency4j.github.io/repo/org/latency4j/StatisticalLatencyRequirement.html#getObservationsSignificanceBarrier--) with which [monitors](http://latency4j.github.io/repo/org/latency4j/LatencyMonitor.html) of the [requirement](http://latency4j.github.io/repo/org/latency4j/StatisticalLatencyRequirement.html) are to be calibrated.
|`toleranceLevel`|Float|[Click here for Javadoc](http://latency4j.github.io/repo/org/latency4j/StatisticalLatencyRequirement.html#DEFAULT_TOLERANCE) |The [tolerance level](http://latency4j.github.io/repo/org/latency4j/StatisticalLatencyRequirement.html#getToleranceLevel--) within which operation [execution times](http://latency4j.github.io/repo/org/latency4j/WorkDuration.html) must fall in order not to be in breach of the [requirement](http://latency4j.github.io/repo/org/latency4j/StatisticalLatencyRequirement.html). The specified value is internally multiplied by 100 in order to convert it to a percentage. Therefore a value of `0.1 ` translates to a tolerance of `10%`, and a value of `0.175` translates to a `17.5%` tolerance, and so on.

**Example**
```
<statisticalRequirement	workCategory="statsRequirement0" 
                        ignoreErrors="false"
                        observationsSignificanceBarrier="5" 
                        toleranceLevel="0.1"
                        persistenceManagerClass="org.latency4j.persistence.DefaultWorkDurationPersistenceManager">
	<persistenceManagerParameters>
		<entry>
			<key>max.file.bytes</key>
			<value>2000000</value>
		</entry>
	</persistenceManagerParameters>
	<alertHandlerId>alertLogger0</alertHandlerId>
</statisticalRequirement>
```

####Sample File
```
<latency4j    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
              xsi:noNamespaceSchemaLocation="latency4j.xsd">
         <alertHandlers>
                  <alertHandler 
                           alertHandlerId="alertLogger" 
                           className="org.latency4j.alert.MissedTargetAlertLogger">
                           <parameters>
                                    <entry>
                                             <key>logLevel</key>
                                             <value>INFO</value>
                                    </entry>
                                    <entry>
                                             <key>logger.category</key>
                                             <value>Latency4J-AOP-Sample-Logger</value>
                                    </entry>
                           </parameters>			
                  </alertHandler>
         </alertHandlers>
	
         <latencyRequirements>	
                  <cappedRequirement 			
                           workCategory="SampleCappedRequirement"
                           expectedLatency="80">			
                           <alertHandlerId>alertLogger</alertHandlerId>			
                  </cappedRequirement>
                  <statisticalRequirement 			
                           workCategory="SampleStatsRequirement" 
                           ignoreErrors="false"
                           observationsSignificanceBarrier="5"
                           toleranceLevel="0.1">			
                           <alertHandlerId>alertLogger</alertHandlerId>
                  </statisticalRequirement>                  
         </latencyRequirements>
</latency4j>
```