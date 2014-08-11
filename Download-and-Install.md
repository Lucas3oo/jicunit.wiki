To download and install JICUnit you currently have the following options.

# Maven

Add a dependency to `org.jicunit:jicunit-framework` using `compile` scope in the test WAR project. Scope `compile` is used so that the `jicunit-framework.jar` JAR gets pulled into the WAR. Also JUnit JAR (`junit:junit`) should have `compile` scope since that JAR is also needed in the WAR. 

    <dependency>
      <groupId>org.jicunit</groupId>
      <artifactId>jicunit-framework</artifactId>
      <version>0.0.1</version>
      <scope>compile</scope>
    </dependency>
    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>4.11</version>
      <scope>compile</scope>
    </dependency>


The `org.jicunit:jicunit-framework` artifact depends on `junit:junit`,  `org.apache.myfaces.trinidad:trinidad-api` and `org.apache.myfaces.trinidad:trinidad-impl` so those JARs will also be included into the test WAR

# Plain-old JAR
Download the following JAR and put it on your test classpath:

* `jicunit-framework.jar`
* [`junit.jar`](http://central.maven.org/maven2/junit/junit/4.11/junit-4.11.jar)
* [`hamcrest-core.jar`](http://central.maven.org/maven2/org/hamcrest/hamcrest-core/1.3/hamcrest-core-1.3.jar) needed by JUnit 
* [`trinidad-api.jar`](http://central.maven.org/maven2/org/apache/myfaces/trinidad/trinidad-api/2.1.0/trinidad-api-2.1.0.jar)
* [`trinidad-impl.jar`](http://central.maven.org/maven2/org/apache/myfaces/trinidad/trinidad-impl/2.1.0/trinidad-impl-2.1.0.jar)

# Eclipse plugin
Download the Eclipse plugin [org.jicunit_1.0.0.jar](https://github.com/Lucas3oo/jicunit/blob/gh-pages/dist/org.jicunit_1.0.0.jar) and save it under Eclipse's plugin folder. Restart Eclipse.