Mafs (as in Maths, but spelled wrong to reduce the chance of duplicate classes) is a class full of basic math functions essential for the functionality of the Complex class.  Listed below is a list of functions and constants defined in Mafs.

All of the functions and constants are public and static, as there is no need to hide them from the user or to declare an instance of Mafs.

All functions will be listed as
>What_It_Returns Name_Of_Function([input parameter(s)])

All constants will be listed as
>Type Name

## Constants:

**double inf**

Infinity

**double e**

Euler's Number, 2.718281828459045...
The natural exponential base and the only number such that the graph e^x slopes up at a 45° angle at x=0.

**double HALFPI**

π/2, 1.57079632679...
The angle between two perpendicular objects when expressed in radians.  Really just an extension of Processing's HALF_PI, but for doubles.

**double ROOTPI2**

√(π)/2, 0.886226925453...
Useful for computing the error function (which measures the area of the bell curve)...which I didn't implement in this library...

**double log2**

ln(2), 0.69314718056...
Useful for avoiding overflow errors in anything exponential related (such as the cosh and sinh functions).

**double Mascheroni**

The Euler-Mascheroni Constant, γ, 0.57721566490153286...
Useful for the digamma function and other special functions...which I didn't implement in this library...

## Functions:

**Double Double(String string)**

Converts a string to a Double.  It really just calls java's built in function for that...except, for some reason it also converts ∞ and -∞ into inf and -inf...for some reason?  I started making this a while ago, I genuinely don't know why it does that...

**String unsplice(String s, int chop1, int chop2)**

Takes a string, copies it, removes all the characters between chop1 and chop2, then returns the result.  This isn't really Complex Number related, but I needed it to remove trailing zeros and the 0 after the E exponential for my implementation of str(double).

**String str(double dub)**

Converts a double into a String, but does so in a way such that it's human readable.  It shows 12 digits of precision after the decimal point (but still omits trailing zeros and unnecessary decimal points), but also converts to scientific notation when the orders of magnitude reach 1E10 or more, or when they reach 1E-4 or less.  It also just displays 0 when the input is 0, and undefined when the input is NaN.

**double dPow(double d, int a)**

Raises the double d to an integer power a.  It does this by use of [exponentiation by squaring](https://en.wikipedia.org/wiki/Exponentiation_by_squaring), a clever idea that allows us to compute integer exponents through repeated multiplication and squaring.  It should be noted that it is technically even more efficient to do this through the 2^k-ary method, which I am too stupid to understand.

**int sgn(double d)**

Returns the [sign](https://en.wikipedia.org/wiki/Sign_function) of double d, equivalent to d/|d|.
(unless d is 0, then it returns 1.  Even though sgn(0) is, by convention, 0, it was more useful for me when implementing this to have sgn(0) be 1)
In other words, it returns 1 if d>=0 and -1 if d<0.