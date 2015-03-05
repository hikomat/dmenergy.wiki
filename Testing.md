Pytest is used for testing. To write tests, place files in the `tests` directory with a prefix `test_`. To run tests issue the following command:

```
py.test tests
```

This will run all tests in the tests directory. The `-k` option allows the user to run specific tests that follow the option. Running tests that match 'myfunction' is as follows:

```
py.test tests -k 'myfunc'
```