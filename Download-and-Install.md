To download and install JICUnit you currently have the following option.

# Maven

Add a dependency to `org.jicunit:jicunit-framework` in `compile` scope. `compile` is used so that the jicunit-gramework JAR gets pulled into the WAR. Also JUnit JAR (`junit:junit`) should have `compile` scope since that JAR is also needed in the WAR. 

    <dependency>
      <groupId>org.jicunit</groupId>
      <artifactId>jicunit-framework</artifactId>
      <version>1.0</version>
      <scope>compile</scope>
    </dependency>