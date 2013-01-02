A Generator produces an infinite stream of values. Generators carry a notion of *size*: they can generate "large" or "small" values.

Whereas an Arbitrary generates a test case but can fail, a Generator generates a single value and never fails. `[[arbitrary]]` uses Generators to generate each value in a test case.

## Generator

```c++
concept Generator {
  typedef ... result_type;
  result_type operator() (size_t size);
};
```

- `typedef ... result_type;` The type generated.
- `result_type operator() (size_t size);` The generating function. With a default argument for `size`, types modeling AutoCheck's Generator are very close to modeling standard generators.

## [`generator`](https://github.com/thejohnfreeman/autocheck/blob/master/include/autocheck/generator.hpp)

AutoCheck provides a standard model for Generator:

```c++
template <typename T>
class generator {
  public:
    typedef T result_type;
    result_type operator() (size_t size);
};
```

`generator` has a number of specialization for various types, each providing some rich behavior specific to the type:

- `bool` -- Generates `true` and `false` with equal probability.
- `char`, `signed char`, or `unsigned char` -- Generates characters. "Small" characters are alphanumeric. Once `size` exceeds the number of alphanumeric characters, printable characters will be generated. After `size` outgrows that set, it will generate any character that fits in the type.
- `unsigned short/int/long/long long` -- Generates unsigned integers. "Small" integers have an absolute value less than `size`.
- `signed short/int/long/long long` -- Like unsigned integers, but signed.
- `std::vector` -- Generates lists. The length of the list and the size of elements within are both determined by `size`.
- `std::basic_string` -- Like `std::vector`, but with character elements.


## [Combinators](https://github.com/thejohnfreeman/autocheck/blob/master/include/autocheck/generator_combinators.hpp)