This is a list of all functions declared in Complex.  All functions in it are public.  None of them are static.
All functions will be listed as

> What_It_Returns Name_Of_Function([input parameter(s)])

When a function is called in the form:

> Complex_Number.function([parameters])

That Complex_Number will henceforth be referred to as the instance.

Also, just so we're covering all grounds, I might as well list the fields:

## Fields:

**double re** the real part of this instance

**double im** the imaginary part of this instance

**static boolean cbrt_Option**

This determines which convention is used to compute the cube root.  True means cbrt(-1)=-1.  False means cbrt(-1)=(1+√(3)i)/2.  It's set to true by default.

## Constructors:


**Complex()**
Returns instance of 0+0i

**Complex(double x)**
Returns instance of x+0i

**Complex(double x, double y)**
Returns instance of x+yi



**Complex compCheck(double x, double y)**

(Pseudo-constructor) Constructs complex number x+yi, then performs a check on it to differentiate NaNs from Infinities.


## Basic Functions:

**Complex clone()**

Returns a deep copy of the instance.  That is, it creates a new instance of Complex that has identical real and imaginary parts, but a different reference ID.

**Complex copy()**

Returns a deep copy of the instance.  That is, it creates a new instance of Complex that has identical real and imaginary parts, but a different reference ID.

***

**void set(double x, double y)**

Sets the real and imaginary parts equal to x and y, respectively, without changing the local reference.

**void set(Complex z)**

Sets the real and imaginary parts equal to z.re and z.im, respectively, without changing the local reference.

**void set(double x)**

Sets equal to x+0i without changing the local reference.

**void setI(double y)**

Sets equal to 0+yi without changing the local reference.

**void setCheck(double x, double y)**

Sets equal to x+yi, then performs a check on it to differentiate NaNs from Infinities.

**void setPolar(double r, double ang)**

Sets the coordinates in polar notation.

**void setRe(double x)**

Sets the real part without changing the imaginary part.

**void setIm(double y)**

Sets the imaginary part without changing the real part.

**void setAbs(double r)**

Sets the absolute value without changing the argument.  If r is negative, it'll set the absolute value to |r|, then negate it.  So it's not idempotent.

**void setArg(double a)**
Sets the polar argument without changing the absolute value.

***

**boolean equals(Complex z)**

