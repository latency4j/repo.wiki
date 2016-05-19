
**Outline**

{{toc start="2" depth="6" numbered="false" scope="page"/}}

----

In this section, we describe the various elements and attributes type that define the structure  of  an [[Epsilon>>http://www.obix-labs.com/display/jsp/technology/epsilon.jsp]] configuration-file. An [[Epsilon>>http://www.obix-labs.com/display/jsp/technology/epsilon.jsp]] configuration consists of two main sections, the first encapsulating the [[alert-handler>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/EpsilonAlertHandler.html]] definitions for the runtime, and the second encapsulating the latency requirements to be monitored. This is evident from the top-level elements in the configuration structure: //<alertHandlers>// and //<latencyRequirements>//.

== //<alertHandlers>// ==

Where specified, this element consists of one or more //<alertHandler>// elements, each of which should result in an [[alert-handler>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/EpsilonAlertHandler.html]] instance when the [[Epsilon runtime>>http://www.obix-labs.com/display/jsp/technology/epsilon.jsp]] is initialised.
The following subsection describes the elements and attributes of which an //<alertHandler>// node is comprised.

=== //<alertHandler>// ===

==== Attributes ====

|=Name|=Type|=Optional|=Description
|//alertHandlerId//|String|False|The [[identifier of the alert-handler>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/EpsilonAlertHandler.html#getAlertHandlerId()]] instance to which the node relates. Each [[handler>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/EpsilonAlertHandler.html]] declared within the configuration file is expected to have a unique identifier.
|className|String|False|The type of [[alert-handler>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/EpsilonAlertHandler.html]] to be created and initialised from the information contained in the "//<alertHandler>//" node.

==== Elements ====

===== //<parameters>// =====

Encapsulates [[the parameters, where relevant, with which the declared alert-handler is to be initialised>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/EpsilonAlertHandler.html#init()]]. Where specified, this element consists of 1 or more //<entry>// elements, which in turn can consist of at most one //<key>// and/or a //<value>//  text nodes. **Note** that either the //<key>// or //<value>// element can be omitted from the entry. This enables support for //null// keys and values.

The //<parameters>// element thus models a map, where each entry of the map consists of a key-value pair, where either the key or value can be //null//. However, note that the value of //<key> elements should be unique within the context of the enclosing //<parameters>// node.//

==== Example ====

The following listing provides an example use of the //<alertHandler>// element:

`
><alertHandler
>      alertHandlerId="alertLogger0"
>      className="com.obixlabs.epsilon.alert.MissedTargetAlertLogger">
>      <parameters>
>            <entry>
>                  <key>logLevel</key>
>                  <value>INFO</value>
>            </entry>
>            <entry>
>                  <key>logger.category</key>
>                  <value>Epsilon-Test-Logger</value>
>            </entry>
>      </parameters>  
></alertHandler>
>
`
== //<latencyRequirements>// ==

The fact that [[Epsilon>>http://www.obix-labs.com/display/jsp/technology/epsilon.jsp]] supports two [[requirement>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/LatencyRequirement.html]] types is mirrored in the structure of this element in that it can consist of zero to many [[//<cappedRequirement>//>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/CappedLatencyRequirement.html]] and/or [[//<statisticalRequirement>//>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/StatisticalLatencyRequirement.html]] elements. Also, in the same way that both types of [[requirement>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/LatencyRequirement.html]] share some fundamental structures, these two elements also share common attributes and sub-elements, which are described below.

=== Common Attributes ===

|=Name|=Type|=Optional|=Description
|//ignoreErrors//|Boolean|True|When set to //true//, [[monitors>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/LatencyMonitor.html]] of the defined requirement will not issue notifications for exceptions or abnormal terminations of monitored operations.
|//persistenceManagerClass//|Java class name (String)|True|The fully qualified class-name of the [[persistence manager>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/persistence/WorkDurationPersistenceManager.html]] that will be used to persist the [[duration>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/WorkDuration.html]] of [[operations>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/LatencyRequirement.html#getWorkCategory()]] covered by the [[requirement>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/LatencyRequirement.html]].
|//workCategory//|String|False|The [[category>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/LatencyRequirement.html#getWorkCategory()]] of work/operations/tasks to which the [[requirement>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/LatencyRequirement.html]] is associated.

=== Common Elements ===

==== //<persistenceManagerParameters>// ====

An optional element which encapsulates the [[parameters map with which the persistence manager>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/persistence/WorkDurationPersistenceManager.html]], as specified by the value of the attribute //persistenceManagerClass//, will be initialised. This element is applicable where the specified [[persistence manager>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/persistence/WorkDurationPersistenceManager.html]] supports or requires configuration parameters.

This element is identical in structure to the [[//<parameters>//>>Epsilon.ConfigurationFileStructure#H3Cparameters3E]] element described earlier. It too consists of 1 or more //<entry>// elements, which in turn can consist of at most one //<key>// and/or a //<value>//  text nodes. Also, either the //<key>// or //<value>// element can be omitted from the //<entry>//. This enables support for //null// map keys and values.

The following listing provides an example of this element.

><persistenceManagerParameters>
>      <entry>
>            <key>max.file.bytes</key>
>            <value>2000000</value>
>      </entry>    
></persistenceManagerParameters>

==== //<alertHandlerId>// ====

Specifies an [[alert-handler>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/EpsilonAlertHandler.html]] which will [[receive and process notifications>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/EpsilonAlertHandler.html]] related to the enclosing [[requirement>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/LatencyRequirement.html]]. Each [[requirement>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/LatencyRequirement.html]] declaration supports zero to many occurrences of this element. Its value must match the value of the attribute //"alertHandlerId"// from an [[alert-handler declaration>>Epsilon.ConfigurationFileStructure#H3CalertHandler3E]] in the same configuration-file. Put differently, its value must match the [[identifier>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/EpsilonAlertHandler.html#getAlertHandlerId()]] of a defined [[alert-handler>>Epsilon.ConfigurationFileStructure#H3CalertHandler3E]]~-~-as specified by an [[//<alertHandler>//>>Epsilon.ConfigurationFileStructure#H3CalertHandler3E]] element.

=== //<cappedRequirement>// ===

Defines a [[capped requirement>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/CappedLatencyRequirement.html]]. In addition to the [[common attribute set>>Epsilon.ConfigurationFileStructure#HCommonAttributes]] defined above, this element also supports an //"expectedLatency"// attribute. This specifies the [[maximum amount of time (in milliseconds)>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/CappedLatencyRequirement.html#getExpectedLatency()]] that a unit of execution falling under the [[requirement>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/CappedLatencyRequirement.html]] is expected to take. Where the [[duration>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/WorkDuration.html]] of an execution exceeds this limit, the [[alert-handler(s)>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/EpsilonAlertHandler.html]] attached to this [[requirement>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/CappedLatencyRequirement.html]], as given by the element(s) //<alertHandlerId>//, will issue [[a notification to indicate so>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/EpsilonAlertHandler.html#latencyExceededCap(com.obixlabs.epsilon.CappedLatencyRequirement, com.obixlabs.epsilon.WorkDuration)]]. When not specified, this attribute is set to a [[default value (click here for Javadoc)>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/CappedLatencyRequirement.html#DEFAULT_EXPECTED_LATENCY]].

==== Example ====

><cappedRequirement    
>      workCategory="fixedRequirement0" ignoreErrors="false"
>      expectedLatency="1"
>      persistenceManagerClass="com.obixlabs.epsilon.persistence.DefaultWorkDurationPersistenceManager">   
>      <persistenceManagerParameters>
>            <entry>
>                  <key>max.file.bytes</key>
>                  <value>2000000</value>
>            </entry>    
>      </persistenceManagerParameters>
>      <alertHandlerId>alertLogger0</alertHandlerId>   
></cappedRequirement>

=== <statisticalRequirement> ===

Used to define a [[statistical requirement>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/StatisticalLatencyRequirement.html]]. In addition to the [[common attribute set>>Epsilon.ConfigurationFileStructure#HCommonAttributes]] specified previously, this element also supports the following optional attributes.

|=Name|=Type|=Default Value|=Description
|//observationsSignificanceBarrier//|Integer|[[Click here for Javadoc>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/StatisticalLatencyRequirement.html#DEFAULT_SIGNIFICANCE_BARRIER]]|The [[number of invocations/observations>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/StatisticalLatencyRequirement.html#getObservationsSignificanceBarrier()]] with which [[monitors>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/LatencyMonitor.html]] of the [[requirement>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/StatisticalLatencyRequirement.html]] are to be calibrated.
|//toleranceLevel//|Float|[[Click here for Javadoc>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/StatisticalLatencyRequirement.html#DEFAULT_TOLERANCE]]|The [[tolerance level>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/StatisticalLatencyRequirement.html#getToleranceLevel()]] within which operation [[execution times>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/WorkDuration.html]] must fall in order not to be in breach of the [[requirement>>http://www.obix-labs.com/technology/epsilon/javadoc/1.0.x/com/obixlabs/epsilon/StatisticalLatencyRequirement.html]]. The specified value is internally multiplied by 100 in order to convert it to a percentage. Therefore a value of //0.1 // translates to a tolerance of //10%//, and a value of //0.175// translates to a //17.5%// tolerance, and so on.

====Example====
><statisticalRequirement
>      workCategory="statsRequirement0"
>      ignoreErrors="false"
>      observationsSignificanceBarrier="5"
>      toleranceLevel="0.1"
>      persistenceManagerClass="com.obixlabs.epsilon.persistence.DefaultWorkDurationPersistenceManager">
>	
>      <persistenceManagerParameters>
>            <entry>
>                  <key>max.file.bytes</key>
>                  <value>2000000</value>
>            </entry>				
>      </persistenceManagerParameters>
>
>      <alertHandlerId>alertLogger0</alertHandlerId>
></statisticalRequirement>
