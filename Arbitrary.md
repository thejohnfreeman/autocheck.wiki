Arbitrary is the name (borrowed from QuickCheck) of the concept for test case generators. A test case is a set of parameters for a property; we represent them with [`std::tuple`](http://en.cppreference.com/w/cpp/utility/tuple).

### Arbitrary

- `typedef result_type;` The type of the test case. Must be a [`std::tuple`](http://en.cppreference.com/w/cpp/utility/tuple).

- `bool operator() (value<result_type>& args);`
  The generating function. Carries a notion of failure. Returns `false` if no test case could be generated, e.g., because a limit has been reached. Otherwise, deposits a test case in `args` and returns `true`.

--------

### [`arbitrary`](https://github.com/thejohnfreeman/autocheck/blob/master/include/autocheck/arbitrary.hpp)

AutoCheck provides a standard model of Arbitrary:

```c++
template <typename... Gens>
class arbitrary;
```

- `arbitrary(const Gens&... gens);`
  Builds an `arbitrary` from component [[Generators | Generator]]: one for each value in a test case.

- `typedef result_type;`

- `bool operator() (value<result_type>& args);`
  In addition to modeling Arbitrary, handles the growth of test cases. The first test cases generated are small and grow gradually. See [[Generator]] for more detail.

- `arbitrary& only_if(bool pred(const Args&...));`
  Discards test cases that don't satisfy `pred`. Returns `*this` to allow chaining.

- `arbitrary& at_most(size_t discards);`
  Limits the number of test cases that can be discarded.

- `arbitrary& resize(size_t resizer(size_t));`
  Stores a function to transform the size passed to the component generators.