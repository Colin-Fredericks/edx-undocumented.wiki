EdX has moved from Python 2 to 3.

The base.txt file specifies that the following non-standard libraries can be imported into python-graded problems:

* `matplotlib` version 2.2.4
* `numpy` version 1.7.2
* `pyparsing` version 2.2.0
* `scipy` version 0.14.0
* `sympy` version 0.7.1

The following are imported automatically in calc.py for FormulaResponse and NumericalResponse problems:

* `math`
* `operator`
* `numbers`
* `numpy`
* `scipy.constants`
* `functions` (this provides inverse and hyperbolic functions that numpy doesn't)