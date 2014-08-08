### I am not using Maven, can I still use JICUnit?
Yes, of course. Just make sure that jicunit-framework.jar and junit.jar, hamcrest-core.jar, trinidad-api.jar and trinidad-impl.jar gets included in the WAR.

In order to use the Web GUI runner there must be a file in the web app called test-suites.txt that list all the test classes that should be displayed in the GUI. E.g
> khg


`
com.example.jicunit.sample.SomeBusinessBeanTest
com.example.jicunit.sample.MinimalSampleTest
`