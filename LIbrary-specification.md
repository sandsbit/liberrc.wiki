# Library specification
## ErrorValue Class
### Constructors
* Default constructor class
```C++
[[nodiscard]] ErrorValue<T, E>ErrorValue();
```
Sets both value and error to 0.
* Copy constructor
```C++
[[nodiscard]] ErrorValue<T, E>ErrorValue(const ErrorValue &ev);
```
* Constructor №3
```C++
[nodiscard]] ErrorValue<T, E>ErrorValue(T value_, E error_);
```
Sets value and error.
### Operators
| operator       | return type        | argument type                     | error calculation      | comments        |
|----------------|--------------------|-----------------------------------|------------------------|-----------------|
| =              | ErrorValue&        | const ErrorValue &                | ev.error               |                 |
| =              | ErrorValue&        | T                                 | defaultNumberError()   |                 |
| +=             | ErrorValue&        | const ErrorValue &                | sqrt(dx^2, dy^2)     |                 |
| +=             | ErrorValue&        | T                                 | sqrt(dx^2, dy^2)     |                 |
| -=             | ErrorValue&        | const ErrorValue &                | sqrt(dx^2, dy^2)     |                 |
| -=             | ErrorValue&        | T                                 | sqrt(dx^2, dy^2)     |                 |
| *=             | ErrorValue&        | const ErrorValue &                | sqrt(ex^2, ey^2)*v     |                 |
| *=             | ErrorValue&        | T                                 | sqrt(ex^2, ey^2)*v   |                 |
| /=             | ErrorValue&        | const ErrorValue &                | sqrt(ex^2, ey^2)*v   |                 |
| /=             | ErrorValue&        | T                                 | sqrt(ex^2, ey^2)*v   |                 |
| +              | ErrorValue         | const ErrorValue &                | sqrt(dx^2, dy^2)     |                 |
| +              | ErrorValue         | T                                 | sqrt(dx^2, dy^2)     |                 |
| -              | ErrorValue         | const ErrorValue &                | sqrt(dx^2, dy^2)     |                 |
| -              | ErrorValue         | T                                 | sqrt(dx^2, dy^2)     |                 |
| *              | ErrorValue         | const ErrorValue &                | sqrt(ex^2, ey^2)*v   |                 |
| *              | ErrorValue         | T                                 | sqrt(ex^2, ey^2)*v   |                 |
| /              | ErrorValue         | const ErrorValue &                | sqrt(ex^2, ey^2)*v   |                 |
| /              | ErrorValue         | T                                 | sqrt(ex^2, ey^2)*v   |                 |
| +              | ErrorValue         |                                   | does not change        | unary operator  |
| -              | ErrorValue         |                                   | does not change        | unary operator  |
| ++             | ErrorValue&        |                                   | does not change        | prefix          |
| --             | ErrorValue         |                                   | does not change        | postfix         |
| ++             | ErrorValue&        |                                   | does not change        | prefix          |
| --             | ErrorValue         |                                   | does not change        | postfix         |
| <=>            | std::weak_ordering | const ErrorValue,&                | not taken into account | C++2a only      |
| <              | bool               | const ErrorValue,&                | not taken into account |                 |
| <=             | bool               | const ErrorValue,&                | not taken into account |                 |
| ==             | bool               | const ErrorValue,&                | not taken into account |                 |
| !=             | bool               | const ErrorValue,&                | not taken into account |                 |
| >=             | bool               | const ErrorValue,&                | not taken into account |                 |
| >              | bool               | const ErrorValue,&                | not taken into account |                 |
| static_cast<T> | T                  |                                   | not taken into account |                 |
| []             | E                  | int                               | -                      |                 |
| <<             | std::ostream&      | std::ostream&, const ErrorValue & | -                      | defined outside |
### Methods
* ```void ErrorValue<T, E>::set(T value_, E error_)```

Sets value and error
* ```void ErrorValue<T< E>::setDefaultErrorCalculationMethod(int code, std::function<E(T)> fun = nullptr)```

Sets default number error calculation method code or function
* ```[[nodiscard]] E ErrorValue<T, E>::min() const```

Returns minimal value of ErrorValue (value - error)
* ```[[nodiscard]] E ErrorValue<T, E>::max() const;```

Returns maximal value of ErrorValue (value + error)
* ```[[nodiscard]] int getDefaultErrorCalculationMethod() const```

Returns code of default number error calculation method
* ```[[nodiscard]] std::function<E(T)> getDefaultErrorCalcFunction() const```

