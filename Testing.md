# Testing
Below are some of the test cases considered for testing
## Unit testing 
- Check for MongoDB connection
- Check for MongoDB connection closure
- Search with Null_parameter
- Search with multiple value parameter
- Search with Boolean Values
- Search with empty values
- Search with Interger values
- Search with String values

## Integration testing
Please refer to [TestsInput](https://github.com/gowtham06/ZenDesk/tree/master/app/TestsInput) for testing integrations test cases
- Check for proper execution flow of command line inputs
- Check for display for searchable parameters
- Check for looping 
# To execute the testing script
```sh
$ python -m unittest app/Test.py 
```
You should be able to see last few lines as
```sh
.......
----------------------------------------------------------------------
Ran 9 tests in 0.334s

OK
```



