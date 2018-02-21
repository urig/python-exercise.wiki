The goal of this task is to exercise [file operations](https://docs.python.org/3/tutorial/inputoutput.html#reading-and-writing-files).

In this task you are expected to read a text file, reverse the order of its contents and save it to a new file.

So, for example, given a file that contains the sentence "Hello, World!", your code should save a new file with the contents "!dlroW ,olleH".

## Requirements
In a module called `task5`, write a method called `reverse_file()`.

The method should accept two arguments:
* `input_filename` - is the name of the file containing the input
* `output_filename` - is the name of the file where the output will be saved

Your method should read the contents of the input file, and save the reversed contents to the output file.

*Tip:* If you `open()` a file, you must also `close()` it.