# How to use Python Packages

## Installing Packages

### PIP 

Python is usually provided out of the box with its own package manager PIP. This allows you to install and manage any packages that are contained on the [Python Package Index (PyPI)](https://pypi.org/). It is important to note at this point that python does come packaged with a set of native modules that can be explored using the [Python Module Index](https://docs.python.org/3.7/py-modindex.html).

To ensure that you have installed PIP you can simply check its version using

`pip -V`

if an error is returned then you need to install it. A guide to installing PIP can be found [here](https://pip.pypa.io/en/stable/installing/).

Now we are sure that PIP is installed it is quick and simple to start installing packages. A comprehensive guide to all the features of PIP is located in its [reference guide](https://pip.pypa.io/en/stable/reference/pip/), but here will be a whistle stop tour of the essential uses. But generally all PIP commands follow the same logical structure

`pip <command> [options]` 

#### Installing new packages

To install new packages simply use the command below replacing _Package_ with the name of the package you want

`pip install Package`

If you need to install updates for a package that you already have then this can be done by adding the upgrade flag 

`pip install -U Package`

#### Uninstalling a package

If you need to uninstall a package then use

`pip uninstall Package`

#### See all installed packages

If you wish to see all the packages you currently have installed as well as their versions then use

`pip list`

## Importing Packages

Now you have all the packages installed and up-to-date that you want to use it is time to call them in python. The simplest way to call the package you want is using the command

`import Package`

this imports Package as a object with the same name. Now if you wish to access a function _foo_ contained within the package you could do so using

`Package.foo()` 

Objects are an instance of a class which can contain a variety of different computational apparatus including, but not limited to, functions, variables and data structures. This may sound like a load technical babble, and that's because it is. Essentially objects can be thought of as directories and functions (and variables, etc) can be thought of files. Inside a directory can be a mixture of sub-directories and files.

Therefore, the object Package can contain another object Bar which contains a function _foo_. This function is accessed using

`Package.Bar.foo()`

For packages that you use often it can get tiresome to have to type out its complete name every time. It is therefore convenient to import these with an alias

`import Package as pg`

functions can then be accessed by using the alias rather than the complete package name

`pg.foo()` 

Occasionally it is desirable to empty the contains of a package into the main namespace, this means that functions (etc) will be accessible without having to call the object first in which they are contained. This can be done by importing the package with

`from Package import *`

then using the function simply as

`foo()`

If you only require a particular item from the object then it can be brought into the main namespace using

`from Package import foo`

## Useful Packages
### Native
* [math](https://docs.python.org/3/library/math.html#module-math) - provides access to the mathematical functions defined by the C standard
* [pickle](https://docs.python.org/3/library/pickle.html#module-pickle) - implements binary protocols for serializing and de-serializing a Python object structure
* [random](https://docs.python.org/3/library/random.html#module-random) - implements pseudo-random number generators for various distributions
* [sys](https://docs.python.org/3/library/sys.html#module-sys) - provides access to some variables used or maintained by the interpreter and to functions that interact strongly with the interpreter

### Community
* [NumPy](https://numpy.org/) - fundamental package for scientific computing with Python
* [SciPy](https://www.scipy.org/scipylib/index.html) - efficient numerical routines such as routines for numerical integration, interpolation, optimization, linear algebra and statistics
* [Matplotlib](https://matplotlib.org/) - plotting library
* [Pandas](https://pandas.pydata.org/) - open source, BSD-licensed library providing high-performance, easy-to-use data structures and data analysis tools 



