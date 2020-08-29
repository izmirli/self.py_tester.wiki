In exercise 9.1.2 you are asked to implement a program that read an external file, and let the user do one of 3 actions on it: **sort** (print distinct file words sorted alphabetically), **rev** (print file lines with reverse characters order) or **last** (print last n lines).

## Read this first
Please read [[Special tests usage]] for information about about:
* How to identify and enable this test.
* The problem with this test and the wrap-up function solution.

## Wrap function
For this exercise, wrap your main code in a function named: **`ex_9_1_2`**  
It should be something like this:
```python
def ex_9_1_2():
    """Documentation for function"""
    ...  # your code here
```
[[More information here|Special-tests-usage#for-the-first-problem-no-exact-function]].

## Specific output/implementation
As actions can be implemented in deferment ways, here are "the agreed" and specific implementation for each action:
1. **sort** - print the sorted words list directly. Give print function the parameter of the list as a single argument.  
Output example: "[word1, word2, word3]".
2. **rev** - print the lines of the file, where each line's characters are in reverse order.  
Output example (for "word1 word2 word3\nword4 word5 word6"): "3drow 2drow 1drow\n6drow 5drow 4drow".
3. **last** - get a number from user and print the given number last lines of the file.
