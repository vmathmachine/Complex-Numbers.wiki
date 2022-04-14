Welcome to the Complex-Numbers wiki!

In this wiki, I provide explanations and documentation for how my complex number library works.

## Classes

There are 4 classes in this library.

Mafs (no article yet) extends java.lang.Object

[Complex](https://github.com/vmathmachine/Complex-Numbers/wiki/Complex-(class)) extends Mafs

[Cpx](https://github.com/vmathmachine/Complex-Numbers/wiki/Cpx-(class)) extends Mafs

[Cpx2](https://github.com/vmathmachine/Complex-Numbers/wiki/Cpx2-(class)) extends Cpx

Technically, there's also a fifth class: ComplexNumbers.  But, it's really just there so everything gets packaged together, it doesn't actually do anything.  Other than allow you to see the version number, I guess.  It should be noted this is the first library I've ever made, so I genuinely don't even know if that class needs to be there.  But...it's there.

## Lists of features

Each class has its own set of features:

[Mafs](https://github.com/vmathmachine/Complex-Numbers/wiki/List-of-Functions-and-Constants-in-%22Mafs%22) contains some math features (mostly just stuff for doubles) that help the complex numbers do what they need to.  It also contains some fundamental math constants.

[Complex](https://github.com/vmathmachine/Complex-Numbers/wiki/List-of-Functions-Implemented-in-%22Complex%22) contains the actual Complex Number object, as well as all built in functions, such as string conversion, copy constructors, set functions, and of course complex number math.

[Cpx](https://github.com/vmathmachine/Complex-Numbers/wiki/List-of-Functions-Implemented-in-%22Cpx%22) Contains a set of complex number functions which are best suited for implementation outside of the Complex class, such as sub(double, Complex).

Cpx2 contains a set of special functions (with complex inputs) such as the Gamma function.

## Implementation Details for Certain Math Functions

Some math functions, for one reason or another, warranted having their own article.  Either because they were so complicated, because there was so much useful information, or...some other reason.  Regardless, here are the links to those articles.

[sqrt](https://github.com/vmathmachine/Complex-Numbers/wiki/sqrt) (Square Root)

[inv](https://github.com/vmathmachine/Complex-Numbers/wiki/inv) (Reciprocal)

[Arithmetic Operations](https://github.com/vmathmachine/Complex-Numbers/wiki/Arithmetic-Operations) (Addition, Subtraction, Multiplication, and Division, and the way that they're implemented)

[Trig & Hyp Functions](https://github.com/vmathmachine/Complex-Numbers/wiki/Trig-&-Hyp-Functions)

[Inverse Trig & Hyp Functions](https://github.com/vmathmachine/Complex-Numbers/wiki/Inverse-Trig-&-Hyp-Functions)