This is a list of all functions declared in Complex.  All functions in it are public.  None of them are static.
All functions will be listed as

> What_It_Returns Name_Of_Function([input parameter(s)])

When a function is called in the form:

> Complex_Number.function([parameters])

That Complex_Number will henceforth be referred to as the prefix.

### Constructors:

**Complex()**
(No parameters)  Returns instance of 0+0i

**Complex(double x)**
Returns instance of x+0i

**Complex(double x, double y)**
Returns instance of x+yi

### Basic Functions:

**Complex copy()**
Returns a deep copy of the prefix.  That is, it creates a new instance of Complex that has identical real and imaginary parts, but a different hash code and reference ID.

**void set(double x, double y)**
Sets the real and imaginary parts equal to x and y, respectively, without changing the reference or hash code.

**void set(Complex z)**
Sets the real and imaginary parts equal to z.re and z.im, respectively, without changing the reference or hash code.

**boolean equals(Complex z)**
Tests if the prefix is *numerically* equivalent to the Complex z.  That is, it checks if re==z.re && im==z.im.  Returns true if they equal, false if they don't.

**boolean equals(double x, double y)**
Tests if the prefix is *numerically* equivalent to x+yi.  Returns true if they equal, false if they don't.

**boolean equals(double x)**
Tests if the prefix is numerically equivalent to x+0i.  Returns true if they equal, false if they don't.

**boolean equalsI(double y)**
Tests if they prefix is numerically equivalent to 0+yi.  Returns true if they equal, false if they don't.

### Number Classification:

**boolean isInf()**
Tests if the prefix is infinite.  More specifically, it returns true if (re==∞ || re==-∞ || im==∞ || im==-∞), and false otherwise.

**boolean isReal()**
Returns whether or not the prefix is a real number.  That is, it returns true iff im==0.

**boolean isImag()**
Returns whether or not the prefix is an imaginary number.  That is, it returns true iff re==0.

