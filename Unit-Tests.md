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

If you run this method and it prints "Yay..." then you've completed the task correctly. If it prints "Oh no..." then something went wrong and requires fixing.

In actuality, unit tests don't use the print() method to indicate success or failure. Instead they use an assertion:

        self.assertEquals(actual, expected)

An assertion does nothing on success and throws a detailed exception on failure. The details in the exception are useful for debugging the target code. For example, if the above assertion fails it prints:

    Traceback (most recent call last):
      File "c:\dev\urig\python-exercise\task1\task1tests.py", line 9, in test_helloWorld
        self.assertEquals(actual, expected)
    AssertionError: 'Hello , World!' != 'Hello, World!'
    - Hello World!
    ?      -
    + Hello, World!

See how the assertion exception gives you both the expected and actual values. In this case, it shows that we've forgotten the comma (,) after "Hello".

## In the Exercise
We've made available a set of unit tests for all the tasks in the exercise. You can download the test as a .zip file from here: [https://github.com/urig/python-exercise/archive/master.zip](https://github.com/urig/python-exercise/archive/master.zip)

Once you've unzipped the file you'll find a set of folders - one for each task. Each folder contains the unit tests for its task in a file called `tests.py`. 

To run the tests for a given task (example: task1):
1. Open a command prompt or terminal. (In windows press the 'Windows' key followed by 'R'. Type `cmd` and hit enter)
2. `cd` to the folder where you've unzipped the zip file.
3. To run the tests for `task1` use `python -m unittest task1\tests.py`
4. Successful output would look like this:

    .
    ----------------------------------------------------------------------
    Ran 1 test in 0.001s
    
    OK

5. You can run the tests for all tasks with the command `python -m unittest`

Good luck!