### I am not using Maven, can I still use JICUnit?
Yes, of course. Just make sure that `jicunit-framework.jar`, `junit.jar`, `hamcrest-core.jar`, `trinidad-api.jar` and `trinidad-impl.jar` gets included in the WAR.

In order to use the Web GUI runner there must be a file in the web app called `test-suites.txt` that list all the test classes that should be displayed in the GUI. E.g
`
com.example.jicunit.sample.SomeBusinessBeanTest
com.example.jicunit.sample.MinimalSampleTest
`

To run the test from the local env just use any JUnit runner and set the system property  
`-Djicunit.url` to be the URL where the test WAR is deployed, e.g.  
`-Djicunit.url=http://localhost/my-test-war/tests`

### My JEE server does not properly support web fragments, what shall I do?
It should be possible to simply copy/past the settings in the `web-fragment.xml` inside `jicunit-framework.jar` into the `web.xml` of the test WAR.