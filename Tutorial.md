This tutorial mimics the one for [QuickCheck++](http://software.legiasoft.com/quickcheck/).

The examples here can be found in [the tutorial directory](http://github.com/thejohnfreeman/autocheck/tree/master/tutorial).


## Using AutoCheck

AutoCheck was written for C++11 and leverages several new features and standard libraries. Be sure you compile with C++11 enabled (in both the language and the standard library).

```c++
#include <autocheck/autocheck.hpp>
namespace ac = autocheck;
```


## Defining Properties

A property is simply a callable object returning a `bool` from its arguments. It can be a function:

```c++
template <typename Container>
bool prop_reverse_f(const Container& xs) {
  Container ys(xs);
  std::reverse(ys.begin(), ys.end());
  std::reverse(ys.begin(), ys.end());
  return xs == ys;
}
```

... or a function object:

```c++
struct prop_reverse_t {
  template <typename Container>
  bool operator() (const Container& xs) const {
    return prop_reverse_f(xs);
  }
};
```

... or even a closure built from a lambda expression.

Properties can take arguments by `const` or non-`const` reference. Function objects can have `const` or non-`const` function-call operators.


## Verifying Properties

To verify a property, pass it to `autocheck::check`. At minimum, a few things must be specified:

- The parameter types of the property.
- The property.

```c++
ac::check<std::vector<int>>(prop_reverse_t());
```

### WARNING

Because of internal compiler errors with the latest version of Clang (03JAN2012), I've had to explicitly pass the next two parameters:

- The number of tests to perform.
- The test case generator, a model of the [[Arbitrary]] concept.

```c++
ac::check<std::vector<int>>(prop_reverse_t(), 100, ac::make_arbitrary<std::vector<int>>());
```

The rest of the examples will pretend that these arguments can be defaulted.

-----------

`check` will randomly generate test cases, starting small and growing larger, until either the desired number of tests pass or one fails.

```
OK, passed 100 tests.
```

In case of failure, AutoCheck will display the counterexample:

```c++
struct bad_prop_reverse_t {
  template <typename Container>
  bool operator() (const Container& xs) const {
    Container ys(xs);
    std::reverse(ys.begin(), ys.end());
    return xs == ys;
  }
};

ac::check<std::vector<int>>(bad_prop_reverse_t());
```

```
Falsifiable, after 5 tests:
([1, -1])
```


## Specifying a Precondition

Consider a function for inserting an element into a sorted vector:

```c++
template <typename T>
void insert_sorted(const T& x, std::vector<T>& xs);
```

We can specify a property testing that the vector remains sorted after:

```c++
struct prop_insert_sorted_t {
  template <typename T>
  bool operator() (const T& x, std::vector<T>& xs) {
    insert_sorted(x, xs);
    return std::is_sorted(xs.begin(), xs.end());
  }
};  
```

However, verifying this property will fail eventually:

```
Falsifiable, after 7 tests:
(0, [3, 2, -2])
```

The problem is that `insert_sorted` assumes its input is sorted, but the generator gives it random unsorted vectors. We can build an [[Arbitrary]] with a *premise* that will filter out inputs:

```c++
auto arb = ac::make_arbitrary<int, std::vector<int>>();
arb.only_if(
    [] (int, const std::vector& xs) {
      return std::is_sorted(xs.begin(), xs.end());
    });
```

This still won't be quite satisfactory:

```
Arguments exhausted after 12 tests.
```

The output means all the tests passed, but we didn't hit our goal (100 tests passed) before hitting a threshold (500 tests discarded, by default). We can increase the threshold to accomodate:

```c++
arb.at_most(2000);
```

```
Arguments exhausted after 15 tests.
```

This isn't helping much. What we really need is preprocessing.


## Preprocessing

We can set a function to modify the randomly generated test case before it gets passed to the property:

```c++
arb.prep(
    [] (int, std::vector<int>& xs) {
      std::sort(xs.begin(), xs.end());
    });
```

```
OK, passed 100 tests.
```

## Custom Generators

As an alternative to preprocessing, we can define custom generators. They have the benefit of being more reusable, but they require a bit more code.

A [[Generator]] produces an infinite sequence of values. The minimal interface is very simple:

```c++
concept Generator {
  typedef ... result_type;
  result_type operator() (size_t size);
};
```

We can easily write a custom generator for sorted vectors:

```c++
template <typename T>
struct ordered_list_gen {
  ac::generator<std::vector<T>> source;

  typedef std::vector<T> result_type;

  std::vector<T> operator() (size_t size) {
    result_type xs(source(size));
    std::sort(xs.begin(), xs.end());
    return std::move(xs);
  }
};
```

```c++
ac::check<int, std::vector<int>>(prop_insert_sorted_t(), 100,
    ac::make_arbitrary(ac::generator<int>(), ordered_list_gen<int>()));
```

```
OK, passed 100 tests.
```

AutoCheck actually provides a standard generator for sorted vectors:

```
ac::check<int, std::vector<int>>(prop_insert_sorted_t(), 100,
    ac::make_arbitrary(ac::generator<int>(), ac::ordered_list<int>()));
```

AutoCheck also provides a few [[combinators | Generator]] to make it easier to build custom generators.


## Inspecting Test Case Distribution

When dealing with random test cases, we need to make sure we're hitting all the interesting cases. We can classify different test cases and have the distribution printed if they all pass.

Classification is performed by a `[[classifier]]`:

```c++
ac::classifier<int, std::vector<int>> cls;
```

To begin, we can check whether a test case makes the property *trivial*. For sorted insertion, that occurs when the vector is empty:

```c++
cls.trivial(
    [] (int, const std::vector<int>& xs) {
      return xs.empty();
    });
```

```text
OK, passed 100 tests (2% trivial).
```

We can *tag* test cases too. The combination of tags on a test case form a *category*, and each category will be reported after the tests pass. The easiest way to tag a test case is to *collect* a value (that has an output stream operator):

```c++
cls.collect([] (int x, const std::vector<int>& xs) { return xs.size(); });
```

```text
OK, passed 100 tests (2% trivial).
2% 0.
2% 1.
2% 10.
...
```

We can add tags for test cases that fit certain conditions:

```c++
cls.classify(
    [] (int x, const std::vector<int>& xs) {
       return xs.empty() || (x < xs.front());
    }, "at-head");        
cls.classify(
    [] (int x, const std::vector<int>& xs) {
      return xs.empty() || (xs.back() < x);
    }, "at-tail");         
```

```text
OK, passed 100 tests (2% trivial).
2% 0, at-head, at-tail.
2% 10.
2% 12.
...
```

