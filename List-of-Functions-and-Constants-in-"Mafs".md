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

**double ROOT2**

The square root of 2, 1.414213562373...
Also known as Pythagoras's constant, it is a frequently used mathematical constant.

**double ROOTPI2**

√(π)/2, 0.886226925453...
Useful for computing the error function (which measures the area of the bell curve)...which I didn't implement in this library yet...

**double log2**

ln(2), 0.69314718056...
Useful for avoiding overflow errors in anything exponential related (such as the cosh and sinh functions).

**double logPI**

ln(π), 1.144729885849...
Useful in several applications, such as computing the Stirling approximation for the log gamma function.

**double Mascheroni**

The Euler-Mascheroni Constant, γ, 0.57721566490153286...
Useful for the digamma function and other special functions.

## Functions:

**Double Double(String string)**

Converts a string to a Double.  It really just calls java's built in function for that...except, for some reason it also converts ∞ and -∞ into inf and -inf...for some reason?  I started making this a while ago, I genuinely don't know why it does that...

**String unsplice(String s, int chop1, int chop2)**

Takes a string, copies it, removes all the characters between chop1 and chop2, then returns the result.  This isn't really Complex Number related, but I needed it to remove trailing zeros and the 0 after the E exponential for my implementation of str(double).

**String str(double dub)**

Converts a double into a String, but does so in a way such that it's human readable.  It shows 12 digits of precision after the decimal point (but still omits trailing zeros and unnecessary decimal points), but also converts to scientific notation when the orders of magnitude reach 1E10 or more, or when they reach 1E-4 or less.  It also just displays 0 when the input is 0, and undefined when the input is NaN.

**long factorial(int n)**

Computes the factorial of an integer, represented as a 64-bit long integer.  If the answer is infinite or overflow, it'll just return 2^63-1.  Otherwise, we simply perform repeated multiplication 2*3*4*...*n.

**double dPow(double d, int a)**

Raises the double d to an integer power a.  It does this by use of [exponentiation by squaring](https://en.wikipedia.org/wiki/Exponentiation_by_squaring), a clever idea that allows us to compute integer exponents through repeated multiplication and squaring.  It should be noted that it is technically even more efficient to do this through the 2^k-ary method, which I am too stupid to understand.

**int sgn(double d)**

Returns the [sign](https://en.wikipedia.org/wiki/Sign_function) of double d, equivalent to d/|d| (unless d is 0, then the answer is 0).

**int csgn(double d)**

Returns the complex signum of double d.  Since the input is real, though, this calculation just boils down to d>=0 ? 1 : -1

**double modPos(double d1, double d2)**

A variation of the modulo where the output is pretty much never negative.  (There's a slight exception to that rule, but it's logical and will be explained later).  The modulo % operation in java does what is known as truncated division where the output is negative if the dividend is negative, and positive if the dividend is positive.  Unfortunately, I myself have never, ever, ever, ever, ever run into a situation where this definition was preferable.  So, I created this function to return the more desirable (for me anyway) version of the modulo, whereby the remainder is always between 0 and d2 (range = [0,d2)).  I just find it to be more consistent this way.

However, as I mentioned, there is a slight caveat.  While modulo operations rarely ever have a negative divisor, in the rare case they do, it's preferable for the output to be negative.  In other words, it's preferable for the output to still be between 0 and d2, although now the range is (d2,0].  However, despite this caveat, this is a rare scenario, and thus I still stuck with the name modPos, because it's almost always positive.


**double sin(double d)**

**double cos(double d)**

**double tan(double d)**

Variations of the built-in `Math.sin`, `Math.cos`, and `Math.tan` functions.  They basically do the exact same thing as those functions, but first, they perform a test: If the input is a multiple of π, sin and tan return 0.  If the input is an odd multiple of π/2, cos returns 0 and tan returns ∞.

You see, if you try computing `Math.sin(Math.PI)`, you won't get 0 like you'd expect.  You'll get 1.224647E-16.  Technically, it's not the computer that's wrong, it's the input that's wrong.  Because `Math.PI` is not (nor could it ever be) exactly equal to π, the sine function is basically returning the sine of that number that's slightly different than π.  This is the same reason for the slight imprecision on cosine and tangent.  So, while it is technically more accurate this way, in some cases, it's not exactly helpful.  So, I've written these variations to help in those situations where you wouldn't want it to be technically more accurate.  For instance, if you create a function that's supposed to return sin(πx), you'd want it to return 0 for all integer values of x.

Two things should be noted, however: First of all, since the modulo operation isn't exactly trivial, these functions are slightly more computationally expensive than their `Math` counterparts.  Second of all, all functions in this library that require cosine, sine, and tangent utilize these implementations rather than the implementations used in `Math`.  Again, this is to avoid imprecision.  You'd want (-1)^(0.5) to evaluate to i, not 6.123233995737E-17+i.

**double[] fsinhcosh(double d)**

Inspired by the FSINCOS function that many assembly level languages use.  This computes the cosh and sinh of d simultaneously.  It does so by first dealing with some special cases (such as underflow or overflow).  Then, it calculates e^d.  Then the reciprocal of e^d.  Then, using cosh(x)=(e^x+e^-x)/2 and sinh(x)=(e^x-e^-x)/2, it returns an array containing {sinh(d), cosh(d)}.