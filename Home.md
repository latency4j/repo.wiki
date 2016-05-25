Latency4J is a lightweight Java application latency monitoring library. It provides a means to monitor the time elapsed for an operation, 
where the operation boundaries are defined by the application developers. Thus it can be integrated at any granularity, including: simple blocks of code, methods and 
service level interfaces.

It allows developers to define expectations for application latency either as fixed upper bounds, or an expected average trend, and can issue alerts for operations which do not meet the defined expectations. The alert management 
is built around a pluggable API, therefore its both easy to configure and extend. 

This wiki is organised as follows.

* **Quick Start Guides**: These are a collection of quick and easy examples which fit simple use cases of the library. They are intended to be self-contained, thus allowing adopters to get going immediately without having to delve deeper into the documentation.

* **[Maven/Gradle/Ivy Dependencies and Downloading](6.-Dependencies-Information)**: Dependency information required to import library into a target runtime/development build.

* **[Basic Concepts](2.-Basic-Concepts):  An easy-to-digest, and in-depth explanation of the concepts and components that underpin and make up the library. This section covers the various types of latency requirements, alert and latency-perssistence management amongst other things. 

* **[Configuration File Structure](3.-Configuration-File-Structure): The _**quick start guides**_ are aimed at providing sufficient information to get started, including setting up basic config files. This section provides further details on the structure of configuration files, and the relationship between its various elements.

* **[Overriding Configuration Location](4.-Overriding-Configuration-Location): Is a short section on how to override the name and location of the [default _**latency4j.xml**_] configuration file.

* **[Implementing an Alert Handler](5.Implementing-an-Alert-Handler): Describes how to implement a custom alert handler, which can be used with or in place of those provided in the library. 