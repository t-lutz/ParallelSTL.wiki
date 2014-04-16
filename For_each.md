# std::for_each
###### Defined in header <experimental/algorithm>

```
#!c++

template<class ExecutionPolicy, class InputIterator, class Function>
Function for_each(ExecutionPolicy &&exec, InputIterator first, InputIterator last, Function f);
```
Applies the given function object f to the result of dereferencing every iterator in the range [first, last), in an unspecified order.

If InputIt is a mutable iterator, f may modify the elements of the range through the dereferenced iterator. If f returns a result, the result is ignored.

## Parameters
|  |  | 
|||-
| **exec** | the Execution Policy 
| **first**, **last** | the range to apply the function to
| **f** | the unary function object to be applied

## Return value
```
#!c++

std::move(f)
```

## Complexity
Applies f exactly n times.

## Example
```
#!c++

#include <vector>
#include <experimental/algorithm>
#include <iostream>

int main(){
  std::vector<int> test{1,2,3,4,5,6,7,8,9,10,11,12};
  
  std::cout << "before: ";
  for(auto i : test)
    std::cout << i << " ";
  std::cout << std::endl;

  std::for_each(std::experimental::parallel::par,  // policy
                std::begin(test), std::end(test),  // range
                [](int &i){i *= 2;});              // functor

  std::cout << "after: ";
  for(auto i : test)
    std::cerr << i << " ";
  std::cout << std::endl;
}
```

Output:
```
before: 1 2 3 4 5 6 7 8 9 10 11 12 
after: 2 4 6 8 10 12 14 16 18 20 22 24 
```