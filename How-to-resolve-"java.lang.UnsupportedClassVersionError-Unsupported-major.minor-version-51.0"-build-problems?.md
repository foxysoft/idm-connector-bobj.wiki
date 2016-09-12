This problem occurs when you try to use any Maven version higher than 3.2.5 with Java 6, which is not supported.

You have two options:

1. Downgrade Maven to version 3.2.5 [(download)](https://archive.apache.org/dist/maven/maven-3/3.2.5/) or lower
2. Upgrade your JVM to Java 7 or higher

If unsure, **choose option 1**, as this is less likely to result in negative side effects on SAP IDM itself.
