To download and install JICUnit you currently have the following options.

# Maven

Add a dependency to `org.jicunit:jicunit-framework` in `compile` scope. `compile` is used so that the jicunit-gramework JAR gets pulled into the WAR. Also JUnit JAR (`junit:junit`) should have `compile` scope since that JAR is also needed in the WAR. 

    <dependency>
      <groupId>org.jicunit</groupId>
      <artifactId>jicunit-framework</artifactId>
      <version>1.0</version>
      <scope>compile</scope>
    </dependency>


The `org.jicunit:jicunit-framework` artifact depends on `junit:junit`,  `org.apache.myfaces.trinidad:trinidad-api` and `org.apache.myfaces.trinidad:trinidad-impl` so those JARs will also be included into the test WAR

# Plain-old JAR
Download the following JAR and put it on your test classpath:

* `jicunit-framework.jar`
* [`junit.jar`](http://bit.ly/My9IXz)
* [`hamcrest-core.jar`](http://bit.ly/1gbl25b) needed by JUnit 
