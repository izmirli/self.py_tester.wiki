In this exercise you are asked to implement a program that gets a shopping **list** from the user, and let him apply 8 deferment actions on it. After each action is done, user can do another action on the list (unless he chose to exit).

### The problem
1. As you are not asked to implement a function, but a program, it can not be tested like other exercises.
1. The "print actions" can be implemented in deferment ways. Action 1 for example, print items list, can be done by: printing each item on a new line ("item1\nitem2\nitem3\n"), or on a comma separated line with spaces after each comma ("item1, item2, item3"), or with semicolon and without spaces ("item1;item2;item3") and many more options.  
It is almost impossible to test it automatically if we do not know exactly what is the expected output.

### The solution
1. Wrap your main code in a function named `ex_7_2_6`  
Say you now have your program like this:  
```python
items_string = input('What do you want be to buy? ')`
shopping_list = ...  # make a list from string
while condition:
    action = input('Specify action [1-9]: ')
    ...
```
You need to inset it all to a function with the expected name . Like this:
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