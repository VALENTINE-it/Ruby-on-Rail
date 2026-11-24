## 1. What is a search algorithm?
A search algorithm is a set of instructions used by a computer to find a particular value in a collection of data.

For example:
numbers = [10, 20, 30, 40, 50]


If we want to find 30, a search algorithm helps us locate it.

Array indexes in Ruby start at 0.
# Values:  10  20  30  40  50
# Index:    0   1   2   3   4


The value 30 is at index 2.

There are four search algorithms covered in this lesson:
1. Linear Search
2. Binary Search
3. Interpolation Search
4. Ternary Search

## 2. Linear Search
Definition: Linear search, also known as sequential search, checks each element in a collection one by one until the target value is found or the collection ends.

It does not require sorted data.

Ruby implementation:
def linear_search(list, target)
  list.each_with_index do |element, index|
    return index if element == target
  end
end

numbers = [10, 20, 30, 40, 50]

puts linear_search(numbers, 30)


Output:
2


How it works:
1. Receives an array and a target value.
2. Loops through every element using each_with_index.
3. Compares each element with the target.
4. Returns the index if a match is found.
5. Returns nil if the target does not exist.
Important Ruby method:
each_with_index


Provides both the current element and its index.

Advantages:
- Easy to understand and implement.
- Works with sorted and unsorted arrays.
- Suitable for small collections.
Disadvantages:
- Can be slow for large collections.
- May need to check every element.
Time complexity: O(n)

## 3. Binary Search
Definition: Binary search is an efficient algorithm that finds an element by repeatedly dividing the search range into two halves.

Important requirement: The collection must be sorted.

Ruby implementation:
def binary_search(list, target)
  low = 0
  high = list.length - 1

  while low <= high
    mid = (low + high) / 2

    if list[mid] == target
      return mid
    elsif list[mid] < target
      low = mid + 1
    else
      high = mid - 1
    end
  end

  nil
end

numbers = [10, 20, 30, 40, 50, 60, 70]

puts binary_search(numbers, 50)


Output:
4

How it works:
1. Set low to the first index.
2. Set high to the last index.
3. Calculate the middle index.
4. Compare the middle element with the target.
5. If equal, return the index.
6. If the target is greater, search the right half.
7. If the target is smaller, search the left half.
8. Repeat until the target is found or the search range is empty.
## Advantages:
- Very efficient for large sorted collections.
- Eliminates half of the remaining search range with each comparison.
## Disadvantages:
- Requires sorted data.
- More complicated to implement than linear search.
Time complexity: O(log n)

## 4. Interpolation Search
Definition: Interpolation search is a searching algorithm that estimates the likely position of a target value using the values at the beginning and end of a sorted collection.

Unlike binary search, which always checks the middle, interpolation search estimates where the target is likely to be.

Ruby implementation:
def interpolation_search(list, target)
  low = 0
  high = list.length - 1

  while low <= high &&
        target >= list[low] &&
        target <= list[high]

    if list[low] == list[high]
      return low if list[low] == target
      return nil
    end

    pos = low + ((target - list[low]) * (high - low)) /
      (list[high] - list[low])

    if list[pos] == target
      return pos
    elsif list[pos] < target
      low = pos + 1
    else
      high = pos - 1
    end
  end

  nil
end

numbers = [10, 20, 30, 40, 50, 60, 70, 80, 90, 100]

puts interpolation_search(numbers, 90)


Output:
8


How it works:
1. Receives a sorted array and target value.
2. Identifies the lowest and highest indexes.
3. Estimates the target's likely position.
4. Compares the estimated position with the target.
5. Adjusts the search range.
6. Repeats until the target is found or the range is exhausted.
Important formula:
\[
pos = low + \frac{(target-list[low])(high-low)}
{list[high]-list[low]}
\]

## Advantages:
- Can be faster than binary search for uniformly distributed numeric data.
- Estimates where the target should be instead of always checking the middle.
## Disadvantages:
- Requires sorted data.
- Works best with relatively uniformly distributed values.
- Can perform poorly when values are unevenly distributed.
## Time complexity:
- Average: O(log log n), under suitable distribution assumptions.
- Worst case: O(n).

## 5. Ternary Search
Definition: Ternary search is a divide-and-conquer algorithm that divides a search range into three parts.

The version covered in this lesson is used to find the maximum or minimum of a unimodal function.

A unimodal function has one maximum point or one minimum point within the range being searched.

For example, imagine climbing a hill. You move upwards until you reach the highest point, then descend.

Ruby implementation:
def ternary_search(left, right, &block)
  while right - left > 2
    mid1 = left + (right - left) / 3
    mid2 = right - (right - left) / 3

    if block.call(mid1) < block.call(mid2)
      left = mid1
    else
      right = mid2
    end
  end

  (left..right).max_by { |x| block.call(x) }
end


Example:
f = ->(x) { -(x - 3) ** 2 + 5 }

result = ternary_search(0, 6, &f)

puts result
puts f.call(result)


Output:
3
5


The function reaches its maximum value of 5 at position 3.

Important Ruby concepts:
- &block: Allows a block to be passed into a method.
- block.call(value): Executes the block with a given value.
- ->: Creates a lambda in Ruby.
- max_by: Returns the element that produces the largest value from a given block.
## How it works:
1. Divide the search range into three sections using two middle positions.
2. Evaluate the function at both positions.
3. Compare the two results.
4. Eliminate the section that cannot contain the maximum.
5. Repeat until the remaining range is small.
6. Return the position with the maximum function value.
## Advantages:
- Useful for finding the maximum or minimum of a unimodal function.
- Uses a divide-and-conquer approach.
## Disadvantages:
- Requires a unimodal function for this optimization approach.
- Not a general replacement for searching for a value in an ordinary array.
Time complexity: O(log n), assuming the search interval is repeatedly reduced by a constant fraction.

## 6. Comparison of search algorithms
Algorithm	Requires sorted data?	Main approach	Time complexity
Linear Search	No	Checks one by one	O(n)
Binary Search	Yes	Divides into halves	O(log n)
Interpolation Search	Yes	Estimates position	O(log log n) average
Ternary Search	Unimodal function	Divides into thirds	O(log n)

## 7. Important Ruby methods and concepts
Ruby syntax	Purpose
each_with_index	Loops through elements with their indexes
length	Returns the number of elements
list[index]	Accesses an element at a particular index
while	Repeats code while a condition is true
return	Returns a value from a method
nil	Represents the absence of a value
block.call(value)	Executes a block with an argument
max_by	Finds the element producing the maximum result

## 8. Key things to remember
1. Linear search checks elements one by one.
2. Binary search repeatedly divides a sorted collection into halves.
3. Interpolation search estimates the target's likely position.
4. Ternary search can locate the maximum or minimum of a unimodal function.
5. Ruby arrays use zero-based indexing.
6. Binary and interpolation search require sorted data.
7. Always consider time complexity when choosing an algorithm.