Tests if the instance is *numerically* equivalent to the Complex z.  That is, it checks if re==z.re && im==z.im (or if they're both NaN).  Returns true if they equal, false if they don't.

**boolean equals(double x, double y)**

Tests if the instance is *numerically* equivalent to x+yi.  Returns true if they equal, false if they don't.

**boolean equals(double x)**

Tests if the instance is numerically equivalent to x+0i.  Returns true if they equal, false if they don't.

**boolean equalsI(double y)**

Tests if they instance is numerically equivalent to 0+yi.  Returns true if they equal, false if they don't.

**boolean equalsPolar(double r, double ang)**

Tests if its polar coordinates are equal to the inputted ones.  Returns true if they equal, false if they don't.

**boolean equals(Object o)**

Returns true if the object is complex and numerically equivalent to the instance, false otherwise.

**int hashCode()**

Returns the hash code.  Computed by finding the bits of `re` and `im`, using them to generate 4 32-bit ints, then doing some math stuff to those values to generate a hash value.

**void validate()**

Performs a check to differentiate NaNs from Infinities.


## Number Classification:

**boolean isInf()**

Tests if the instance is infinite.  More specifically, it returns true if (re==∞ || re==-∞ || im==∞ || im==-∞), and false otherwise.

**boolean isNaN()**

Tests if the instance is NaN.  More specifically, it returns true if the real or imaginary part is NaN, and false otherwise.

**boolean isReal()**

Returns whether or not the instance is a real number.  That is, it returns true iff im==0.

**boolean isImag()**

Returns whether or not the instance is an imaginary number.  That is, it returns true iff re==0.

**boolean isInt()**

Returns whether or not the instance is an integer.  (A real integer, Gaussian integers don't count).

**boolean isWhole()**

Returns whether or not the instance is a whole number.  Whole numbers are defined as any real, non-negative integer (0 included).

**boolean isNatural()**

Returns whether or not the instance is a natural number.  Natural numbers are mathematically defined as any real, positive integer (0 not included).


## Cast to String:

**String toString()**

Returns the instance written as a String.  When the imaginary part is infinite, it returns "Complex Overflow".  If the real part overflows, but the imaginary part doesn't, it returns either "Overflow" or "Negative Overflow".  Otherwise, the output is written in the basic real + imaginary i notation.  This implementation, while deceptively simple in appearance, is actually quite complex.  There are a lot of things to consider, lest you end up writing i as 0+1i.

There's also an extra rule to consider.  If one of the components is significantly smaller than the other, and also less than 1E-12, it is not included.  This is to avoid undesirable roundoff error.  This was originally implemented with the applications to a calculator in mind.  Plans to make the toString() more customizable to the user's need are in development.

**String polarString()**

Returns the instance written as a string, but in polar notation.


## Obscure Yet Really Useful Functions:

**double lazyabs()**

Returns what I call the "lazy absolute value" of the instance.  This is not an official mathematical function, but it is still useful nonetheless.  It returns whichever of the two components, re or im, has the largest absolute value.  More specifically, it returns the absolute value of that component; the result is never negative.  The purpose of this is to determine the approximate size of the input without using square roots (as with absolute value) or risking the overflow/underflow limit (as with the absolute square).  It also differs from the absolute square in that it doesn't require multiplications.  It is very useful for scaling a number up or down to a size at which certain operations are easier to perform.

***

**boolean isRoot()**

Returns true if the instance is the principal square root of something, false otherwise.  This is easy to test, as the principal square root will always either have a positive real part, or a zero real part and a nonnegative imaginary part.  Since all numbers are *a* square root, this test boils down to the simple expression:
`re>0 || re==0 && im>=0`

**int csgn()**

Returns the instance divided by the square root of its square.  (Except when the instance is 0, then it just returns 1)  Simplified, it returns 1 if isRoot() is true, -1 if isRoot() is false.

***

**Complex mulcsgn(double a)**

Creates a new instance of the instance, then either negates that instance if a is negative, or keeps it the same if a is positive.  It is just slightly faster than instance.mul(csgn(a)), since copying/negating are less expensive than flat out multiplication.  (The function returns the new instance.)

**Complex muleqcsgn(double a)**

Negates the instance if a is negative, does nothing if a is positive.  Returns the instance.  (Note that the function acts on the instance; if a is negative, the instance's re and im components will be changed).

**Complex mulcsgn(Complex z)**

Does the same thing as mulcsgn(double), but instead of looking at the sign of a double, it looks at the csgn of the Complex parameter.  Just like last time, the instance is unaffected.

**Complex muleqcsgn(Complex z)**

Does the same thing as muleqcsgn(double), but instead of looking at the sign of a double, it looks at the csgn of the Complex parameter.  Just like last time, the instance is affected.

***

**Complex abs2()**

(Not an official math function) Returns a copy of the instance if isRoot() is true, returns a negated copy if isRoot() is false.  In other words, it returns √(instance²).

**Complex rotate(double ang)**

Returns another instance equal to this one, but rotated by `ang` radians counterclockwise.

**Complex rotateEq(double ang)**

Rotates this instance by `ang` radians counterclockwise, then returns said instance.


## Basic Arithmetic:
Note that it might be useful to look at the implementation details to get a sense of how computationally expensive each function is.
Also note that all functions containing "eq" at the end will change the instance's re and im components.

***

**Complex add(double a)**

Creates a new instance equal to the original instance plus a+0i.

**Complex sub(double a)**

Creates a new instance equal to the original instance minus a+0i.

**Complex mul(double a)**

Creates a new instance equal to the original instance times a+0i.

**Complex div(double a)**

Creates a new instance equal to the original instance divided by a+0i.

**Complex mulI(double a)**

Creates a new instance equal to the original instance times 0+ai.

***

**Complex add(Complex a)**

Creates a new instance equal to the original instance plus a.

**Complex sub(Complex a)**

Creates a new instance equal to the original instance minus a.

**Complex mul(Complex a)**

Creates a new instance equal to the original instance times a.

**Complex div(Complex a)**

Creates a new instance equal to the original instance divided by a.

***

**Complex addeq(Complex a)**

Adds Complex a to the instance and returns the instance.

**Complex subeq(Complex a)**

Subtracts Complex a from the instance and returns the instance.

**Complex muleq(Complex a)**

Multiplies the instance by Complex a and returns the instance.

**Complex diveq(Complex a)**

Divides the instance by Complex a and returns the instance.

***

**Complex muleqI(double a)**

Multiplies the instance by 0+ai and returns the instance.

**Complex addeq(doublea)**

Adds a+0i to the instance and returns the instance.

**Complex subeq(double a)**

Subtracts a+0i from the instance and returns the instance.

**Complex muleq(double a)**

Multiplies the instance by a+0i and returns the instance.

**Complex diveq(double a)**

Divides the instance by a+0i and returns the instance.

## Negation And Other Simple Operations:

**Complex neg()**

Returns a negated copy

**Complex conj()**

Returns a conjugated copy

**Complex mulI()**

Returns a copy times +i

**Complex divI()**

Returns a copy times -i

***

**Complex negeq()**

Negates and returns the instance

**Complex conjeq()**

Conjugates and returns the instance

**Complex muleqI()**

Multiplies the instance by +i and returns it

**Complex diveqI()**

Multiplies the instance by -i and returns it


## Polar Operations:

**double absq()**

Returns the absolute square, equal to the square of the absolute value.  Or, simply, re\*re+im\*im

**double abs()**

Returns the abolute value, equal to the pythagorean distance from 0+0i, or simply the square root of the absolute square.  When the input is purely real or purely imaginary, the square root step is skipped and it just returns |re| or |im|.

**double arg()**

Returns the polar argument, equal to the angle counterclockwise from the positive real axis.  Or, simply, atan2(im,re).  When the input is purely real or purely imaginary, it skips the inverse trig step and either returns 0, π/2, -π/2, or π.  Note that, for the sake of consistency, it never returns -π.


## Reciprocal, Square Root, and Other Important Functions:

**Complex inv()**

Returns the reciprocal of the instance, equivalent to the conjugate divided by the absolute square.  Implementation details can be found [here](https://github.com/vmathmachine/Complex-Numbers/wiki/inv).

***

**Complex sq()**

Returns the square of the instance.  More specifically, it returns new Complex((re+im)\*(re-im), 2\*re\*im).  The way the real part is implemented is important as it saves on multiplications as well as helps avoid roundoff errors.

**Complex cub()**

Returns the cube.  Implemented as mul(sq())

***

**Complex sqrt()**

Returns the principle square root of the instance.  Implementation details as well as general information about the algorithm used can be found [here](https://github.com/vmathmachine/Complex-Numbers/wiki/sqrt).

**Complex cbrt()**

Returns the principle cube root of the instance.  Unlike with the square root, Casus Irreducibilis prevents us from representing angle trisection in terms of arithmetic operations, radicals, and real numbers.  Thus, the only way to implement the cube root of a complex number is to convert to polar, cube root the magnitude and divide the angle by 3, then convert back to rectangular and return the result.  (Technically, it would be mathematically easier to use numerical methods to solve the cube root, but that would only be advantageous if implemented in a lower level language.  Since trigonometry and powers are built into the ALU (Arithmetic Logic Unit) of all modern computers, this ends up being faster in java due to there being less overhead).

It should be noted that there's a slight bit of nuance to this function.  When working in the world of strictly real numbers, it's generally accepted that the cube root of a negative real number is another negative real number.  This is fine in that scenario, but causes some problems when working with complex numbers.  Just as every number has 2 square roots (except 0), every number has 3 cube roots (except 0).  For instance, the 3 cube roots of 1 are 1, (-1+√(3)i)/2, and (-1-√(3)i)/2.  Don't believe me?  Try FOILing it out.  And just like with square roots, we've defined something known as the "principal cube root".  Whereby we just take one of the cube roots, and accept that the other 2 are just that number times one of the complex cube roots of 1.  Similar to how we can just take one of the square roots, and accept the other one is just that number times -1 (the other square root of 1).  By convention, we pick whichever cube root has the largest real part.  If it's a tie, we pick whichever one has the largest imaginary part.  By this definition, the cube root of -1 is no longer -1, but instead (1+√(3)i)/2.  So...which one should it be?  Should it be the real cube root?  Or the cube root which is more continuous with the rest of the cube roots?  The answer, I let you decide.  The static field `cbrt_Option` determines which convention we go by.  If true, the cube root of a negative real is a negative real.  If false, it's the cube root in quadrant I of the complex plane.

***

**Complex exp()**

Returns Euler's number e raised to the power of the instance.  Due to Euler's formula, this is equal to exp(re)\*(cos(im)+i\*sin(im)).

**Complex ln()**

Returns the natural (base e) logarithm of the instance.  More specifically, it returns the principle natural logarithm, since there are infinitely many (each separated by an integer multiple of 2πi).  Due to Euler's formula, this is equal to ln|instance| + argument\*i.

***

**Complex pow(int a)**

Raises the instance to an integer power.  It does this by use of [exponentiation by squaring](https://en.wikipedia.org/wiki/Exponentiation_by_squaring), a clever idea that allows us to compute integer exponents through repeated multiplication and squaring.  If the instance is solely real, however, it'll instead perform the double equivalent of this method implemented as dPow, which results in fewer multiplications.  It should be noted that it is technically even more efficient to do this through the 2^k-ary method, which I am too stupid to understand.

**Complex pow(double a)**

Raises the instance to the power of a real double.  If a is an integer between -2^31 and 2^31-1, the function will convert a to an int and compute pow(int a).  Otherwise, if the instance is solely real, it'll perform the double floating point `Math.pow` function on the real part and return that.  If none of those conditions are met, it does things the old fashioned way:  It converts to polar, raises the magnitude to the power of a, multiplies the argument by a, then converts back to rectangular.

**Complex pow(Complex a)**

Raises the instance to the power of Complex number a.  If the instance is, by some chance Euler's number e, it'll perform the exp function on a.  Otherwise, if a is purely real, it'll perform the function pow(double a).  If none of the above conditions are met, the function will simply take the natural log, multiply by a, then take e to the power of that.  It should be noted that, while the third method is simple, it's also computationally expensive.


## Rounding and Modulos:

It should be noted that rounding and modulos are not officially defined for non-real numbers (heck, they're not even officially defined for negative numbers).  This library uses an implementation that, while seemingly makeshift, is actually somewhat practical, and is rather useful in certain fields, such as extending the Riemann Siegel algorithm for the Riemann Zeta function to numbers not on the critical strip.

***

**double floor()**

Returns the floor of the real part.

**double ceil()**

Returns the ceiling of the real part.

**double round()**

Returns the real part rounded to the nearest integer.

***

**Complex mod(Complex a)**

First computes the largest integer multiple of a that can "fit" in the instance.  Then takes the instance minus that part and returns the result.
This is essentially a logical extension of the modulo with sign convention:

+%+=+, +%-=-, -%+=+, -%-=-

Admittedly, I don't use this very often.

**Complex mod_v2(Complex a)**

This is an alteration of the modulo, whereby instead of removing the largest integer multiple that *fits* in the instance, you instead subtract whichever integer multiple is closest to the instance (with certain technicalities about when two multiples are equally close).  This is particularly useful in the application of finding the principle logarithm of something.  Since all complex numbers have infinitely many natural logs, each a distance 2πi away from each other, performing this operation on an un-reduced logarithm, with a set to 2πi, will convert it into a principle logarithm, who's imaginary part falls within the range (-π,π].  It should be noted that this functions noticeably different from the traditional modulo, when performed on two real numbers.  For instance, 4 MOD 3 is still 1, but 5 MOD 3 is now -1, and 4.49 MOD 3 is still 1.49, but 4.51 MOD 3 is now -1.49.  Since we subtract the closest integer multiple, that means instead of getting the smallest positive remainder, we now get whichever remainder is closest to 0.

## Trigonometry:

Both the cos, sin, and tan functions are implemented in such a way that the `Math.exp` function is called at most once.
Implementation details for trigonometric and hyperbolic functions are available [here](https://github.com/vmathmachine/Complex-Numbers/wiki/Trig-&-Hyp-Functions).

**Complex cos()**

Returns the cosine of the complex instance.

**Complex sin()**

Returns the sine of the complex instance.

**Complex tan()**

Returns the tangent of the complex instance.

**Complex cosh()**

Returns the hyperbolic cosine of the instance.  This is computed by mulI().cos();

**Complex sinh()**

Returns the hyperbolic sine of the instance.  This is computed by mulI().sin().diveqI();

**Complex tanh()**

Returns the hyperbolic tangent of the instance.  This is computed by mulI().tan().diveqI();

**Complex sec()**

**Complex csc()**

**Complex cot()**

**Complex sech()**

**Complex csch()**

**Complex coth()**

Returns the secant, cosecant, cotangent, hyperbolic secant, hyperbolic cosecant, and hyperbolic cotangent respectively.  This is done by taking the cos, sin, tan, cosh, sinh, or tanh and then finding the reciprocal.

## Inverse Trigonometry:

Implementation details for these can be found on the page on [Inverse Trigonometric Functions](https://github.com/vmathmachine/Complex-Numbers/wiki/Inverse-Trig-&-Hyp-Functions).  It should be noted that each inverse trig function technically has infinitely many solutions, and these functions will only return the principal solutions.  If you want to know how to find the other solutions, check the bottom of that page.  It should also be noted that, unlike with non-inverse trig functions, where the hyperbolic functions are defined in terms of their regular-trig counterparts, for inverse functions, it's vice versa.  This is because the logarithmic formulas for hyperbolic inverses are simpler than that of the regular trig inverses.

**Complex acosh()**

Returns the inverse hyperbolic cosine.

**Complex asinh()**

Returns the inverse hyperbolic sine.

**Complex atanh()**

Returns the inverse hyperbolic tangent.

**Complex acos()**

Returns the arc cosine.  Oddly enough, this isn't defined in terms of the acosh function, but is actually officially defined as π/2-asin(z).  Thus, the branch cuts on acosh and the branch cuts on acos are vastly different from one another.

**Complex asin()**

Returns the arc sine.  Defined in terms of the asinh function.

**Complex atan()**

Returns the arc tangent.  Defined in terms of the atanh function.

**Complex asec()**

**Complex acsc()**

**Complex acot()**

**Complex asech()**

**Complex acsch()**

**Complex acoth()**

Return the inverse secant, cosecant, cotangent, hyperbolic secant, hyperbolic cosecant, and hyperbolic cotangent respectively.  All of them are defined as the inverse cosine, sine, tangent, hyperbolic cosine, hyperbolic sine, and hyperbolic tangent of 1/z, respectively.