#1.Unittest

***
Unittest is a frameworks which can be used in many languages. Python's unittest module, Sometimes referred to as 'PyUnit', is based on the XUnit framework design. Unittest supports fixtures, test suites, and a test runner to enable automated testing for your code.     
##1.1 Test Fixtures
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
## 1.2 Test Suites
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
## 1.3 Test Case
set of conditions under which a tester will determine whether an application, software system or one of its features is working as it was originally established for it to do.
The test case containing lot of [assert method](https://docs.python.org/3.5/library/unittest.html#assert-methods) to check for and report failures. Usually an assertion expresses a logical condition that is true for results expected in a correctly running system under test. Failure of an assertion typically throws an exception, aborting the execution of the current test.





### 1.4 Test Runner
A test runner is an executable program that runs tests implemented using an xUnit framework and reports the test results. It  is a component which orchestrates the execution of tests and provides the outcome to the user. The runner may use a graphical interface, a textual interface, or return a special value to indicate the results of executing the tests. In the typical usage of a TestSuite object, the run() method is invoked by a TestRunner rather than by the end-user test harness.The testRunner argument can either be a test runner class or an already created instance of it. By default main calls [sys.exit()](https://docs.python.org/3.5/library/sys.html#sys.exit) with an exit code indicating success or failure of the tests run.


You have two ways to run your unit tests. If the test script is a single file with one or more test cases, add these lines after the last test case.

    if __name__ == "__main__":
    unittest.main()

The if block detects how the file is acted upon. If the file is imported into another file, the macro __name__ is unchanged. If the file is executed directly, either from the text editor, from another script, or from the command-line, the __name__ macro resolves into "__main__", and the class method main() gets called. This in turn invokes the run() methods of every test case defined or imported by the script file.
If the script file defines a test suite, first create an instance of TextTestRunner. Then pass the test suite object to the runner's run() method.

    fooRunner = unittest.TextTestRunner()
    fooRunner.run(fooSuite)




***
****
***
***
