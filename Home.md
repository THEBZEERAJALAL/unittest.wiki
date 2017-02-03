#1.Unittest

***
Unittest is a frameworks which can be used in many languages. Python's unittest module, Sometimes referred to as 'PyUnit', is based on the XUnit framework design. Unittest supports fixtures, test suites, and a test runner to enable automated testing for your code. 
##1.1 Basic Test Structure   

We can do the unittest by two part frist one is , code to manage test "fixtures", and the test itself. Individual tests are created by subclassing TestCase and overriding or adding appropriate methods. For example,

    import unittest

    class BooleanTest(unittest.TestCase):

        def test(self):
            self.assertTrue(True)

    if __name__ == '__main__':
        unittest.main()
In this case, the BooleanTest has a single test() method, which would fail if True is ever False.

###Running Tests

The easiest way to run unittest tests is to include:

    if __name__ == '__main__':
        unittest.main()
at the bottom of each test file, then simply run the script directly from the command line:

    $ python3 test_boolean.py

.
    ----------------------------------------------------------------------
    Ran 1 test in 0.000s

    OK
This abbreviated output includes the amount of time the tests took, along with a status indicator for each test (the "." on the first line of output means that a test passed). For more detailed test results, include the -v option:

    $ python3 test_simple.py -v

    test (__main__.BooleanTest) ... ok

    ----------------------------------------------------------------------
    Ran 1 test in 0.000s

    OK
Test Outcomes

Tests have 3 possible outcomes:

    ok
The test passes.

    FAIL
The test does not pass, and raises an AssertionError exception.

    ERROR
The test raises an exception other than AssertionError.
  
##1.2 Test Fixtures
A test fixture  is also known as a test context, It is a set of preconditions or state needed to run a test. The developer should set up a known good state before the tests, and return to the original state after the tests. This may involve, for example, creating temporary or proxy databases, directories, or starting a server process. In unittest , the environment in which a test case runs is called the test fixture, and the base TestCase class defines two methods: ***setUp()***, which is called before a test is run, and ***tearDown()***, which is called after the test case has completed. These are present to deal with anything involved in creating or cleaning up the test fixture
### Example:    
    import unittest

    class FixturesTest(unittest.TestCase):

        def setUp(self):
            print('In setUp()')
            self.fixture = range(1, 10)

        def tearDown(self):
            print('In tearDown()')
            del self.fixture

        def test(self):
            print('in test()')
            self.assertEqual(self.fixture, range(1, 10))

    if __name__ == '__main__':
        unittest.main()

The above script produces an output that looks like this,you can see the order of execution of the fixture and test method

    $ python3 test_fixtures.py

.
    ------------------------- Ran 1 test in 0.000s
    
    OK
    In setUp()
    in test()
    In tearDown()
## 1.3 Test Suites
A test suite is a collection of test cases, test suites, or both. It is used to aggregate tests that should be executed together.A test suite is a set of tests that all share the same fixture. The order of the tests shouldn't matter.

### Example:
    import unittest 

    class ConfigTestCase1(unittest.TestCase):
        def setUp(self):
         print ('1a')
            ##set up code

        def runTest(self):
            #runs test
          print('1b')

    class ConfigTestCase2(unittest.TestCase):
        def setUp(self):
          print ('2a')
             ##set up code

        def runTest(self):

            #runs test
         print('2b')

    class ConfigTestCase3(unittest.TestCase):
        def setUp(self):
         print ('3a')
            ##set up code

        def runTest(self):

             #runs test
          print('3b')


    def suite1():
        
            #Gather all the tests from this module in a test suite.
        
        test_suite = unittest.TestSuite()
        test_suite.addTest(unittest.makeSuite(ConfigTestCase1))
        test_suite.addTest(unittest.makeSuite(ConfigTestCase3))
        return test_suite



    runner = unittest.TextTestRunner()
    test_suite = suite1()
    runner.run (test_suite)
## 1.4 Test Case
set of conditions under which a tester will determine whether an application, software system or one of its features is working as it was originally established for it to do.
The test case containing lot of [assert method](https://docs.python.org/3.5/library/unittest.html#assert-methods) to check for and report failures. Usually an assertion expresses a logical condition that is true for results expected in a correctly running system under test. Failure of an assertion typically throws an exception, aborting the execution of the current test.

### 1.5 Test Runner
A test runner is an executable program that runs tests implemented using an xUnit framework and reports the test results. It  is a component which orchestrates the execution of tests and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests. In the typical usage of a TestSuite object, the run() method is invoked by a TestRunner rather than by the end-user test harness.The testRunner argument can either be a test runner class or an already created instance of it. By default main calls [sys.exit()](https://docs.python.org/3.5/library/sys.html#sys.exit) with an exit code indicating success or failure of the tests run.


You have two ways to run your unit tests. If the test script is a single file with one or more test cases, add these lines after the last test case.

    if __name__ == "__main__":
    unittest.main()

Then if block detects how the file is acted upon. If the file is imported into another file, the macro __name__ is unchanged. If the file is executed directly, either from the text editor, from another script, or from the command-line, the __name__ macro resolves into "__main__", and the class method main() gets called. This in turn invokes the run() methods of every test case defined or imported by the script file.
If the script file defines a test suite, first create an instance of TextTestRunner. Then pass the test suite object to the runner's run() method.

    fooRunner = unittest.TextTestRunner()
    fooRunner.run(fooSuite)
##1.6 Running the tests from comandline:
The unittest module can be used from the command line to run tests from modules, classes or even individual test methods:

    python -m unittest test_module1 test_module2
    python -m unittest test_module.TestClass
    python -m unittest test_module.TestClass.test_method
You can pass in a list with any combination of module names, and fully qualified class or method names.

Test modules can be specified by file path as well:

    python -m unittest tests/test_something.py
This allows you to use the shell filename completion to specify the test module. The file specified must still be importable as a module. The path is converted to a module name by removing the ‘.py’ and converting path separators into ‘.’. If you want to execute a test file that isn’t importable as a module you should execute the file directly instead.

You can run tests with more detail (higher verbosity) by passing in the -v flag:

    python -m unittest -v test_module
When executed without arguments Test [Discovery](https://docs.python.org/3.5/library/unittest.html#unittest-test-discovery) is started:

    python -m unittest
For a list of all the command-line options:

    python -m unittest -h

##1.7 The Advantage of unittest framework over Nose:
* unittest allows a [skipif](https://docs.python.org/2/library/unittest.html#unittest.skip) function. It is absentin Nose 
* Unittest allows expcted failure, Nose doesn't deal with expexted failures.
* We can easily parallelize the test runs. But in Nose its difficult to parallelize the tests runs.









