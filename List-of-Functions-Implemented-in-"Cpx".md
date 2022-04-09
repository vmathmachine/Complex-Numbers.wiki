This is a list of all functions implemented in the class Cpx.  Most of them are public, and all of them are static, since there's no reason to hide any of them from the user, and since there's no reason whatsoever to declare an instance of Cpx.  If a method is private, it will be specified as such.

All functions will be listed as

>What_It_Returns Name_Of_Function([input parameter(s)])


## External Constructors:

**Complex zero()**

Returns a new instance of the complex number 0+0i.  Effectively just new Complex();

**Complex one()**

Returns a new instance of the complex number 1+0i.  Effectively just new Complex(1);

**Complex mOne()**

Returns a new instance of the complex number -1+0i.  Effectively just new Complex(-1);

**Complex two()**

Returns a new instance of the complex number 2+0i.  Effectively just new Complex(2);

**Complex Complex(double d)**

Casts that double to a complex number.  Effectively just new Complex(d);

**Complex iTimes(double d)**

Creates a new instance of the complex number 0+di.  Effectively just new Complex (0,d);

**Complex Complex(String s)**

Constructs a Complex number given the input string, assuming the input string can be read as a valid complex number.  If not, it returns NaN+0i.

**Complex polar(double r, double ang)**

Constructs a complex number given the coordinates in polar notation.

**String str(Complex z)**

Casts z to a string.  It probably doesn't belong in this group, but that's the way I organized the code, so...idk...

## Complex Parts:

**double re(Complex z)**

Returns the real part by value.

**double im(Complex z)**

Returns the imaginary part by value.

**double absq(Complex z)**
Returns the absolute square.

**double abs(Complex z)**
Returns the absolute value.

**double arg(Complex z)**
Returns the polar argument.

**Complex conj(Complex z)**
Returns the complex conjugate.

## Basic Arithmetic:

**Complex add(Complex a, double b)**

**Complex add(double a, Complex b)**

**Complex add(Complex a, Complex b)**

Returns the sum between a and b.

**Complex sub(Complex a, double b)**

**Complex sub(double a, Complex b)**

**Complex sub(Complex a, Complex b)**

Returns the difference between a and b.

**Complex mul(Complex a, double b)**

**Complex mul(double a, Complex b)**

**Complex mul(Complex a, Complex b)**

Returns the product between a and b.

**Complex div(Complex a, double b)**

**Complex div(double a, Complex b)**

**Complex div(Complex a, Complex b)**

Returns the quotient between a and b.

**Complex neg(Complex z)**

Returns -z.

**Complex add(Complex a, Complex b, double c)**

Returns a+b+c.

**Complex mul(Complex a, Complex b, double c)**

Returns a\*b\*c.

**Complex add(Complex a, Complex b, Complex... c)**

**Complex add(double a, Complex b, Complex... c)**

Returns the sum between a, b, and all the varargs in c.

**Complex mul(Complex a, Complex b, Complex... c)**

**Complex mul(double a, Complex b, Complex... c)**

Returns the product between a, b, and all the varargs in c.

## Reciprocal, Square Root, and Other Important Functions:

**Complex inv(Complex z)**
Returns 1/z

**Complex sq(Complex z)**
Returns z²

**Complex cub(Complex z)**
Returns z³

**Complex sqrt(Complex z)**
Returns √(z)

**Complex cbrt(Complex z)**
Returns ³√(z)

**Complex exp(Complex z)**
Returns e^z

**Complex ln(Complex z)**
Returns ln(z)

**Complex log10(Complex z)**
Returns the base 10 logarithm of z.

**Complex pow(Complex a, int b)**

Returns Complex a to the integer power of b through modular exponentiation.

**Complex pow(Complex a, double b)**

Returns Complex a to the power of real double b.

**Complex pow(Complex a, Complex b)**

Returns Complex a to the power of Complex b.

**int logOffset(Complex... z)**

