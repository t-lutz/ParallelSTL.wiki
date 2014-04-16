# std::count
###### Defined in header <experimental/algorithm>

```
#!c++

template<class ExecutionPolicy,
class InputIterator, class EqualityComparable> 
typename iterator_traits<InputIterator>::difference_type
     count(ExecutionPolicy &&exec, InputIterator first, InputIterator last, const EqualityComparable &value);
```

```
#!c++

template<class ExecutionPolicy,
class InputIterator, class Predicate>
typename iterator_traits<InputIterator>::difference_type
     count_if(ExecutionPolicy &&exec, InputIterator first, InputIterator last, Predicate pred);
```

Returns the number of elements in the range [first, last) satisfying specific criteria. The first version counts the elements that are equal to value, the second version counts elements for which predicate p returns true.

## Parameters
|  |  | 
|||-
| **exec** | the Execution Policy 
| **first**, **last** | the range to examine
| **value** | the value to search for
| **pref** | unary predicate which returns ​true for the required elements. 

## Return value
Number of elements satisfying the condition.

## Complexity
Exactly last - first comparisons / applications of the predicate

## Example
```
#!c++

#include <experimental/algorithm>
#include <iostream>
#include <vector>
 
int main()
{
    std::vector<int> v{ 1, 2, 3, 4, 4, 3, 7, 8, 9, 10 };
 
    int target1 = 3, target2 = 5;
    int num_items1 = std::count(std::experimental::parallel::par, v.begin(), v.end(), target1);
    int num_items2 = std::count(std::experimental::parallel::par, v.begin(), v.end(), target2);
 
    std::cout << "number: " << target1 << " count: " << num_items1 << '\n';
    std::cout << "number: " << target2 << " count: " << num_items2 << '\n';
}
```

Output:
```
number: 3 count: 2
number: 5 count: 0
```