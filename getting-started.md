## Prerequisite

Easy Flows requires a Java 1.8+ runtime.

## Building from source

To build Easy Flows from sources, you need to have [git](http://www.git-scm.com) and [maven](http://maven.apache.org/) installed and set up.

Please follow these instructions :

```
$ git clone https://github.com/j-easy/easy-flows.git
$ cd easy-flows
$ mvn install
```

## Use with maven

Easy Flows is a single jar file with no dependencies except SFL4J. You have to add the **_easy-flows-0.3.jar_** file to your application's classpath.

If you use maven, add the following dependency to your **_pom.xml_** :

```xml
<dependency>
    <groupId>org.jeasy</groupId>
    <artifactId>easy-flows</artifactId>
    <version>0.3</version>
</dependency>
```

## Use a snapshot version

To use the current snapshot version `0.4-SNAPSHOT`, you need to declare sonatype's snapshot repository in your `pom.xml`:

```xml
<repositories>
   <repository>
      <id>ossrh</id>
      <url>https://oss.sonatype.org/content/repositories/snapshots</url>
   </repository>
<repositories>
```

or download the jar directly from [sonatype's repository](https://oss.sonatype.org/content/repositories/snapshots/org/jeasy/easy-flows/).