Looks at the varargs in z, computes the difference between the sum of the logs of all varargs and the log of the product of all the varargs.  It then divides this difference by 2πi and returns the result (which is always an integer).  It computes this without using any logarithms, instead making a call to the recursive method `recursiveLogOffset` (which is private).

**Complex logSum(Complex... z)**

Looks at the varargs in z, returns the sum of their logarithms.  It computes this only using one logarithm (2 max, but that'll be changed soon).  It does so by first finding the product of the inputs, then adding 2πi times the logoffset, and along the way, performing some adjustments for overflow and underflow cases.

**private int recursiveLogOffset(Wrapper change, Complex prod, ArrayList<Complex> z)**

This function returns the log offset for the input arraylist z.  But, it also sets prod equal to the product of those inputs, and sets wrapper (a wrapper class for ints) equal to the number of times we've overflowed minus the number of times we've underflowed in computing this product.  Every time we overflow in this recursive calculation, the product divides by 1E300 and the wrapper++'es.  Every time we underflow, the product multiplies by 1E300 and the wrapper--'es.  This function in and of itself acts by performing the same function on an arraylist with one fewer elements, then performing an algorithm to see the log offset between their product and the missing element, then multiplying that collective product by said missing element.  This method was made private because the information it provides is useless unless interpreted correctly.

## Trigonometry:

Both the cosh, sinh, and tanh functions are implemented in such a way that the `Math.exp` function is called at most once.
Implementation details for trigonometric and hyperbolic functions are available [here](https://github.com/vmathmachine/Complex-Numbers/wiki/Trig-&-Hyp-Functions).

**Complex cosh(Complex z)**

Returns the hyperbolic cosine.

**Complex sinh(Complex z)**

Returns the hyperbolic sine.

**Complex tanh(Complex z)**

Returns the hyperbolic tangent.

**Complex cos(Complex z)**

Returns the cosine.  This is computed by cosh(z.mulI());

**Complex sin(Complex z)**

Returns the sine.  This is computed by sinh(z.mulI()).diveqI();

**Complex tan(Complex z)**

Returns the tangent.  This is computed by tanh(z.mulI()).diveqI();

**Complex sec(Complex z)**

**Complex csc(Complex z)**

**Complex cot(Complex z)**

**Complex sech(Complex z)**

**Complex csch(Complex z)**

**Complex coth(Complex z)**

Returns the secant, cosecant, cotangent, hyperbolic secant, hyperbolic cosecant, and hyperbolic cotangent respectively.  This is done by taking the cos, sin, tan, cosh, sinh, or tanh and then finding the reciprocal.

## Inverse Trigonometry:

Implementation details for these can be found on the page on [Inverse Trigonometric Functions](https://github.com/vmathmachine/Complex-Numbers/wiki/Inverse-Trig-&-Hyp-Functions).  It should be noted that each inverse trig function technically has infinitely many solutions, and these functions will only return the principal solutions.

**Complex acosh(Complex z)**

Returns the inverse hyperbolic cosine.

**Complex asinh(Complex z)**

Returns the inverse hyperbolic sine.

**Complex atanh(Complex z)**

Returns the inverse hyperbolic tangent.

**Complex acos(Complex z)**

Returns the arc cosine.  Oddly enough, this isn't defined in terms of the acosh function, but is actually officially defined as π/2-asin(z).  Thus, the branch cuts on acosh and the branch cuts on acos are vastly different from one another.

**Complex asin(Complex z)**

Returns the arc sine.  Defined in terms of the asinh function.

**Complex atan(Complex z)**

Returns the arc tangent.  Defined in terms of the atanh function.

**Complex asec(Complex z)**

**Complex acsc(Complex z)**

**Complex acot(Complex z)**

**Complex asech(Complex z)**

**Complex acsch(Complex z)**

**Complex acoth(Complex z)**

Return the inverse secant, cosecant, cotangent, hyperbolic secant, hyperbolic cosecant, and hyperbolic cotangent respectively.  All of them are defined as the inverse cosine, sine, tangent, hyperbolic cosine, hyperbolic sine, and hyperbolic tangent of 1/z, respectively.