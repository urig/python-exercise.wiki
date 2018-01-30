**Important Note:** You don't have to read and understand this section to complete the exercise successfully. Unit tests are provided as part of the exercise for your convenience, to make it easier for you to check you're in the right direction. If you find this stuff too challenging, feel free to email me for help ([uri.goldstein@post.idc.ac.il](mailto:uri.goldstein@post.idc.ac.il)) or pass it up entirely


## What are they?
Unit tests are small pieces of code that test other pieces of code to make sure they perform correctly. Typically each test is a method. The code being tested is sometimes called the "target" of the test. Unit tests can be run manually or automatically to quickly make sure that the target code does its job correctly.

## Example
Take for example [[Task 1 - Hello, World!]]. You are supposed to create a module called 'task1' and in it, implement a method called `helloWorld()` that returns the string "Hello, World!"

A (somewhat oversimplified) unit test for this task could look like this:

    import task 1

    def test_helloWorld(self):
        expected = 'Hello, World!'
        actual = task1.helloWorld()
        if (expected == actual):
            print("Yay! It works!")
        else:
            print("Oh no. It failed.") 

If you run this method and it prints "Yay" then you've completed the task correctly. If it prints "Oh no..." then something went wrong and requires fixing.

In actuality, unit tests don't use the print() method to indicate success or failure. Instead they use an assertion:

    self.assertEquals(actual, expected)

An assertion does nothing on success and throws a detailed exception on failure. The details in the exception are useful for debugging the target code. For example, if the above assertion fails it prints:

> 





When this code runs

The unit test is in i

Each of the tasks in this exercise has a matching set of unit tests. You can run the unit tests and find out if your code works correctly or not.



Take for example, task 1