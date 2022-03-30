This is probably more for me than for anybody else.  It's a list of features that I ought to add to my library before I attempt to submit it to Processing Contributed Libraries.

# For the Complex class:

## Basic Functions:

**Complex clone()**

returns a clone.  It does the same thing as `copy()`, but also with all the cool stuff associated with the cloneable interface.

***

**void set(double x)**

sets equal to x+0i

**void setI(double y)**

sets equal to 0+yi

***

**boolean equals(Object o)**

returns true if o is a Complex of the same value, false otherwise.  Just for completeness.

**int hashCode()**

I don't know if I implemented this already, but if not, I will.  I guess I'll just use an implementation similar to the one used for PVectors.

## Basic Arithmetic:

**Complex add(double x, double y)**

returns copy + x+yi

**Complex sub(double x, double y)**

returns copy - (x+yi)

**Complex mul(double x, double y)**

returns copy * (x+yi)

**Complex div(double x, double y)**

returns copy / (x+yi)

**Complex addI(double a)**

returns copy + ai

**Complex subI(double a)**

returns copy - ai

**Complex divI(double a)**

returns copy / (ai)

***

**Complex addeq(double x, double y)**

adds x+yi & returns result

**Complex subeq(double x, double y)**

subtracts x+yi & returns result

**Complex muleq(double x, double y)**

multiplies by x+yi & returns result

**Complex diveq(double x, double y)**

divides by x+yi & returns result

**Complex addeqI(double a)**

adds ai & returns result

**Complex subeqI(double a)**

subtracts ai & returns result

**Complex diveqI(double a)**

divides by ai & returns result

## Polar Operations (to be renamed "Complex Parts"):

**double re()**

It's redundant, yes, but it provides a copy of the real part which, when modified, will _not_ change the object itself.

**double im()**

It's redundant, yes, but it provides a copy of the imaginary part which, when modified, will _not_ change the object itself.

***

**Complex sgn()**

returns the signum.  Not the csgn, the sgn.  More specifically, it returns z / |z|, or exp(arg(z)\*i).  I thought originally that I wouldn't need to implement it, since most people aren't even aware of the signum, much less what it returns for complex numbers, and it didn't seem to play any helpful role in any of the algorithms I had implemented.  That is, until I made a matrix library (with each component being a complex number), in which case I found that, to compute eigenvalues and eigenvectors, the signum turns out to be very, very useful.

## Trig Functions:

Instead of documenting them all, I'm just gonna say it here: There's really no logical reason for trig functions to only be accessible in the Cpx class.  I thought it'd make more sense at first, so we'd only have syntaxes like sin(z) or cos(z).  However, with the `Cpx.` always shoved before it, it's really just an inconvenience.  I mean, it's not like the `exp` or `ln` functions are exclusive to the Cpx class, so why should the trig functions?  I'll be sure to keep the trig functions that are defined in Cpx still there, just to give the programmer the option.  However, I will have the actual algorithms implemented in the Complex class, and have the Cpx versions just say `return z.sin();`.

However, I do plan on implementing two more trig functions that haven't already been created:

**Complex gudermannian()**

returns the Gudermannian function of the prefix.  This is equivalent to the arctangent of the sinh, the arcsine of the tanh, or the antiderivative of the sech function (with gudermannian(0) = 0).  This function is useful, as the sinh, cosh, tanh, sech, csch, and coth (respectively) of the input are equal to the tan, sec, sin, cos, cot, and csc (respectively) of the output.  I might just abbreviate it to `gd()`, as that's how it's notated on Wikipedia.  I also may or may not just implement this in the Cpx class.  Because it's not as fundamental as the other trig functions.

**Complex invGudermannian()**

returns the inverse Gudermannian function of the prefix.  This is equivalent to the atanh of the sine, the asinh of the tangent, the ln(sec(x)+tan(x)), or the antiderivative of the secant (with invGudermannian(0) = 0).  This function is useful (for the opposite reason), as the sin, cos, tan, sec, csc, and cot (respectively) of the input are equal to the tanh, sech, sinh, cosh, coth, and csch (respectively) of the output.  I might just abbreviate it to `invGd()`.  Also, I will implement this exclusively in the Cpx class if and only if I do the same for the gudermannian.

# Cpx:

## Basic Arithmetic:

**Complex add(double a, Complex b, Complex... c)**

returns the sum between a, b, and all the varargs in c.  Note how the first argument is a double.  Also note that there'd be no point in having multiple inputs be doubles, as you could literally just add them together with the `+` operator and have _that_ be the double input.  I also cannot have the last input be a double, as that would violate the syntax rules for varargs.

**Complex mul(double a, Complex b, Complex... c)**

returns the product between a, b, and all the varargs in c.  Note how the first argument is a double.  Also note that there'd be no point in having multiple inputs be doubles, as you could literally just multiply them together with the `*` operator and have _that_ be the double input.  I also cannot have the last input be a double, as that would violate the syntax rules for varargs.

## Reciprocal, Square Root, and Other Important Functions:

**int logOffset(Complex a, Complex b, Complex... c)**

returns ((ln(a)+ln(b)+ln(c[0])+ln(c[1])+...) - ln(a\*b\*c[0]\*c[1]\*...)) / (2πi).  While this might seem arbitrary, it's not.  When working with purely real numbers, it's generally accepted that the sum of the logarithm of multiple numbers is the same as the logarithm of their product.  However, when working with complex numbers, this is no longer the case.  For instance, ln(-1)+ln(-1) = πi+πi = 2πi, while ln(-1*-1) = ln(1) = 0.  Generally, though, if they aren't equal, they'll at least differ from an integer multiple of 2πi (since e^(2πi)=1).  This function ultimately computes what that integer multiple is, and it does so without taking any logarithms.

