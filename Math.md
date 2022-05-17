This package contains a set of useful math-related tools. 

# Fraction
`ratl::fraction<T>` wraps a fraction with numerator and denominator of type `T`, that defaults to int. 

The fraction provides access to every arithmetic and comparison operator and guarantees to be simplified after every operation.

Fraction provides 3 constructors: 
```cpp
fraction(); //is 0/1
fraction(1,2); //is 1/2
fraction(3); //is 3/1
```
Constructors automatically simplify the fraction too: `fraction(4,2)` is simplified to 2/1.

Finally, a fraction can be transparently converted to an std::string representing it: `static_cast<std::string>(fraction(1,2))` is `"1/2"`.