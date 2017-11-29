# Testing
Testing in Dedos relies on the [Check](https://libcheck.github.io/check/) framework.

Tests can be run with
``` shell
$ make test  # Makes and runs all tests
# or
$ make unit  # Makes and runs only unit test
             # (not integration tests)
```

Tests are of two types:
* [Integration (application) tests](Testing/Integration-testing)
* [Unit tests](Testing/Unit-testing)
