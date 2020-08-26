There are 3 types of tests that are skipped by default:
1. Exercises that have no exact function to implement:
    * Ex 7.2.6 (Shopping list)
    * Ex 8.3.2 (Mariah Carey dict)
    * Ex 9.1.2 (File sort/rev/last)
1. Check your code with **[pycodestyle](https://pycodestyle.pycqa.org/)** that its style conform to [PEP 8](https://www.python.org/dev/peps/pep-0008/).
1. Check your code with **[Pylint](https://www.pylint.org/)** for: errors, coding standard and more.

### How to identify and enable skipped/disabled tests

All of these tests have a special decorator line before their function that disables them (skip the test).
1. In the code of **test_self.py** file, look for these lines:  
`@unittest.skip('Disabled. Enable by commenting this line.')`
2. To enable a test, comment this line by adding the hash character ("#") at the start of the line.

### Specific test info

1. [[test_ex_7_2_6]] (Ex 7.2.6 - Shopping list)
1. [[test_ex_8_3_2]] (Ex 8.3.2 - Mariah Carey dict)
1. [[test_ex_9_1_2]] (Ex 9.1.2 - file sort/rev/last)
1. [[test_pycodestyle]] (check style conform to PEP 8)
1. [[test_pylint]] (check for: errors, coding standard and more)