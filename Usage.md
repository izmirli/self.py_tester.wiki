## Setup

**0.**
All files should be in the same folder.
* **`test_self.py`** - main tests file (this file alone is enough for most tests).
* 7 txt files (f01.txt, f02.txt, ...) - used for unit 9 tests.
* Other files and folders - instructions and project files, not needed for test and can be deleted after setup.

**1.**
Install external modules ([colorama](https://pypi.org/project/colorama/), [pycodestyle](https://pypi.org/project/pycodestyle/), [Pylint](https://pypi.org/project/pylint/)).
Though not mandatory, it enhances the tests and easy to do.
    From the command prompt (cmd), at the above folder, run this command:

    python -m pip install -r requirements.txt

**2.**
Create a new (empty) file by the name: **`self.py`** (in the above folder, where `test_self.py` is in).

## Usage

1. Edit (or create) **`self.py`** file (in the above folder, where `test_self.py` is in).
    1. Add the functions you were asked to implement (one or more) - exact function names mast be used.
    1. Save file.
1. In the command prompt (cmd) run this command:
```
python test_self.py
```
1. Check tests output to see all is OK, or if a test failed.

## Example
#### Testing 1st exercise

For **exercise 5.3.4** (the 1st exercise checked in these automated tests), function name mast be **`last_early`**, so add your implementation of the function to **self.py** file:
```
def last_early(my_str):
    ...
```
Open command prompt (cmd) and run the tests with: `python test_self.py`

If all is OK, output should look something like this:
```
Exercise 5.3.4 (last_early): OK
----------------------------------------------------------------------
Ran 38 tests in 0.004s

OK (skipped=37)
 1 exercises done successfully
32 exercises left to do
        Next exercises: 5.3.5 (distance), 5.3.6 (filter_teens), 5.3.7 (chocolate_maker)
```

#### Testing 2nd exercise

For the next exercise, **5.3.5**, function name mast be **`distance`**. Add it to **self.py** file (after the previous function from Exercise 5.3.4):
```
def distance(num1, num2, num3):
    ...
```
Now run the tests with same command as before: `python test_self.py`

If all is OK, output should look something like this:
```
Exercise 5.3.4 (last_early): OK
Exercise 5.3.5 (distance): OK
----------------------------------------------------------------------
Ran 38 tests in 0.000s

OK (skipped=36)
 2 exercises done successfully
31 exercises left to do
        Next exercises: 5.3.6 (filter_teens), 5.3.7 (chocolate_maker), 5.4.1 (func)

```
If you'll have a bug in your function, a test for this exercise might fail and the output may look like this:
```
Exercise 5.3.4 (last_early): OK
Exercise 5.3.5 (distance): FAIL
---
True != False : Failed on: num1=4, num2=5, num3=3
---
----------------------------------------------------------------------
Ran 38 tests in 0.007s

FAILED (failures=1, skipped=36)
 1 exercises have problems
 1 exercises done successfully
31 exercises left to do
        Next exercises: 5.3.6 (filter_teens), 5.3.7 (chocolate_maker), 5.4.1 (func)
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