Much of this may change over the next year! edX is currently in the process of moving from Python2 to Python3, and *eventually* that will include the libraries available in assignments.

The base.txt file specifies that the following non-standard libraries can be imported into python-graded problems:

* `lxml` version 3.8.0
* `matplotlib` version 1.3.1
* `markupsafe` version 1.1.1
* `networkx` version 1.7
* `numpy` version 1.6.2
* `pyparsing` version 2.2.0
* `six` version 1.11.0
* `sympy` version 0.7.1

The following are imported automatically in calc.py for FormulaResponse and NumericalResponse problems:

* `math`
* `operator`
* `numbers`
* `numpy`
* `scipy.constants`
* `functions` (this provides inverse and hyperbolic functions that numpy doesn't)