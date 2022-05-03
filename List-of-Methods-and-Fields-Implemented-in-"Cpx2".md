This is a list of methods and fields implemented in Cpx2.

All methods will be listed as

> What_It_Returns Name_Of_Function([input parameter(s)])

All fields and methods are static.  There is no reason whatsoever to declare an instance of Cpx2.

It should be noted that most functions in Cpx2 are what are known as Special functions (as opposed to elementary functions).  Elementary functions can be written as some combination of addition, subtraction, multiplication, division, powers, and logarithms.  As such, when we account for Euler's identity, we find that all elementary functions can be implemented for complex numbers using some combination of built-in floating point functions.  Special functions, on the other hand, have to be approximated.  Whether by Taylor's series expansions, asymptotic expansions, Pade approximants, harmonic sums, continued fractions, or something else, they all have to be approximated one way or another.

## Fields:

**public double[] Bernoulli**

Contains the Bernoulli numbers from 0 to 14 inclusive.  Bernoulli[1] is positive 1/2.

***

## Gamma and Related Functions

The following are all methods related to the gamma function.

***

### Public Methods


**Complex gamma(Complex z)**

Returns the gamma function of z, Γ(z), equivalent to (z-1)!, except it also works for non-integers.  When the input's real part is greater than 1/2, this is computed via the Lanczos approximation.  When the input's real part is less than 1/2, we instead compute Γ(1-z) with the Lanczos approximation, then compute Γ(z) with the reflection formula Γ(z)Γ(1-z) = πcsc(πz).

For integers, this is equivalent to the product of all numbers before z.

**Complex factorial(Complex z)**

Returns the factorial of the complex input z, z!.  While factorials are only unambiguously defined for whole integers, that certainly doesn't stop Google, DuckDuckGo, Wolfram Alpha, Texas Instruments calculators, or the Windows 10 desktop calculator.  So, here you go.  z!.  AKA, Γ(z+1).  Also, (z+1)! = z!\*(z+1).  This is just as much true for complex numbers as it is for integers.

**Complex loggamma(Complex z)**

Returns the log-gamma function, lnΓ(z).  Computed via the Stirling Approximation of lnΓ(z+5)-ln(z(z+1)(z+2)(z+3)(z+4)).  When the input's real part is less than 1/2, we do the same thing, but using the reflection formula.  It should be noted that, while this does return *a* logarithm of the gamma function, it doesn't always return the principal value.  It might return the logarithm plus some multiple of 2πi.

Just as the gamma function is the product of all numbers before z, the loggamma function is the sum of the natural logarithm of all numbers before z.

**Complex digamma(Complex z)**

Returns the digamma function, ψ(z), equivalent to d/dz lnΓ(z), or (d/dz Γ(z))/Γ(z).  Computed via the first derivative of the Stirling Approximation, for ψ(z+5)-1/z-1/(z+1)-1/(z+2)-1/(z+3)-1/(z+4).  When the input's real part is less than 1/2, we do the same thing, but using the reflection formula ψ(z)-ψ(1-z) = -πcot(πz).

Just as the loggamma function is the sum of all logarithms before z, the digamma function is the sum of all reciprocals before z (plus some constant).  That is to say, ψ(z) = -γ+1/1+1/2+1/3+...+1/z for integer values of z.  It also obeys the relation ψ(z+1) = ψ(z)+1/z.

**Complex polygamma(int m, Complex z)**

Returns the m-th polygamma function, ψ_m(z), equivalent to d^m/dz^m ψ(z), or d^(m+1)/dz^(m+1) lnΓ(z).  Computed via the (m+1)-th derivative of the Stirling Approximation.  But again, we perform it on z+5, then subtract some terms.  When the input's real part is less than 1/2, we do the same thing, but with the reflection formula ψ_m(z)-(-1)^m*ψ_m(1-z) = d^m/dz^m (-πcot(πz) ).

It obeys the relation ψ_m(z+1) = ψ_m(z) + (-1)^m\*m!/z^(m+1).  Don't look at me, I didn't invent these functions.

There are some special cases.  If m is 0, this returns the digamma function.  If m is -1, this returns the log gamma function.  If m is -2, this will return the log of the K-function + z(ln(2π)+1-z)/2.  But the K-function doesn't exist yet, because it's reflector involves the Clausen function.  So as of right now, if m is an integer less than -1, the answer will be NaN.


**Complex logGammaReflector(Complex z)**

This function actually is elementary (well, kind of).  The reflector for the gamma function is Γ(z)Γ(1-z) = πcsc(πz).  The reflector for the log gamma function, though, isn't as simple.  Instead of simply being lnΓ(z)+lnΓ(1-z) = ln(π) - ln(sin(πz)), it's lnΓ(z)+lnΓ(1-z) = ln(π) - ln(abs2(sin(πz))) + πi\*csgn(z/i)(floor(Re(z))+ceil(Re(z))-1)/2 + (Re(z) is an integer) ? πi/2 : 0.  Yeah, quite a bit more complicated.  So, this function basically returns that expression on the right.  Which is basically just ln(πcsc(πz)), but plus some multiple of 2πi that makes it so, if you graphed this out as a function of x+yi, you would only see a few branch cuts.

Is this a weird function?  Yes.  So why did I make it public?  Because it honestly wouldn't hurt to use it.  All special cases are dealt with in the function itself, and it's basically just the logarithm of the sine, but with some continuity adjustments and also some shifting and scaling.  So if you need the log of the sine, but with some continuity adjustments, you can use this!  (I guess)

***

### Private Methods

**Complex lanczos(Complex z)**

Computes the Lanczos approximation of the gamma function.  This is private because this only works if z's real part is positive.

**Complex stirlingApprox(Complex z)**

Computes the Stirling approximation of the log gamma function.  This is private because it only works if z's real part is sufficiently large.

**Complex digammaApprox(Complex z)**

Approximates the digamma function using the first derivative of the Stirling approximation.  This is private because it only works if the real part of z is sufficiently large.

**Complex polygammaApprox(int m, Complex z)**

Approximates the polygamma function using the (m+1)-th derivative of the Stirling approximation.  This is private because it only works if the real part of z is sufficiently large, and also can cause errors if m is less than 1.

**Complex polygammaReflector(int m, Complex z)**

This computes the m-th derivative of -πcot(πz).  While this probably couldn't hurt to use either, it's still private mostly because when I first wrote this, I didn't write good enough comments for it, and I'm not sure if it works when the input's real part is positive.

## Error Function and Related Functions:

Not yet added

## Exponential Integral and Related Functions:

Not yet added

## Elliptic Integral and Related Functions:

Not yet added

## Polylogarithms and Clausen Functions:

Not yet added

## Riemann Zeta and Related Functions:

Not yet added

## Bessel Functions:

Not yet created