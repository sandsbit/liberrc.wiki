# liberrc documentation
## Getting started
Download the latest library version from our [GitHub](https://github.com/Nekit10/liberrc/releases). This documentation is relevant for library v1.0-beta. This library is basically one header file, which contains the main ErrorValue class and math functions.
## ErrorValue class
ErrorValue is a template class with two parameters. The first parameter defines the type of value and the second defines the type of error. The first type may be any [arithmetic type](https://en.cppreference.com/w/c/language/arithmetic_types) except bool and the second may be any floating-point type (float, double or long double). The default value for both parameters is long double.
ErrorValue contains two main fields: value and error, you can also access them via subscript operator (use [0] for value and [1] for error), but changing fields via this operator is not supported at the moment.
### Working with ErrorValue
To create an instance of the class, you can use a default constructor, which will set value and error to 0, or you can use constructor with two arguments - error and value respectively:
```C++
ErrorValue a = ErrorValue(12.0, 0.13); // ErrorValue<double, double> instance will be created
ErrorValue b = ErrorValue(12, 0.13); // ErrorValue<int, double> instance will be created
ErrorValue c = ErrorValue(12.0l, 0.13;); // ErrorValue<long double, long double> instance will be created
ErrorValue<> d = ErrorValue<>(12, 0.13); // ErrorValue<long double, long double> instance will be created
ErrorValue<> f = ErrorValue(12, 0.13); // Compilation error: no viable conversion from 'ErrorValue<double, double>' to 'ErrorValue<(default) long double, (default) long double>'
```
You can use ErrorValue just like any other number variable, all standart arithmetic operators are overloaded for this class. They will calculate value and error automatically. Printing ErrorValue via std::cout is supported too.
```C++
ErrorValue a(12.0, 0.13), b(-4.0, 0.16);
ErrorValue c = a + b;
std::cout << c << std::endl; // 8.00000 ± 0.20616
```
Overloaded operators:
* Assigment operator "=" — for ErrorValue and number
* Compaund assigment operators +=, -=, *=, /= — for ErrorValue and number
* Arithmetic operators +, -, *, / — for ErrorValue and number
* Unary + and -
* Increment and decrement - ++ and -- (prefix and postfix)
* Subscript operator
* static_cast conversion operator — for type of value
### Default number error
By default, error of any number in some operators (=, +=, -=, *=, /=, +, -, *, /) is considered as zero. If you want the standard error of a number during operations with an instance of the ```ErrorValue a``` class to be considered as a half of the discharge unit of the last significant digit of the number, this must be specified by calling the following class method: 
```C++
a.setDefaultErrorCalculationMethod(ErrorValue<>::DEF_ERROR_HALF);
```
Also you can set your own function to calculate default number error, to do this just call this function using ```ErrorValue<>::DEF_ERROR_FUNC``` as a code. Pass pointer to you function as a second argument. For example:
```C++
ErrorValue<long double, double> a;
a.setDefaultErrorCalculationMethod(ErrorValue<>::DEF_ERROR_FUNC, [](long double x) -> double {
    return x * 0.1;
});
```
### Other class methods
* ```void ErrorValue<T, E>::set(T value_, E error_)```

Sets value and error:
```c++
ErrorValue<double, double> a;
a.set(0.8, 0.4);
std::cout << a << std::endl;  // 0.80000 ± 0.40000
``` 
* ```int ErrorValue<T, E>::getDefaultErrorCalculationMethod()```

Returns selected deault error calculation method code (DEF_ERROR_ZERO, DEF_ERROR_HALF or DEF_ERROR_FUNC)
* ```std::function<E(T)> getDefaultErrorCalcFunction()```

Returns function which is used to calculate default number error if default number error calculation method code is DEF_ERROR_FUNC. If not, nullptr will be returned.
*  ```E max()```, ```E min()```

Retrurns maximum and minimal possible value of ErrorValue:
```C++
ErrorValue<double, double> a(12.0, 0.83);
std::cout << "min: " << a.min() << std::endl;  // min: 11.17
std::cout << "max: " << a.max() << std::endl;  // max: 12.83
```
## Math functions for ErrorValue
"errc.h" also contains overloaded math functions from ```<cmath>``` header. Most of them accept and return instance of ErrorValue with value and error calculated. You can get more info about this in the [library specification](https://github.com/Nekit10/liberrc/wiki/LIbrary-specification).
Overloaded functions:
* Trigonometric functions: sin, cos, tan, asin, acos, atan
* Hyperbolic trigonometric functions: sinh, cosh, tanh, asinh, acosh, atanh
* Error functions: erf and erfc
* Exponential and logarithmic functions: exp, exp2, log, log2, log10, expm1, log1p, logn
* Power functions: pow, sqrt, cbrt, hypot
* Absolute value of (abs)
* Multiply and add (fma)
## C++ standard and compilation
Library fully supports C++17 and uses its main features, so gcc 8.0 or clang 10.0 and earlier is needed to compile the project using it. Using C++2a's ```[[unlikely]]``` atribute and ```[[nodiscard]]``` atribute before class constructors may cause warnings while compiling with C++17, ignore them.

The library includes code written in C++2a and using concepts, but none of the compilers supports them at the moment. This code hasn't been tested and by default is not included while compiling. You can include this code by adding ```-D LIBERRC_CPP2A_SUPPORT``` to compiler arguments.

Math functions code including can be turned off by adding ```-D LIBERRC_NOT_ADD_ERRMATH``` to compiler arguments.
## Additional links
* Any questions? See [library specification](https://github.com/Nekit10/liberrc/wiki/LIbrary-specification)
* Any ideas or proposals? Tell us them [here](https://github.com/Nekit10/liberrc/issues/new?assignees=Nekit10&labels=enhancement&template=feature_request.md&title=)
* Found any bugs? Report them [here](https://github.com/Nekit10/liberrc/issues/new?assignees=Nekit10&labels=bug&template=bug_report.md&title=)
* A security problem? Report it [here](https://github.com/Nekit10/liberrc/security/advisories/new)
* [Library releases](https://github.com/Nekit10/liberrc/graphs/contributors)
* [Licence](https://github.com/Nekit10/liberrc/blob/master/LICENSE)