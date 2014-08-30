* [Runners](#runners)
* [Categories](#categories)
* [Parameterized tests](#parameterized-tests)

# Runners 
If some other runner is also needed to be used then it is possible to indicate that using the JICUnit annotation `org.jicunit.framework.RunInContainerWith`. When JICUnit's runner executes in the container it will look at the annotation and then tell JUnit to use that instead of the default.

Small sample:
```java
import org.jicunit.framework.JicUnitRunner;
import org.jicunit.framework.RunInContainerWith;
import org.junit.Test;
import org.junit.runner.RunWith;

@RunWith(JicUnitRunner.class)
@RunInContainerWith(SomeOtherRunner.class)
public class TestSampleJunit4OtherRunner {
  @Test
  public void testDoThis() throws Exception {
    System.out.println("hello world JUnit4");
  }   
}
```

# Categories
When working with categories then the the tests needs to be annotated with the JICUnit runner. The category suite class will as usual be annotated with the `org.junit.experimental.categories.Categories` runner.

Some sample suite:
```java
import org.junit.experimental.categories.Categories;
import org.junit.experimental.categories.Categories.ExcludeCategory;
import org.junit.experimental.categories.Categories.IncludeCategory;
import org.junit.runner.RunWith;
import org.junit.runners.Suite.SuiteClasses;

@RunWith(Categories.class)
@IncludeCategory(PositiveTestCategory.class)
@ExcludeCategory(NegativeTestCategory.class)
// Note that Categories is a kind of Suite
@SuiteClasses({TestSampleJunit4Category.class}) 
public class Junit4CategorySuite {
}
```

And the test class used in the suite:
```java
import org.jicunit.framework.JicUnitRunner;
import org.junit.Test;
import org.junit.experimental.categories.Category;
import org.junit.runner.RunWith;

@RunWith(JicUnitRunner.class)
public class TestSampleJunit4Category {
  @Category(PositiveTestCategory.class)
  @Test
  public void testDoSomething() throws Exception {
    System.out.println("hello world JUnit4");
  }
  @Category(NegativeTestCategory.class)
  @Test
  public void testDoSomethingThatFailes() throws Exception {
    assertEquals("Expected success status", 200, 500);
  }
}
```

To run selected categories using Maven Surefire plugin see http://maven.apache.org/surefire/maven-surefire-plugin/examples/junit.html#Using_JUnit_Categories

# Parameterized tests
Small sample of Parameterized test that will execute in-container:

```java
import org.jicunit.framework.JicUnitRunner;
import org.jicunit.framework.RunInContainerWith;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.junit.runners.Parameterized;
import org.junit.runners.Parameterized.Parameter;
import org.junit.runners.Parameterized.Parameters;

@RunWith(JicUnitRunner.class)
@RunInContainerWith(Parameterized.class)
public class TestSampleJunit4Parameterized {
  @Parameter(0)
  public String mFunkyData;
  @Parameters(name = "{index}: FunkyData: {0}")
  public static Iterable<Object[]> data() {
    return Arrays.asList(
        new Object[][] {{"Funky4711"},{"JICUnit rocks!"}});
  }  

  @Test
  public void testDoThis() throws Exception {
    System.out.println("hello world JUnit4 " + mFunkyData);
  }
}
```

There is one quirk with parameterized tests. A single test in a test class can not be run unless the complete class has been run once before in Eclipse. The difficulty is to predict the exact name of the test.