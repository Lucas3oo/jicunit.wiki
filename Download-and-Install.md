To download and install JUnit you currently have the following options.
 
# Plain-old JAR

Download the following JAR and put it on your test classpath:

* [`jicunit-framework.jar`]

# Maven

Add a dependency to `org.jicunit:jicunit-framework` in `compile` scope. `compile` is used so that the jicunit-gramework JAR gets pulled into the WAR. Also JUnit JAR (`junit:junit`) should have `compile` scope since that JAR is also needed in the WAR. 

    <dependency>
      <groupId>org.jicunit</groupId>
      <artifactId>jicunit-framework</artifactId>
      <version>1.0</version>
      <scope>compile</scope>
    </dependency>