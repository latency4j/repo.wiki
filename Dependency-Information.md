[Latency4J binaries](https://oss.sonatype.org/content/groups/public/com/github/latency4j) are distributed via the public [OSS Sonatype](https://oss.sonatype.org/content/groups/public/com/github/latency4j) Nexus [repository](https://oss.sonatype.org/content/groups/public/com/github/latency4j), under the group _***com.github.latency4j***_. See below for sample [maven](#maven) and [gradle](#gradle) dependency inclusion.


#####Maven
----
######Repository
```
<project>
...
  <repositories>
    <repository>
      <id>oss-sonatype</id>
      <name>oss-sonatype</name>
      <url>https://oss.sonatype.org/content/groups/public</url>
    </repository>
...
</project>
```
######Dependency Definition
```
...
<dependency>
	<groupId>com.github.latency4j</groupId>
	<artifactId>latency4j</artifactId>
	<version>...</version>
</dependency>
...
```
#####Gradle
----
######Repository
```
repositories {
    ...
    maven {
        url "https://oss.sonatype.org/content/groups/public"
    }
}
```
######Dependency Definition
```
compile group: 'com.github.latency4j', name: 'latency4j', version: '...'
```