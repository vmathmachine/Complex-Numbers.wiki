This is a list of all functions declared in Complex.  All functions in it are public.  None of them are static.
All functions will be listed as

What_It_Returns Name_Of_Function([input parameter(s)])

When a function is called in the form:

Complex_Number.function([parameters])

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

