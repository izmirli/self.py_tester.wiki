In this exercise you are asked to implement a program that gets a shopping **list** from the user, and let him apply 8 deferment actions on it. After each action is done, user can do another action on the list (unless he chose to exit).

## Read this first
Please read [[Special tests usage]] for information about about:
* How to identify and enable this test.
* The problem with this test and the wrap-up function solution.

## Wrap function
For this exercise, wrap your main code in a function named: **`ex_7_2_6`**  
It should be something like this:
```python
def ex_7_2_6():
    """Documentation for function"""
    ...  # your code here
```
[[More information here|Special-tests-usage#for-the-first-problem-no-exact-function]].

## Specific output/implementation
As some list actions can be implemented in deferment ways, here are "the agreed" and specific implementation for each action:
1. _Print list_ - items are comma delimited with no spaces.  
Example: "Milk,Cottage,Tomatoes".
2. _Print number of items in list_ - print just an integer (with no words before/after it).  
Example: "3".
3. _Is given item in list?_ - print the string 'True' or the string 'False' accordingly.
4. _How many times a given item is in list?_ - print just an integer (with no words before/after it).  
Example: "1".
5. _Delete given item from list_ - **nothing** should be printed, just remove given item from list (if in list). If there is more than one such item, remove only once.
6. _Add given item to list_ - **nothing** should be printed, just add given item from list.
7. _Print all illegal items_ - print comma delimited items with no spaces.  
Example: "7UP,GU".
8. _Remove duplicates_ - **nothing** should be printed, just remove duplicate items from list.  
Example: ['Milk', 'Cottage', 'Milk'] will become: ['Milk', 'Cottage'].