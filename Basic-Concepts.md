###Latency
`**x**`
The [latency or duration of a task, method or operation](http://latency4j.github.io/repo/org/latency4j/WorkDuration.html) is the amount of elapsed time between its start and termination. Put differently, [latency](http://latency4j.github.io/repo/org/latency4j/WorkDuration.html) is how long it
takes to do "something". The "something" in this context, can either be a method, block of code, or a series of chained method calls that form a process or operation. An example is the amount of time that elapses from the point a method is invoked to its termination.

###Category

A [category]
(http://latency4j.github.io/repo/org/latency4j/LatencyRequirement.html#getWorkCategory--) represents an operation invocation or series of invocations that should be [monitored](BasicConcepts#HLatencyMonitor). It does not necessarily have to be limited to a class or a method, but it is perhaps easiest (at least at the early stages) to equate it to a [method or meta operation] (http://latency4j.github.io/repo/org/latency4j/LatencyRequirement.html#getWorkCategory--). For those familiar with any of the various logging API or frameworks, a [Latency4J category] (http://latency4j.github.io/repo/org/latency4j/LatencyRequirement.html#getWorkCategory--) is similar to that of a Logger. It is simply a means to group or associate an operation or sequence of
operations under a [latency requirement](BasicConcepts#LatencyRequirement), so that the they can be [monitored](BasicConcepts#LatencyMonitor).

###Latency Requirement

The term [latency requirement](http://latency4j.github.io/repo/org/latency4j/LatencyRequirement.html) was chosen by the [Latency4J](https://github.com/latency4j/repo/wiki) developers over SLA (Service Level Agreement) because it was deemed to be more intuitive and did not require any TLAs (Three Letter Acronyms) to make it less of a mouthful.

A [latency requirement](http://latency4j.github.io/repo/org/latency4j/LatencyRequirement.html) models the [fixed latency](BasicConcepts#CappedRequirements) or [expected/average trend]
(BasicConcepts#StatisticalRequirements) of [an operation](BasicConcepts#Category). Put differently, a [latency requirement](http://latency4j.github.io/repo/org/latency4j/LatencyRequirement.html) is the
means by which developers specify how long (in milliseconds) an operation is expected to take, or the acceptable pattern for the [latency](#Latency) of the [operation](BasicConcepts#Category). It can also be
thought of as a rule which operation [latency](#Latency) is expected to obey.

There are two classes of requirements, namely: [capped or fixed cost requirements](BasicConcepts#CappedRequirements); and [statistical requirements](BasicConcepts#StatisticalRequirements).

####Capped Requirement

A [capped requirement](http://latency4j.github.io/repo/org/latency4j/CappedLatencyRequirement.html) specifies an [upper bound] (http://latency4j.github.io/repo/org/latency4j/CappedLatencyRequirement.html#getExpectedLatency--) for [operation latency](#latency).
An [[operation>>#HCategory]] which falls under such a
[[requirements>>
http://latency4j.github.io/repo/org/latency4j/CappedLatencyRequirement.html#getExp
ectedLatency--]] is expected to complete within the specified limit, or else, it would be in breach of the
[[requirement>>
http://latency4j.github.io/repo/org/latency4j/CappedLatencyRequirement.html]]. Put
differently, a capped requirement is a rule of the following form: "[[operation>>#HCategory]] //**x**// shall take
no more than //**y**// milliseconds to complete".

This type of [[requirement>>
http://latency4j.github.io/repo/org/latency4j/CappedLatencyRequirement.html]]
should be used in cases where there is a [[fixed/mandatory upper limit>>
http://latency4j.github.io/repo/org/latency4j/CappedLatencyRequirement.html#getExp
ectedLatency--]] on operation latency.

=== Statistical Requirement ===

[[Statistical requirements>>
http://latency4j.github.io/repo/org/latency4j/StatisticalLatencyRequirement.html]]
are ideal for [[monitoring>>#HLatencyMonitor]] sudden, unexpected, or unusual spikes in [[operation
latency>>#HLatency]].

[[Epsilon>>http://www.obix-labs.com/display/jsp/technology/epsilon.jsp]] uses statistical inferencing when
monitoring [[operations>>#HLatency]] governed by [[statistical requirements>>
http://latency4j.github.io/repo/org/latency4j/StatisticalLatencyRequirement.html
]]. This involves observing a [[pre-defined number of operations>>
http://latency4j.github.io/repo/org/latency4j/StatisticalLatencyRequirement.html#g
etObservationsSignificanceBarrier--]] in order to build an initial picture of the [[average-case latency>>
http://latency4j.github.io/repo/org/latency4j/processing/WorkStatistics.html]] for
such [[operations>>#HCategory]]. Subsequent operations are used to further refine this picture, but will also
trigger [[alerts>>
http://latency4j.github.io/repo/org/latency4j/EpsilonAlertHandler.html]] where
they do not fall within a [[given tolerance of the long running average>>
http://latency4j.github.io/repo/org/latency4j/StatisticalLatencyRequirement.html#g
etToleranceLevel--]].

Put more formally, [[statistical requirements>>
http://latency4j.github.io/repo/org/latency4j/StatisticalLatencyRequirement.html]]
work on the assumption that [[operation latency>>#HLatency]] follows a [[long running pattern>>
http://latency4j.github.io/repo/org/latency4j/processing/WorkStatistics.html]].
Thus [[alerts>>
http://latency4j.github.io/repo/org/latency4j/EpsilonAlertHandler.html]] will only
be generated where an [[operation's latency>>#HLatency]] is deemed to be [[reasonably far away>>
http://latency4j.github.io/repo/org/latency4j/StatisticalLatencyRequirement.html#g
etObservationsSignificanceBarrier--]] from this [[pattern>>
http://latency4j.github.io/repo/org/latency4j/processing/WorkStatistics.html]].

== Latency Monitor== A [[monitor>>
http://latency4j.github.io/repo/org/latency4j/LatencyMonitor.html]] performs the
actual work of measuring the [[latency of an operation>>#HLatency]] which falls under a  given
[[requirement>>#HLatencyRequirement]]. Colloquially speaking, whilst a [[latency
requirement>>#HLatencyRequirement]] defines what is expected to happen, it is the [[latency monitor>>
http://latency4j.github.io/repo/org/latency4j/LatencyMonitor.html]] that measures
[[duration>>#HLatency]] and triggers an [[alarm>>
http://latency4j.github.io/repo/org/latency4j/EpsilonAlertHandler.html]] when the
outcome is not as expected.

As with all other aspects of the library, explicit invocation of the monitor is not required if Epsilon is
integrated with Spring AOP.

== Persistence Manager== A [[persistence manager>>
http://latency4j.github.io/repo/org/latency4j/persistence/WorkDurationPersistenceM
anager.html]] is responsible for persisting and loading historical [[latency>>#HLatency]]  data so that any
information gained is not lost on application failure or exit. It also makes it feasible for end-users to build
custom reporting applications (if they so wish) to analyse [[latency>>#HLatency]] information.

The [[persistence manager>>
http://latency4j.github.io/repo/org/latency4j/persistence/WorkDurationPersistenceM
anager.html]] can be [[specified in the requirement configuration, along with any parameters required for its
initialisation>>Epsilon.ConfigurationFileStructure#H3ClatencyRequirements3E]]. Where none is specified, the
[[default manager>>#HDefaultPersistenceManager]] is used.

===Default Persistence Manager=== The class [[//'DefaultWorkDurationPersistenceManager'//>>
http://latency4j.github.io/repo/org/latency4j/persistence/DefaultWorkDurationPersi
stenceManager.html]] serves as the default [[persistence manager>>
http://latency4j.github.io/repo/org/latency4j/persistence/WorkDurationPersistenceM
anager.html]] where none is [[specified for a
requirement>>Epsilon.ConfigurationFileStructure#H3ClatencyRequirements3E]]. It utilises the file-system for storing
historical [[latency>>#HLatency]] data.

It supports the following configuration parameters.

|=Name|=Type|=Default|=Description |//data.directory//|String (File path)|[[Click here for related Javadoc>>
http://latency4j.github.io/repo/org/latency4j/persistence/DefaultWorkDurationPersi
stenceManager.html#DATA_DIRECTORY_CONFIG_PARAM]]|The directory to which [[duration>>
http://latency4j.github.io/repo/org/latency4j/WorkDuration.html]] files should be
persisted. Note that if the specified directory does not currently exist, this manager will attempt to create it.
|//max.file.bytes//|Long (Kilobytes)|[[Click here for related Javadoc>>
http://latency4j.github.io/repo/org/latency4j/persistence/DefaultWorkDurationPersi
stenceManager.html#MAX_HISTORICAL_DATA_FILESIZE_CONFIG_PARAM]]|Specifies the maximum size of historical
[[duration>>http://latency4j.github.io/repo/org/latency4j/WorkDuration.html]]
files. When a [[duration>>
http://latency4j.github.io/repo/org/latency4j/WorkDuration.html]] file exceeds
this size, it is deleted so that the history can be rebuilt.

It is important to note that historical [[duration>>#HLatency]] files can be deleted in order to refresh or remove
stale [[statistics>>
http://latency4j.github.io/repo/org/latency4j/processing/WorkStatistics.html]].
This can be useful after a major code refactoring, hardware upgrade or significant change in application data.
Essentially, this is recommended each time there is a change that could significantly affect system performance.

===Implementing a Custom Manager=== Implementing a custom manager is as simple as providing a class that adheres to
the interface [[//com.obixlabs.epsilon.persistence.WorkDurationPersistenceManager//>>
http://latency4j.github.io/repo/org/latency4j/persistence/WorkDurationPersistenceM
anager.html]].

==Alert Handler== An [[alert-handler>>
http://latency4j.github.io/repo/org/latency4j/EpsilonAlertHandler.html]] is
invoked by a [[latency monitor>>#HLatencyMonitor]] each time a monitored [[requirement>>#HLatencyRequirement]] is
breached. It is then the job of the [[handler>>
http://latency4j.github.io/repo/org/latency4j/EpsilonAlertHandler.html]] to pass
the alert onto the end-target e.g. by sending a mail notification or by writing the alerts to a log file or
persistent store.

For more details of the [[alert-handlers packaged in the library, click here>>Epsilon.AlertHandlers]].