How does it work?  Well, let's start with the case of just 2 inputs, a and b.  The rules are simple.  If a and b have positive imaginary parts, and a\*b has a negative imaginary part, that means a\*b wraps around the unit circle, going from positive argument to negative argument at the instant it went past π radians.  Thus, ln(a\*b) is 2πi less than ln(a)+ln(b).  If a and be have negative imaginary parts, and a\*b has a positive imaginary part, the same thing happens, but in the opposite direction, and thus ln(a\*b) is 2πi more than ln(a)+ln(b).  In all other cases, ln(a)+ln(b) is the same as ln(a\*b).

Technically, there is an extra special case for when a, b, or a\*b are purely real, but that's a simple fix.  If we just replace "has a positive imaginary part" with "has a positive imaginary part, or is real and negative", then replace "has a negative imaginary part" with "has a negative imaginary part, or is real and positive", then the rules work for those cases.  What about 3 inputs, though? a, b, and c?  Well, we just have to apply this function to a and b, then apply the function to a\*b and c, and finally add together the results.  What about 4?  a, b, c, and d?  Simple, just apply this to a and b, then apply to a\*b and c, then to a\*b\*c and d, and finally add up the results.  And so on and so forth.

**Complex sumLog(Complex a, Complex b, Complex... c)**

Computes the sum of the logarithms of all the inputs.  However, it's considerably more efficient than simply naively taking the logarithm of every single input then adding them all together.  Instead, it multiplies them together, takes the logarithm, and finally adds 2πi times the `logOffset()` function.  However, it also has to make one more check.  You see, if you multiply all the inputs together, there's a chance that the product is an overflow.  Meanwhile, unless one or more inputs are 0 or ±∞, or you just have a ridiculous number of inputs, there's no chance that the actual answer is an overflow.  So, in order to avoid overflow errors, a test has to be performed every iteration.  What's that test?  I...uh...I still have to figure that one out.

## Gamma & Related Functions:

**gamma(Complex z)**

returns the gamma function of z, Γ(z), computed using the Lanczos approximation.  Γ(z) is equal to (z-1)!.  However, unlike the factorial, which people on the internet tend to get into silly, petty arguments about whether or not it's defined for non-integers, the gamma function is unanimously agreed to be defined for all numbers, regardless of if they're integers, or even if they're real.  (With the exception of non-positive integers, for which the gamma function returns ±∞.)

I had actually created this function quite a while back, but left it out of the library I uploaded because I felt it would more belong in an expansion pack of some sort.  Some sort of separate library for complex numbers which also contains several special functions.  Truth be told, I'm still not entirely sure if I should add it to this library, or just include it in an expansion like I said, but I'll leave it up here just in case.

**loggamma(Complex z)**

returns the log gamma function of z, lnΓ(z), computed using the Stirling approximation.  The log gamma function is essentially just the log (ln) of the gamma function, but with some small differences.  First and foremost, while the gamma function blows up quickly, reaching overflow as soon as about 171.625, the log gamma function, being the logarithm of that, takes much longer to reach overflow.  Since it grows at a linearithmic rate of O(zln(z)-z), it reaches overflow at about 2.56\*10^305.  For reference, the double floating point overflow limit is about 1.798\*10^308.  The other main difference is that, while this always returns _a_ logarithm of Γ(z), it doesn't always return the _principal_ logarithm of Γ(z).  The reason for this is rather complicated, so I won't go into it, but rest assured, as long as the input is a positive real, the result will be a real number.

**digamma(Complex z)**

returns the digamma function of z, ψ(z), computed using the Stirling approximation.  ψ(z) is the derivative of lnΓ(z).  While the loggamma function up to a given integer is equal to the sum ln(1)+ln(2)+ln(3)+ln(4)+...+ln(z-1), the digamma function is the sum 1/1+1/2+1/3+1/4+...+1/(z-1).  Well, actually, it's equal to that sum minus the Mascheroni constant, γ≈0.57721566.  In any case, this allows you to compute the harmonic series up to any arbitrarily large number without having to actually compute that many reciprocals.

**trigamma(Complex z)**

returns the trigamma function of z, again, computed using the Stirling approximation.  The trigamma function is the derivative of the digamma function.  It's the sum -1/1²-1/2²-1/3²-...-1/(z-1)².  Well, actually, it's equal to that sum plus π²/6.  In any case, this allows you to compute the Basel problem up to any number without having to compute that many reciprocal squares.

**polygamma(int s, Complex z)**

Returns the s-th polygamma function of z, again, with the Stirling approximation.  This is the s-th derivative of the digamma function.  For s>=1, it's equal to the sum of integers, raised to the power of -s-1, minus the zeta function of s+1, multiplied by (-1)^s*s!.  When s=1, it's the trigamma function.  When s = 0, it's the digamma function.  When s = -1, it's the loggamma function.

**factorial(Complex z)**

The function that officially drags me into one of those silly, petty arguments online.  This returns the factorial of the input, regardless of if it's an integer (z!, or Γ(z+1)).  I figured I ought to implement it, as it's a function that more people are familiar with, probably have a better intuition for, and tells you the exact same thing as any other calculator that let's you take factorials of non-integers.



# Other Changes to Make:

Make the calculation of div and diveq indistinguishable

Even though it was useful for me, personally, to define sgn(0) = 1, I should recognize and respect the fact that sgn(0) is, officially, 0.  As such, I should make all the appropriate changes to my library and its wiki pages to reflect that, while still maintaining algorithmic integrity.  Just to note, csgn(0) will still be 1.



# How to submit this library:

https://discourse.processing.org/t/submit-library-to-processing-contributed-libraries/34105

https://discourse.processing.org/u/prisonerjohn/summary