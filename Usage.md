There is one main test file (**`test_self.py`**) and a few auxiliary files (that are used by some tests). All files should be in the same folder.

The student should:
1. In the folder test_self.py is in, create a new file by the name: **`self.py`**
1. Add the functions you were asked to implement (one or more) to **self.py** file (exact function names mast be used).
1. In the command prompt (not Python interpreter/console) run this command:
   * For all tests: `python test_self.py -v`
   * For a single test: `python test_self.py -v SelfPyTestCase.test_ex_x_y_z` (x, y, z for exercise x.y.z)

## Example
For **exercise 5.3.7**, function name mast be **`chocolate_maker`**, so add your implementation of the function to **self.py** file:
```
def chocolate_maker(small, big, x):
    ...
```
and run its test with: `python test_self.py -v test_self.SelfPyTestCase.test_ex_5_3_7`

If all is OK, this should be the output:
```
test_ex_5_3_7 (test_self.SelfPyTestCase)
Testing chocolate_maker function ... ok

----------------------------------------------------------------------
Ran 1 test in 0.001s

OK
```

## Special tests

There are 3 types of tests that are skipped by default:
* Exercises that have no exact function to implement:
  * Ex 7.2.6 (Shopping list)
  * Ex 8.3.2 (Mariah Carey dict)
  * Ex 9.1.2 (File sort/rev/last)
* Check your code with **[pycodestyle](https://pycodestyle.pycqa.org/)** that its style conform to [PEP 8](https://www.python.org/dev/peps/pep-0008/).
* Check your code with **[Pylint](https://www.pylint.org/)** for: errors, coding standard and more.

Read here about how to [[use these special tests|Special tests usage]].