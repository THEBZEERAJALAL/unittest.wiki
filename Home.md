#unittest

***
Unittest is a frameworks which can be used in many languages. Python's unittest module, Sometimes referred to as 'PyUnit', is based on the XUnit framework design. Unittest supports fixtures, test suites, and a test runner to enable automated testing for your code.     
### Test Fixtures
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

Output will be like this,you can see the order of execution of the fixture and test method

    $ python3 test_fixtures.py

.
    ------------------------- Ran 1 test in 0.000s
    
    OK
    In setUp()
    in test()
    In tearDown()
### Test Suites
A test suite is a collection of test cases, test suites, or both. It is used to aggregate tests that should be executed together.
### Test Case
set of conditions under which a tester will determine whether an application, software system or one of its features is working as it was originally established for it to do.
### Test Runner
A test runner is an executable program that runs tests implemented using an xUnit framework and reports the test results

***

***

***

***

***
