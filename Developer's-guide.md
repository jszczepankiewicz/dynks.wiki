### Testing and analyzing coverage
Dynks has corresponding test suite and high coverage. Some parts of dynks (mostly `dynks.http.CachingFilter` class) is tested only by integration testing. This is because unit testing was not possible or cost of testing & maintenance of such tests will be ridiculous for given classes. For integration testing jetty daemon is run before running test suite. Keep in mind that code coverage report is not able to track coverage from specific classes in integration testing.

#### Testing requirements
Test requirements are mostly because of integration testing.

* free socket port 8080 (used for integration testing as servlet output from built-in jetty)
* free socket port 9080 (integration testing - control port for jetty)
* redis server running on localhost on default port

#### Running tests (unit + integration)
```
gradle test
```

#### Running code coverage analysis
```
gradle test jacocoTestReport
```

### Releasing
Dynks is released to Maven Central. Command to release artifacts to staging:

```
cd filter
gradle uploadArchive
```