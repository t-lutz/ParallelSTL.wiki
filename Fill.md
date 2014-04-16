# std::fill, std::fill_n
###### Defined in header <experimental/algorithm>

```
#!c++

template<class ExecutionPolicy, class ForwardIterator, class T>
void fill(ExecutionPolicy &&exec,
          ForwardIterator first, ForwardIterator last, const T& value);
```

```
#!c++

template<class ExecutionPolicy, class OutputIterator, class Size, class T>
OutputIterator fill_n(ExecutionPolicy &&exec,
                      OutputIterator first, Size n, const T& value);
```

The first algorithm assigns value through all the iterators in the range [first,last). The
second value assigns value through all the iterators in the range [first,first + n) if n is positive,
otherwise it does nothing. The algorithm is parallelized as determined by exec.

## Parameters
|  |  | 
|||-
| **exec** | the Execution Policy 
| **first**, **last** | the range for which the value is set
| **n** | the number of elements to set
| **value** | the value to set to the range

## Return value
fill_n returns first + n for non-negative values of n and first for negative values.

## Complexity
O(last - first) or O(n).

## Example

###Example of `std::fill`:
```
#!c++

#include <experimental/algorithm>
#include <vector>
#include <iostream>
 
int main()
{
    std::vector<int> v1(10);
 
    std::fill(std::execution_policy::par, v1.begin(), v1.end(), -1);
 
    for (auto elem : v1)
        std::cout << elem << " ";
    std::cout << "\n";
}
```

Output:
```
-1 -1 -1 -1 -1 -1 -1 -1 -1 -1
```

### Example of `std::fill_n`:

```
#!c++

#include <parallel>
#include <vector>
#include <iostream>

int main()
{
    std::vector<int> v1(10);

    // fill first half with -1
    auto cursor = std::fill_n(std::experimental::parallel::seq, v1.begin(), 5, -1);

    // fill second half with 10
    std::fill_n(std::execution_policy::par, cursor, 5, 10);

    for (auto elem : v1)
        std::cout << elem << " ";
    std::cout << "\n";
}
```

Output:
```
-1 -1 -1 -1 -1 10 10 10 10 10
```