This library comes with a variety of arithmetic operations.

If the operation ends in "eq", that means it applies the operation to whichever Complex number this was applied on.  For instance, the statement:

A.addeq(new Complex(1,1))

is equivalent to:

A += 1+i

On the other hand, if the operation doesn't end in "eq", then the inputs are completely unaffected by the operation and the result is recorded on a new instance of the Complex class.
***
**add** - returns the sum of two numbers

**sub** - returns the difference between two numbers

**mul** - returns the product between two numbers

**div** - returns the quotient between two numbers

**addeq** - adds the second number to the first number and returns the sum

**subeq** - subtracts the second number from the first and returns the result

**muleq** - multiplies the first number by the second and returns the result

**diveq** - divides the first number by the second and returns the result
***
All of these functions have 4 variations in the complex class: one between a complex and a complex, one between a complex and a real double, one between a complex and 2 doubles (representing the real and imaginary parts of another complex number), and one between a complex and an imaginary double.  The fourth of those functions is special, as it ends with a capital i right before the left parenthesis, like so:

***
**addI**

**subI**

**mulI**

**divI**

**addeqI**

**subeqI**

**muleqI**

**diveqI**
***

All of these operations, except div and diveq, use very primitive implementations.  add, sub, addeq, and subeq all simply add/subtract the real and imaginary components.  mul and muleq utilize the distributive property when performed between 2 complex numbers, and may be subject to unavoidable roundoff in some cases.  When operating on one double and one complex, however, mul and muleq simply multiply each component by that double.  And when operating on one complex and one imaginary double, they multiply each component, swap them, and negate one of them.

div and diveq are a bit different, however.  When performing on a Complex and double, the computer must first check if the double is a [denormal](https://en.wikipedia.org/wiki/Subnormal_number).  If not, we simply calculate the reciprocal of the double and multiply each component by that reciprocal.  If it *is* a denormal, however, the reciprocal is an overflow, and we instead have to divide each component by that double.  When performing on a complex and an imaginary double, the same thing happens, but the components are swapped and one is negated.

When performing on two complexes, the divide operations become even more complicated.  We first have to compute the inverse of the divisor, then multiply that by the dividend.  Computing the reciprocal of the divisor requires utilizing the [inv function](https://github.com/vmathmachine/Complex-Numbers/wiki/inv).


The add, sub, mul, and div functions are also defined within the Cpx class.  This external implementation is helpful so that we can subtract a complex from a double, or so that we can take a double divided by a complex.  It's also helpful as it allows us to define add and mul functions with unlimited inputs.  Since addition and multiplication are commutative and associative, the library makes use of varargs to allow for an unlimited input add and mul function, so the user doesn't have to chain together a long series of adds and muls.