**boolean isInt()**
Returns whether or not the prefix is an integer.  (A real integer, Gaussian integers don't count).

**boolean isWhole()**
Returns whether or not the prefix is a whole number.  Whole numbers are defined as any real, non-negative integer (0 included).

*boolean isNatural()**
Returns whether or not the prefix is a natural number.  Natural numbers are mathematically defined as any real, positive integer (0 not included).

### Cast to String:

**String toString()**
Returns the prefix written as a String.  When the imaginary part is infinite, it returns "Complex Overflow".  If the real part overflows, but the imaginary part doesn't, it returns either "Overflow" or "Negative Overflow".  Otherwise, the output is written in the basic real + imaginary i notation.  This implementation, while deceptively simple in appearance, is actually quite complex.  There are a lot of things to consider, lest you end up writing i as 0+1i.

There's also an extra rule to consider.  If one of the components is significantly smaller than the other, and also less than 1E-12, it is not included.  This is to avoid undesirable roundoff error.  This was originally implemented with the applications to a calculator in mind.  Plans to make the toString() more customizable to the user's need are in development.

### Obscure Yet Really Useful Functions:

**double lazyabs()**
Returns what I call the "lazy absolute value" of the prefix.  This is not an official mathematical function, but it is still useful nonetheless.  It returns whichever of the two components, re or im, has the largest absolute value.  More specifically, it returns the absolute value of that component; the result is never negative.  The purpose of this is to determine the approximate size of the input without using square roots (as with absolute value) or risking the overflow/underflow limit (as with the absolute square).  It also differs from the absolute square in that it doesn't require multiplications.  It is very useful for scaling a number up or down to a size at which certain operations are easier to perform.

**boolean isRoot()**
Returns true if the prefix is the principal square root of something, false otherwise.  This is easy to test, as the principal square root will always either have a positive real part, or a zero real part and a nonnegative imaginary part.  Since all numbers are *a* square root, this test boils down to the simple expression:
`re>0 || re==0 && im>=0`

**int csgn()**
Returns the prefix divided by the square root of its square.  (Except when the prefix is 0, then it just returns 1)  Simplified, it returns 1 if isRoot() is true, -1 if isRoot() is false.

**Complex mulsgn(double a)**
Creates a new instance of the prefix, then either negates that instance if a is negative, or keeps it the same if a is positive.  It is just slightly faster than prefix.mul(sgn(a)), since copying/negating are less expensive than flat out multiplication.  (The function returns the new instance.)

**Complex muleqsgn(double a)**
Negates the prefix if a is negative, does nothing if a is positive.  Returns the prefix.  (Note that the function acts on the prefix; if a is negative, the prefixes re and im components will be changed).

**Complex mulsgn(Complex z)**
Does the same thing as mulsgn(double), but instead of looking at the sign of a double, it looks at the csgn of the Complex parameter.  Just like last time, the prefix is unaffected.

**Complex muleqsgn(Complex z)**
Does the same thing as muleqsgn(double), but instead of looking at the sign of a double, it looks at the csgn of the Complex parameter.  Just like last time, the prefix is affected.

**Complex abs2()**
(Not an official math function) Returns a copy of the prefix if isRoot() is true, returns a negated copy if isRoot() is false.  In other words, it returns √(prefix²).

### Basic Arithmetic:
Note that it might be useful to look at the implementation details to get a sense of how computationally expensive each function is.
Also note that all functions containing "eq" at the end will change the prefix's re and im components.

**Complex add(double a)**
Creates a new instance equal to the prefix plus a+0i.

**Complex sub(double a)**
Creates a new instance equal to the prefix minus a+0i.

**Complex mul(double a)**
Creates a new instance equal to the prefix times a+0i.

**Complex div(double a)**
Creates a new instance equal to the prefix divided by a+0i.

**Complex mulI(double a)**
Creates a new instance equal to the prefix times 0+ai.

**Complex add(Complex a)**
Creates a new instance equal to the prefix plus a.

**Complex sub(Complex a)**
Creates a new instance equal to the prefix minus a.

**Complex mul(Complex a)**
Creates a new instance equal to the prefix times a.

**Complex div(Complex a)**
Creates a new instance equal to the prefix divided by a.

**Complex addeq(Complex a)**
Adds Complex a to the prefix and returns the prefix.

**Complex subeq(Complex a)**
Subtracts Complex a from the prefix and returns the prefix.

**Complex muleq(Complex a)**
Multiplies the prefix by Complex a and returns the prefix.

**Complex diveq(Complex a)**
Divides the prefix by Complex a and returns the prefix.

**Complex muleqI(double a)**
Multiplies the prefix by 0+ai and returns the prefix.

**Complex addeq(doublea)**
Adds a+0i to the prefix and returns the prefix.

**Complex subeq(double a)**
Subtracts a+0i from the prefix and returns the prefix.

**Complex muleq(double a)**
Multiplies the prefix by a+0i and returns the prefix.

**Complex diveq(double a)**
Divides the prefix by a+0i and returns the prefix.

### Negation And Other Simple Operations:

**Complex neg()**
Returns a negated copy

**Complex conj()**
Returns a conjugated copy

**Complex mulI()**
Returns a copy times +i

**Complex divI()**
Returns a copy times -i

**Complex negeq()**
Negates and returns the prefix

**Complex conjeq()**
Conjugates and returns the prefix

**Complex mulIeq()**
Multiplies the prefix by +i and returns it

**Complex divIeq()**
Multiplies the prefix by -i and returns it

### Polar Operations:

**double absq()**
Returns the absolute square, equal to the square of the absolute value.  Or, simply, re*re+im*im

**double abs()**
Returns the abolute value, equal to the pythagorean distance from 0+0i, or simply the square root of the absolute square.  When the input is purely real or purely imaginary, the square root step is skipped and it just returns |re| or |im|.

**double arg()**
Returns the polar argument, equal to the angle counterclockwise from the positive real axis.  Or, simply, atan2(im,re).  When the input is purely real or purely imaginary, it skips the inverse trig step and either returns 0, π/2, -π/2, or π.  Note that, for the sake of consistency, it never returns -π.

### Reciprocal, Square Root, and Other Important Functions:

**Complex inv()**
Returns the reciprocal of the prefix, equivalent to the conjugate divided by the absolute square.  Implementation details can be found [here](https://github.com/vmathmachine/Complex-Numbers/wiki/inv).

**Complex sq()**
Returns the square of the prefix.  More specifically, it returns new Complex((re+im)*(re-im), 2*re*im).  The way the real part is implemented is important as it saves on multiplications as well as helps avoid roundoff errors.

**Complex cub()**
Returns the cube.  Implemented as mul(sq())

**Complex sqrt()**
Returns the principle square root of the prefix.  Implementation details as well as general information about the algorithm used can be found [here](https://github.com/vmathmachine/Complex-Numbers/wiki/sqrt).

