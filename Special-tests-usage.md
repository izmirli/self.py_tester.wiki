There are 3 types of tests that are skipped by default (5 tests overall):
1. Tests for exercises that have no exact function to implement:
    * Ex 7.2.6 (Shopping list)
    * Ex 8.3.2 (Mariah Carey dict)
    * Ex 9.1.2 (File sort/rev/last)
1. Test your code with **[pycodestyle](https://pycodestyle.pycqa.org/)** and check that its style conform to [PEP 8](https://www.python.org/dev/peps/pep-0008/).
1. Test your code with **[Pylint](https://www.pylint.org/)** for: errors, coding standard and more.

## How to identify and enable skipped/disabled tests

All of these tests have a special decorator line before their function that disables them (skip the test).
1. In the code of **test_self.py** file, look for these lines:  
```python
@unittest.skip('Disabled. Enable by commenting this line.')
```
2. To enable a test, comment this line by adding the hash character ("#") at the start of the line.
```python
# @unittest.skip('Disabled. Enable by commenting this line.')
```

## General code checking tests

* [[test_pycodestyle]] (check style conform to PEP 8)
* [[test_pylint]] (check for: errors, coding standard and more)

## Exercises without exact function
### The problem
1. As you are not asked to implement a function, but a program, it can not be tested like other exercises.
1. The "print actions" can be implemented in deferment ways. It is almost impossible to test it automatically if we do not know exactly what is the expected output.  
For example, if you are asked to print an items list, it can be done by in many ways:  
    * A comma separated line with spaces after each comma ("item1, item2, item3").
    * With semicolon and without spaces ("item1;item2;item3").
    * Each item on a new line ("item1\nitem2\nitem3\n").
    * And many more options...  

### The solution
#### For the first problem (no exact function)
You are asked to wrap your main code in a function named **ex_x_y_z** where x, y, z are the exercise number (for exercise 7.2.6 use: **`ex_7_2_6`**).  
So if you now have your program like this:  
```python
items_string = input('What do you want be to buy? ')`
shopping_list = ...  # make a list from string
while condition:
    action = input('Specify action [1-9]: ')
    ...
```
You need to insert it all to a function with the expected name . Like this:
```python
def ex_7_2_6():
    """Documentation for function"""
    items_string = input('What do you want be to buy? ')
    shopping_list = ...  # make a list from string
    while condition:
        action = input('Specify action [1-9]: ')
        ...
```

If your code already has functions, it may look something like this:
```python
def get_shopping_list():
    items_string = input('What do you want be to buy? ')
    shopping_list = ...  # make a list from string
    return shopping_list

def shopping_list_action(action_num):
    ...  # handle action

def action_loop():
    ... # handle main loop

def main():
    items_list = get_shopping_list()
    action_loop()
```
You'll need to copy all these function into **`self.py`** file, but change `main` function name  to `ex_7_2_6`, like this:
```python
def get_shopping_list():
    ...

def shopping_list_action(action_num):
    ...

def action_loop():
    ...

def ex_7_2_6():
    items_list = get_shopping_list()
    action_loop()
```

#### For the 2nd problem (no specific output/implementation)
Please read specific information for each exercise:

1. [[test_ex_7_2_6]] (Ex 7.2.6 - Shopping list)
1. [[test_ex_8_3_2]] (Ex 8.3.2 - Mariah Carey dict)
1. [[test_ex_9_1_2]] (Ex 9.1.2 - file sort/rev/last)
