How to use PyTest:

1) install `PyTest` to your environment:

`$ source activate your_environment`

`$ conda install pytest`

2) get to the 'MagnePlane' directory

`$ cd ~/stuff/morestuff/MagnePlane `

3) run `py.test` with the following command. 

`$ py.test --ignore src/hyperloop/Python/tests/archive`

This will search all folders for tests using the following criteria:  
* Filenames of the format test_*.py  
* 'Test' prefixed test classes (without an __init__ method) (i.e. `class TestMotor(object)`:  
* 'test_' prefixed test functions or methods are test items (i.e. `def test_case1()`:  

It will also ignore the tests in src/hyperloop/Python/tests/archive which are old tests that are not currently working

You can also the following options to change the test procedure:  
`$ py.test -k TestClassName`  
will run the test class `ClassName`. You can also specify the test method with:  
`$ py.test -k TestClassName.test_method_name`  
You can also use the `-s` option to avoid supressing any output (i.e. print statements) from your program and the `-v` option to get more details on the test results.

Full py.test guide can be found here:  
http://pytest.org/latest/contents.html


