The following are possible additions for the next update.  Not all entries are guaranteed, and the list is not exhaustive.

## In Mafs:

**double sq(double)**

So you can more easily square doubles.

**double cub(double)**

So you can more easily cube doubles.

## In Complex:

**Complex[] fsincos()**

Computes the sine and cosine simultaneously.  This might be added because both cos and sin require computing sin(re), cos(re), sinh(im), and cosh(im).  If you compute the cosine and sine of a complex number, you compute each of those values twice.  So why not create a function that computes those values once, then uses them to compute the complex cosine and sine simultaneously?

## In Cpx2:

The main additions to Cpx2 will be for functions related to the error function.  To make a long story short: They're helpful functions for certain calculus problems.  I was originally going to add some stuff about how stupid the definitions are of the error functions and all the illogical steps made in their conception, but I'm just going to save that for the article on the functions themselves, when this update is released.  To avoid confusion, I'm going to lie and pretend that the erf function is the integral of e^-x², instead of 2/√(π)\*e^-x².

**Complex erf(Complex z)**

Computes what's known as the error function.  This function was originally conceptualized to compute the area under the bell curve.  The bell curve (μ=0, σ=1) can be plotted out by y = e^(-x²/2)/√(2π).  In order to find the area under the curve, we simply take the integral of that function.  The error function can be used for this purpose, as it computes the integral of e^-x² dx, evaluated from 0 to z.  If we scale the input by 1/√(2), and scale the output by 1/√(π), we get the area under the bell curve.  It's called the error function because calculating that area calculates the chance that there isn't an error; the chance of being within that range.

And guess what?  Integrals still work for complex numbers, so this function works for complex numbers as well!  To see why this can be useful, read the entries below.

**Complex erfi(Complex z)**

Computes what's known as the imaginary error function.  This function is to the error function what sinh is to sin, or what tanh is to tan.  It's essentially just erf(z\*i)/i.  Just as the erf function computes the integral of e^-x², the erfi function computes the integral of e^+x².  How is this useful?

...

I don't really know.  It doesn't really have any specific applications, like with the error function, it's more or less just an integral that happens to come up every once in a while, and can't be computed using elementary functions.  So it's good to have around, at least.

**Complex fresnelC(Complex z)**

**Complex fresnelS(Complex z)**

Computes what are known as the Fresnel integrals.  Technically, the notations for these functions are C(z) and S(z), but that notation is a bit ambiguous, so we're putting frensel before it.  Fresnel C computes the integral of cos(x²), while Fresnel S computes the integral of sin(x²).  Due to Euler's identity, these are equivalent to the integrals of (e^(x²i)+e^(-x²i))/2 and (e^(x²i)-e^(-x²i))/(2i).  As such, these can be computed using the error function, with inputs proportional to √(i) and √(-i).  These integrals are useful, as plotting the parametric x(t)=C(t), y(t)=S(t) plots out what's known as the Euler spiral.  Which, apart from just being pretty to look at, is also the theoretical path of motion for a car that's moving forward while turning at a constant angular acceleration (not to be confused with a circle, the path of a car turning at a constant angular velocity).

**Complex erfc(Complex z)**

What's known as the complementary error function.  While the error function yields the area between 0 and z under the bell curve, the complementary error function yields the area between z and ∞.  This exists primarily because it allows you to compute the error function more precisely for values far from 0.

**Complex invErf(Complex z)**

**Complex invErfi(Complex z)**

**Complex invErfc(Complex z)**

The inverse of the error function (as well as the imaginary and complementary counterparts).  The inverse error function tends to be handy in probability theory, as it tells you how many standard deviations away from the mean you need to travel before you achieve a certain level of certainty.  The inverse complementary error function is also useful, as it allows you to more precisely describe the probability of being outside a certain range.  The inverse imaginary error function isn't useful in probability theory, but is there anyway because it can be easily calculated using the inverse error function.  I can't make inverse Fresnel integrals, though, since those are linear combinations of error functions, and would need their own dedicated functions.  I might end up having to make multiple versions of the inverse error function, since it's a multivalued function over the complex plane, so you would need to evaluate it along certain branches.

**Other error-related functions**

The erfcx is the erfc times e^x².  It exists to avoid arithmetic underflow for sufficiently large inputs.

There are two Dawson functions.  One that's the error function times e^x², the other that's the imaginary error function times e^-x².

The cumulative distribution function, denoted Φ(x), computes the area under the normal bell curve from -∞ to x, without any stretching, scaling, or translating.

The Faddeeva function is equal to erfcx(-ix).  The output is complex valued for most real inputs.  I don't know what this function is used for, but it's here anyway.