Returns default number error calculation method if numberDefaultErrorCode is DEF_ERROR_FUNC or nullptr if not. 
## Math functions
| Function |          Return type          |                                                  Arguments | Info                                 | Error calculation                          | Comments                       |
|----------|:-----------------------------:|-----------------------------------------------------------:|--------------------------------------|--------------------------------------------|--------------------------------|
| sin      |       auto (ErrorValue)       |                                         const ErrorValue & | Compute sine                         | abs(f'(x))*dx                              |                                |
| cos      |       auto (ErrorValue)       |                                         const ErrorValue & | Compute cosine                       | abs(f'(x))*dx                              |                                |
| tan      |       auto (ErrorValue)       |                                         const ErrorValue & | Compute tangent                      | abs(f'(x))*dx                              |                                |
| asin     | auto (ErrorValue)             | const ErrorValue &                                         | Compute arcsine                      | abs(f'(x))*dx                              |                                |
| acos     | auto (ErrorValue)             | const ErrorValue &                                         | Compute arccosine                    | abs(f'(x))*dx                              |                                |
| atan     | auto (ErrorValue)             | const ErrorValue &                                         | Compute arctangent                   | abs(f'(x))*dx                              |                                |
| sinh     | auto (ErrorValue)             | const ErrorValue &                                         | Compute hyperbolic sine              | abs(f'(x))*dx                              |                                |
| cosh     | auto (ErrorValue)             | const ErrorValue &                                         | Compute hyperbolic cosine            | abs(f'(x))*dx                              |                                |
| tanh     | auto (ErrorValue)             | const ErrorValue &                                         | Compute hyperbolic tangent           | abs(f'(x))*dx                              |                                |
| asinh    | auto (ErrorValue)             | const ErrorValue &                                         | Compute area hyperbolic sine         | abs(f'(x))*dx                              |                                |
| acosh    | auto (ErrorValue)             | const ErrorValue &                                         | Compute area hyperbolic cosine       | abs(f'(x))*dx                              |                                |
| atanh    | auto (ErrorValue)             | const ErrorValue &                                         | Compute area hyperbolic tangent      | abs(f'(x))*dx                              |                                |
| atan2    | auto (ErrorValue)             | const ErrorValue &, const ErrorValue &                     | Compute tangent of x/y               | abs(f'(x/y))*d(x/y)                        |                                |
| erf      | auto (ErrorValue)             | const ErrorValue &                                         | Compute error function               | abs(f'(x))*dx                              |                                |
| erfc     | auto (ErrorValue)             | const ErrorValue &                                         | Compute complementary error function | abs(f'(x))*dx                              |                                |
| exp      | auto (ErrorValue)             | const ErrorValue &                                         | Compute exponential function         | abs(f'(x))*dx                              |                                |
| exp2     | auto (ErrorValue)             | const ErrorValue &                                         | Compute binary exponential function  | abs(f'(x))*dx                              |                                |
| log      | auto (ErrorValue)             | const ErrorValue &                                         | Compute natural logarithm            | abs(f'(x))*dx                              |                                |
| log10    | auto (ErrorValue)             | const ErrorValue &                                         | Compute common logarithm             | abs(f'(x))*dx                              |                                |
| log2     | auto (ErrorValue)             | const ErrorValue &                                         | Compute binary logarithm             | abs(f'(x))*dx                              |                                |
| expm1    | auto (ErrorValue)             | const ErrorValue &                                         | Compute exponential minus one        | abs(f'(x))*dx                              |                                |
| log1p    | auto (ErrorValue)             | const ErrorValue &                                         | Compute logarithm plus one           | abs(f'(x))*dx                              |                                |
| logn     | const ErrorValue<T, E> &      | const ErrorValue &, const ErrorValue &                     | Compute logarithm of x to the base n | sqrt((df/dx)^2 + (df/dn)^2)*dx             | (T - float/double/long double) |
| logn     | const ErrorValue<double, E> & | const ErrorValue &, const ErrorValue &                     | Compute logarithm of x to the base n | sqrt((df/dx)^2 + (df/dn)^2)*dx             |                                |
| pow      | auto (ErrorValue)             | const ErrorValue &, const ErrorValue &                     | Raise to power                       | sqrt((df/dx)^2 + (df/dy)^2)*dx             |                                |
| pow      | auto (ErrorValue)             | const ErrorValue &, T n                                    | Raise to power                       | abs(f'(x))*dx                              |                                |
| sqrt     | auto (ErrorValue)             | const ErrorValue &                                         | Compute square root                  | abs(f'(x))*dx                              |                                |
| cbrt     | auto (ErrorValue)             | const ErrorValue &                                         | Compute cubic root                   | abs(f'(x))*dx                              |                                |
| hypot    | auto (ErrorValue)             | const ErrorValue &, const ErrorValue &                     | Compute hypotenuse                   | sqrt((df/dx)^2 + (df/dy)^2)*dx             |                                |
| abs      | auto (ErrorValue)             | const ErrorValue &                                         | Compute absolute value               | abs(f'(x))*dx                              |                                |
| fma      | auto (ErrorValue)             | const ErrorValue &, const ErrorValue &, const ErrorValue & | Multiply-add                         | sqrt((df/dx)^2 + (df/dy)^2 + (df/dz)^2)*dx |                                |