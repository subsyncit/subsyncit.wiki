Python3 is required, as well as some `pip3` installed modules:

```
pip3 install requests watchdog tinydb sh glob2 decorator boltons docker
```

From the run-time dependencies, licenses are as follows:

1. Requests is Apache 2.0 licensed and maintained at http://python-requests.org
2. Watchdog is Apache 2.0 licensed and maintained at https://github.com/gorakhargosh/watchdog
2. TinyDB is MIT licensed and maintained at https://github.com/msiemens/tinydb

# Running Subsyncit in developer mode

Same as for [Client setup](Subsyncit-Client-Setup)

# Running the integration tests

Integration tests need you to have Docker fully installed, as they use a dockerized Subversion/Apache for as the target for testing.

In the checkout directory, run:

```
# from the checkout directory
python tests/integration_tests_of_sync_operations.py all <size-of-big-file>

# or 
python tests/integration_tests_of_sync_operations.py

# or 
python tests/integration_tests_of_sync_operations.py <test_function_name> <size_of_big_file>
```

`<size_of_big_file>` is a number of megabytes and allows for a crude performance test, in the
`test_a_partially_downloaded_big_file_recovers` test. I run with '512' but if your machine is really 
fast and the **that** test fails, then make it 1024 or higher.

The test suite (even for one test only), when run, delete and recreate the integrationTests folder on that dockerized subversion server, but at the end of the test run, it leaves the server running: http://localhost:8099/svn/testrepo so that you can inspect the results.

You can change `all` to the name of a single test method to run if you want to focus on one test.

You can omit both arguments to accept defaults (all and 512) or have both.

If you've finished running tests for Subsyncit for the day, given the Svn/Apache is "up" on a known port with a known user/password:

```
docker kill subsyncitTests
```

# Contributions

Contributions are welcome via the pull-request system. Please include a Contributor License Agreement (CLA) with the pull request, as detailed here: [/paul-hammant/subsyncit/blob/master/clas/template.md](https://github.com/paul-hammant/subsyncit/blob/master/clas/template.md).

# Community

* Developers should congregate on the [subsyncit-dev email list](https://groups.google.com/forum/#!forum/subsyncit-dev) if they feel a need to discuss something.
* Issues should be raised on [paul-hammant/subsyncit/issues (here on GitHub)](https://github.com/paul-hammant/subsyncit/issues)
