## 0.1.2
* Fix issue on Windows with line endings in the parsing of stacktraces.

## 0.1.1
* Improved exception message in case the test class isn't valid. (E.g. test methods not public, etc).

## 0.1.0
Framework:
* Capture all of the original stack trace so even "Caused by" gets displayed. Note that Surefire/Failsafe use their own formatting of the stack trace. "Caused by" will not be presented. Instead the stack trace is displayed sequential.
* Improved the exception message when the test server isn't reachable or the test WAR isn't deployed.

Web runner GUI:
* Switched to JSF Primefaces components. The simple JSF is still their under /index.xhtml.
* Added optional Chuck Norris the programmer facts, by popular request. 

## 0.0.3 - 0.0.4
Improved layout in the web runner GUI.

## 0.0.2
Added a simpler JSF web based GUI side by side with the Trinidad based one. Trinidad seem to have some issues in some app servers.

## 0.0.1
First release for beta testing. Should have all the support but might not be a shiny as it should