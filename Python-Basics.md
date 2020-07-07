# Python Basics

1. [Defining Variables](#Defining-Variables)
2. [Numeric Operations](#Operations)
3. [Lists & Array](#Lists--Arrays)

## Defining Variables

Assigning variables is one of the most fundamental processes in any programming language. By assigning a piece of data (such as a number, a string or an array) to a variable you are saving it to memory space, and providing a method to recall that data by using the variable name. Without assigning data to variables, in almost all cases, the data will not be stored and will be irretrievable.

Lets start with a simple case, assigning a few natural numbers to variables named using letters. The variable is opened by asserting it in plain text at the beginning of the line, the data is then assigned using the `=` operator followed by the number we want.

```python
a = 3
b = 4
c = 5
```

Notice how at no point during variable declaration are strict data-types enforced. This is because Python makes use of dynamic data-typing, a core principal the programming language is built about.

However, if you do need to ensure that the data assigned to a variable is stored as a specific data-type then there are native function in the global namespace to allow you to do this. When dealing with numbers there are 4 native data-types in Python, these being integer, float, long and complex. For this tutorial however, we will only deal with integers and floats. 

```python
a = int(3)
b = float(4)
```

This has assigned 3 to a as an integer and 4 to b as a float.

## Numeric Operations

Now we have some variables defined we can start to use them in some operations. Let us start with some basic addition, which is performed using the addition operator `+`.

```python
print(a+b)
>>> 7
print(b+c)
>>> 9
```

In the example above the `print()` function has been utilised to return the result of the operation to the console. If you wished to store the result in another variable rather than returning it this can be done by treating the operation as the data and assigning it as shown before.

```python
A = a+b
print(A)
>>> 7
```

Of course we need more numerical operators than just addition and these are provided. Subtraction, multiplication and division are shown respectively below, using the print function to return the result directly to the console.

```python
print(b-a)
>>> 1
print(a*b)
>>> 12
print(a/3)
>>> 1.0
```

Numeric operations can be combined in a single line to construct more complex equations, an important note at this point is that Python follows standard arithmetic ordering. A combination of several numerical operators is demonstrated.

```python
print(a+b*c) 
>>> 24
print(a*b+c)
>>> 17
print(a*b/c)
>>> 2.4
```

It is also possible to utilise exponents.

```python
print(a**b)
>>> 81
```

### Lists & Arrays
 
_**-Under Construction-**_