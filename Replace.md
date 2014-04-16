# std::replace, std::replace_copy
###### Defined in header <experimental/algorithm>

```
#!c++

template<class ExecutionPolicy, class ForwardIterator, class T>
void replace(ExecutionPolicy &&exec, ForwardIterator first, ForwardIterator last,
             const T& old_value, const T& new_value);
```

```
#!c++

template<class ExecutionPolicy, class ForwardIterator, class Predicate, class T>
void replace_if(ExecutionPolicy &&exec, ForwardIterator first, ForwardIterator last,
                Predicate pred, const T& new_value);
```
Replaces all elements satisfying specific criteria with new_value in the range [first, last). The first version replaces the elements that are equal to old_value, the second version replaces elements for which predicate p returns true.

***

```
#!c++

template<class ExecutionPolicy, class InputIterator, class OutputIterator, class T>
OutputIterator replace_copy(ExecutionPolicy &&exec, ForwardIterator first, ForwardIterator last,
                            OutputIterator result, const T& old_value, const T& new_value);
```

```
#!c++

template<class ExecutionPolicy, class InputIterator, class OutputIterator, class Predicate, class T>
OutputIterator replace_copy_if(ExecutionPolicy &&exec, InputIterator first, InputIterator last,
                               OutputIterator result, Predicate pred, const T& new_value);
```

Copies the all elements from the range [first, last) to another range beginning at d_first replacing all elements satisfying specific criteria with new_value. The first version replaces the elements that are equal to old_value, the second version replaces elements for which predicate p returns true. The source and destination ranges cannot overlap.

## Parameters
|  |  | 
|||-
| **exec** | the Execution Policy 
| **first**, **last** | the range of elements to generate
| **result** | the beginning of the destination range
| **old_value** | the value to replace
| **pred** | the unary predicate which returns ​true if the element value should be replaced. 
| **new_value** | the value to use as replacement. 

## Return value
`replace_copy` and `replace_copy_if` return an iterator to the element past the last element copied.

## Complexity
O(last - first).

## Example
### Example of `std::replace`
```
#!c++

#include <experimental/algorithm>
#include <array>
#include <iostream>
#include <functional>

int main()
{
    std::array<int, 10> s{5, 7, 4, 2, 8, 6, 1, 9, 0, 3};

    // replace all 8s by 88
    std::replace(std::experimental::parallel::par, s.begin(), s.end(), 8, 88);

    for (int a : s)
        std::cout << a << " ";
    std::cout << '\n';
}
```

Output:
```
v: 5 7 4 2 88 6 1 9 0 3
```

### Example of `std::replace_if`
```
#!c++

#include <parallel>
#include <array>
#include <iostream>
#include <functional>

int main()
{
    std::array<int, 10> s{5, 7, 4, 2, 8, 6, 1, 9, 0, 3};

    // replace all the elements < 5 by 55
    std::replace_if(std::execution_policy::par, 
                    s.begin(), s.end(),
                    [](const int &i){ return i < 5;}, 55);

    for (int a : s)
        std::cout << a << " ";
    std::cout << '\n';
}
```

Output:
```
v: 5 7 55 55 8 6 55 9 55 55
```