# Testing

This application makes use of a Python testing framework called [nose](http://nose.readthedocs.org/en/latest/). It extends Python's native unittest library to make testing easier.

Below you will find instructions on how to write a compatible test as well as how to execute written tests.

## Writing Tests

For more information not included on this page, please visit the ["Writing Tests" page of nosetests's documentation](https://nose.readthedocs.org/en/latest/writing_tests.html).

Tests for this application live in the [text-geolocator/geolocator/app/tests](https://github.com/gios-asu/text-geolocator/tree/master/geolocator/app/tests) directory. Please see [text-geolocator/geolocator/app/tests/test_nlp.py](https://github.com/gios-asu/text-geolocator/blob/master/geolocator/app/tests/test_nlp.py) for examples on test cases.

To reduce duplicated code, try and combine similar test cases into a unittest.TestCase class where you can define _setUp_ and _tearDown_ methods to be executed before and after, respectively, each test is run. 

## Running Tests

Normally, a simple command-line call to "nosetests" would be sufficient to launch an application's tests. However, because of docker, launching tests is slightly more difficult since the tests must be executed within a docker container. Thankfully, fig is here to help.

To execute tests, navigate to the directory holding _fig.yml_ (text-geolocator/) and execute `sudo fig run web nosetests geolocator`. This will execute all tests within all directories containing 'test' within the text-geolocator/geolocator/ directory. It will write the results of all the executed tests to the terminal.

Here is a summary of commands that might be useful when testing:

* `sudo fig run web nosetests geolocator` - runs all tests
* `sudo fig run web nosetests geolocator/app/tests/test_nlp.py` - runs all tests in _test_nlp.py_
* `sudo fig run web nosetests geolocator/app/tests/test_nlp.py:LocationTaggerTests` - runs all tests within the LocationTaggerTests class
* `sudo fig run web nosetests geolocator/app/tests/test_nlp.py:LocationTaggerTests.test_RemovePunctuations` - runs the test_RemovePunctuations test within the LocationTaggerTests class

## Getting the Code Coverage Report

To track code coverage, this app uses a nose extension called coverage. Details can be found on [the coverage website](http://nedbatchelder.com/code/coverage/) and [the code coverage section of nose's website](http://nose.readthedocs.org/en/latest/plugins/cover.html). On those pages, you will see a variety of commands that can be used to customize the output of the code coverage report.

For a simple check on code coverage status, run `sudo fig run web nosetests --with-coverage --cover-package=geolocator geolocator`.

To produce a detailed html report on the code coverage status, run `sudo fig run web nosetests --with-coverage --cover-package=geolocator --cover-erase --cover-html-dir=/code/coverage_report --cover-html geolocator` (this will put the report in [text-geolocator/coverage_report/](https://github.com/gios-asu/text-geolocator/tree/master/coverage_report))
