In short these are the steps needed to get started:
* Create a WAR project
* Add dependencies to jicunit-framework and junit
* Write tests, either JUnit4 or JUnit3 tests and put those under src/test/java
* Configure jicunit Maven plugin to generate addition files for the WAR
* Configure the Maven WAR plugin to include the test classes
* Build and deploy the test WAR using context URL of e.g 'jicunit'
* Goto the web test runner at e.g http://localhost:7001/jicunit
* or Configure Maven Surefire plugin with a system property pointing to e.g http://localhost:7001/jicunit/tests
* or use the Eclipse plugin

## Configure the WAR project
Here is a snippet for a sample WAR project:
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" 
  xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>org.example</groupId>
  <artifactId>sample-war</artifactId>
  <version>0.0.1</version>
  <name>sample-war</name>
  <description>Sample WAR for JICUnit</description>
  <packaging>war</packaging>
  <dependencies>
    <!-- JUnit and JICUnit jars must be included in the WAR since the tests 
      shall execute in the container -->
    <dependency>
      <groupId>org.jicunit</groupId>
      <artifactId>jicunit-framework</artifactId>
      <version>1.0</version>
      <scope>compile</scope>
    </dependency>
    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>4.11</version>
      <scope>compile</scope>
    </dependency>
  </dependencies>
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-surefire-plugin</artifactId>
        <version>2.17</version>
        <configuration>
          <!-- exclude all test from unit testing since they shall tested 
            in container -->
          <excludes>
            <exclude>**/*</exclude>
          </excludes>
        </configuration>
      </plugin>
      <plugin>
        <groupId>org.jicunit</groupId>
        <artifactId>jicunit-maven-plugin</artifactId>
        <version>1.0</version>
        <executions>
          <execution>
            <id>jicunit-enabling-war</id>
            <goals>
              <goal>jicunit-war</goal>
            </goals>
            <configuration>
              <!-- include the classes that shall be tested in-container -->
              <!-- This goal will generate a list of classes in file called 
                test-suites.txt in the WAR -->
              <includes>
                <include>**/Test*.class</include>
                <include>**/*Test.class</include>
              </includes>
            </configuration>
          </execution>
        </executions>
      </plugin>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-war-plugin</artifactId>
        <version>2.3</version>
        <configuration>
          <webResources>
            <!-- Also include the test classes to the WAR -->
            <resource>
              <directory>${project.build.directory}/test-classes</directory>
              <targetPath>WEB-INF/classes</targetPath>
            </resource>
          </webResources>
        </configuration>
      </plugin>
    </plugins>
  </build>
</project>
```

## Write test
### JUnit4
For JUnit4 tests add the JICUnit runner to any test that shall execute in-contianer. It is possible to add the `@RunWith` annotation a super class. For more advanced samples see [[Advanced Topics]].
Small sample:
```java
import org.jicunit.framework.JicUnitRunner;
import org.junit.Test;
import org.junit.runner.RunWith;

@RunWith(JicUnitRunner.class)
public class TestMinimalSampleJunit4 {
  @Test
  public void testDoSomething() throws Exception {
    System.out.println("hello world JUnit4"  + " using thread " + Thread.currentThread().getName());
  }
}
```

### JUnit3
Using JUnit3 the test must extend from the JICUnit base class.
Small sample:
```java
import org.jicunit.framework.JicUnitTestCase;

public class TestMinimalSampleJunit3 extends JicUnitTestCase {
  public void testDoSomething() throws Exception {
    System.out.println("hello world JUnit3" + " using thread " + Thread.currentThread().getName());
  }
}
```

## Execute tests from Maven
First configure Maven Failsafe plugin.
This snippet assumes that the test WAR is deployed at http://localhost:7001/jicunit
In sample-war folder do "mvn -P run-tests verify" to execute the tests.
The difference between Failsafe plugin and Surefire plugin is only that when using the Failsafe plugin the build won't fail in case there is a failure in the tests. So Failsafe plugin is better to us in integration test builds in for instance Hudson.
The test report from Surefire plugin and Failsafe plugin follows the same format and are parable by for instance Hudson.
```xml
<profile>
  <id>run-tests</id>
  <build>
    <plugins>
      <plugin>
        <groupId>org.apache.maven.plugins</groupId>
        <artifactId>maven-failsafe-plugin</artifactId>
        <executions>
          <execution>
            <id>execute-integration-tests</id>
            <phase>integration-test</phase>
            <goals>
              <goal>integration-test</goal>
            </goals>
            <configuration>
              <includes>
                <include>**/*Test.java</include>
                <include>**/Test*.java</include>
              </includes>
              <systemPropertyVariables>
                <jicunit.url>http://localhost:7001/jicunit/tests</jicunit.url>
              </systemPropertyVariables>
              <forkedProcessTimeoutInSeconds>7200</forkedProcessTimeoutInSeconds>
            </configuration>
          </execution>
        </executions>
      </plugin>
    </plugins>
  </build>
</profile>
```

## Execute tests from Eclipse
First install the JICUnit Eclipse plugin, see [[Download-and-Install]].
Configure the Container URL to launch the tests with at Preference->Java-JICUnit. Typically 'http://localhost:7001/jicunit/tests'

Right click any test package, test class or test method in the 'Package Explorer' and select the menu item called 'Run As->JICUnit Test (in-container)'

Alternative it is possible to simple set the system property called 'jicunit.url' for any JUnit launch configuration. E.g from main menu select 'Run->Run Configurations...', create a new JUnit launch configuration and under the 'Arguments' tab enter the system property -Djicunit.url=http://localhost:7001/jicunit/tests in the 'VM arguments'.