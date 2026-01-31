# Introduction
In this page, I will enumerate the exercises that I solved in Leetcode. Most problems here are written in Python, but it may include other languages such as SQL.

The coding problems will be categorized into three difficulties - Easy, Medium, and Hard. I might also include alternative solutions to provide a better or clever approach.

Main Page: https://leetcode.com/problemset/ \
Personal Profile: https://leetcode.com/jargolastik/

# Easy
### Contains Duplicates
**Tags:** `Array`, `Hash Table`, `Sorting` \
**Link:**
[Contains Duplicates Problem](https://leetcode.com/problems/contains-duplicate/description/) \
\
**Description:** \
Given an integer array `nums`, return `true` if any value appears at least twice in the array, and return `false` if every element is distinct.

**Example:**
```
Input: nums = [1,2,3,1]
Output: true

Input: nums = [1,2,3,4]
Output: false

Input: nums = [1,1,1,3,3,4,3,2,4,2]
Output: true
```
**Personal Intuition**
1. Sorting the items first.
2. The base case for this is when no consecutive letters are formed or if there are no letters left.
3. To reduce the letters, a `for-loop` is used to look for adjacent and consecutive letters.

```python
def containsDuplicate(nums) -> bool:
    nums.sort()
    for i in range(len(nums)):
        if i > 0 and nums[i] == nums[i-1]:
            return True
    return False
```
**Alternative Solution**
1. Use a set data structure and iteratively add each element there.
2. Check if the element is already existing.

```python
def containsDuplicate(nums) -> bool:
    hashset = set()
    for n in nums:
        if n in hashset:
            return True
        hashset.add(n)
    return False
```
<hr>

### Two Sum
**Tags:** `Array`, `Hash Table` \
**Link:**
[Two Sum Problem](https://leetcode.com/problems/two-sum/description/) \
\
**Description:** \
Given an array of integers `nums` and an integer `target`, return indices of the two numbers such that they add up to target.

You may assume that each input would have exactly one solution, and you may not use the same element twice.

You can return the answer in any order.

**Example:**
```
Input: nums = [2,7,11,15], target = 9
Output: [0,1]
Explanation: Because nums[0] + nums[1] == 9, we return [0, 1].

Input: nums = [3,3], target = 6
Output: [0,1]

Input: nums = [3,2,4], target = 6
Output: [1,2]
```
**Personal Intuition**
1. Ignore elements larger than the target.
2. Use the `index()` function to verify that the solution is in two separate indices.

```python
def twoSum(nums: List[int], target: int) -> List[int]:
    ans = []
    
    for i in range(len(nums)-1, -1, -1):
        if target > 0 and target < nums[i]:
                continue
        diff = target - nums[i]
        if diff in nums:
            if i != nums.index(diff):
                ans.append(i)
                ans.append(nums.index(diff))
                return ans
```
**Alternative Solution**
1. Uses a dictionary to store key, value pairs of elements and indices respectively.
2. Iteratively check the difference between the target and the current element if it’s existing in the dictionary.

```python
def twoSum(nums: List[int], target: int) -> List[int]:
    prevMap = {}

    for i, n in enumerate(nums):
        diff = target - n 
        if diff in prevMap:
            return [prevMap[diff], i]
        prevMap[n] = i
```
<hr>

### Valid Anagram
**Tags:** `String`, `Hash Table`, `Sorting` \
**Link:**
[Valid Anagram Problem](https://leetcode.com/problems/valid-anagram/description/) \
\
**Description:** \
Given two strings `s` and `t`, return `true` if `t` is an anagram of `s`, and `false` otherwise.

An anagram is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once.

**Example:**
```
Input: s = "anagram", t = "nagaram"
Output: true

Input: s = "rat", t = "car"
Output: false
```
**Personal Intuition**
1. Sort the two words and compare them.

```python
def isAnagram(s,t) -> bool:

    s = list(s)
    t = list(t)
    s.sort()
    t.sort()
    return s == t
```
**Alternative Solution**
1. If the length of the two strings are dissimilar, then it's guaranteed that they're not an anagram of each other.
2. Use a hashmap for the two words - to store the letters and its number of occurrence.
3. Use `for-loop` to check the count of each letter for both words.

```python
def isAnagram(s,t):
    if len(s) != len(t):
        return False
   
    countS, countT = {},{}

    # create hashmap for each letter as key, and their count as value
    for i in range(len(s)):
        countS[s[i]] = 1 + countS.get(s[i], 0)
        countS[t[i]] = 1 + countS.get(t[i], 0)
   
    # compare the count of letter of two hashmaps
    for c in countS:
        if countS[c] != countT.get(c,0):
            return False
    return True
```
**Alternative Solution**
1. Use `Counter` object from the `collections` library. This will automatically create a hashmap of the string.
2. Compare the two `Counter` objects if similar.

```python
from collections import Counter
def isAnagram(s,t):
    return Counter(s) == Counter(t)
```
<hr>

### Plus One
**Tags:** `Array`, `Math` \
**Link:**
[Plus One](https://leetcode.com/problems/plus-one/description/) \
\
**Description:** \
You are given a large integer represented as an integer array `digits`, where each `digits[i]` is the `ith` digit of the integer. The digits are ordered from most significant to least significant in left-to-right order. The large integer does not contain any leading 0's.

Increment the large integer by one and return the resulting array of digits.

**Example:**
```
Input: digits = [1,2,3]
Output: [1,2,4]
Explanation: The array represents the integer 123.
Incrementing by one gives 123 + 1 = 124.
Thus, the result should be [1,2,4].

Input: digits = [4,3,2,1]
Output: [4,3,2,2]
Explanation: The array represents the integer 4321.
Incrementing by one gives 4321 + 1 = 4322.
Thus, the result should be [4,3,2,2].

Input: digits = [9]
Output: [1,0]
Explanation: The array represents the integer 9.
Incrementing by one gives 9 + 1 = 10.
Thus, the result should be [1,0]
```
**Personal Intuition**
1. The array of digits will convert into an array of string, then concatenate it into one integer added by one. Finally, convert that integer again into an array.

```python
def plusOne(digits):
    num_plus_one = str(int(''.join(str(i) for i in digits)) + 1)
    return [int(i) for i in num_plus_one]
```
<hr>

### Valid Parentheses
**Tags:** `String`, `Stack` \
**Link:**
[Valid Parentheses Problem](https://leetcode.com/problems/valid-parentheses/description/) \
\
**Description:** \
Given a string `s` containing just the characters '(', ')', '{', '}', '[' and ']', determine if the input string is valid.

An input string is valid if:

1. Open brackets must be closed by the same type of brackets.
2. Open brackets must be closed in the correct order.
3. Every close bracket has a corresponding open bracket of the same type.

**Example:**
```
Input: s = "()"
Output: true

Input: s = "(]"
Output: false

Input: s = "()[]{}"
Output: true
```
**Personal Intuition**
1. Uses stack data structure to validate if the parenthesis / brackets form a valid pair.
2. Uses a list to hold opening brackets/parentheses.
3. If a closing pair is found, it will search for a corresponding opening pair in the list.

```python
def isValid(s: str) -> bool:

    if len(s) <= 1:
        return False
   
    holder =[]
    dict = {
        '(':')',
        '[':']',
        '{':'}'
    }

    for i in s:
        if i in dict:
            holder.append(i)
        else:
            if not holder or dict[holder[-1]] != i:
                return False
            else:
                holder.pop()

    if not holder:
        return True
   
    return False
```
**Alternative Solution**
1. Uses stack data structure to validate if the parenthesis / brackets form a valid pair (similar concept to my personal solution).

```python
def isValid(self, s: str) -> bool:
    Map = {")": "(", "]": "[", "}": "{"}
    stack = []

    for c in s:
        if c not in Map:
            stack.append(c)
            continue
        if not stack or stack[-1] != Map[c]:
            return False
        stack.pop()

    return not stack
```
<hr>

### Roman to Integer
**Tags:** `String`, `Hash Table`, `Math` \
**Link:**
[Roman to Integer Problem](https://leetcode.com/problems/roman-to-integer/description/) \
\
**Description:** \
Given a roman numeral, convert it to an integer.

**Example:**
```
Input: s = "III"
Output: 3
Explanation: III = 3

Input: s = "LVIII"
Output: 58
Explanation: L = 50, V= 5, III = 3

Input: s = "MCMXCIV"
Output: 1994
Explanation: M = 1000, CM = 900, XC = 90 and IV = 4
```
**Personal Intuition**
1. Iteratively checks each roman numeral and adds the corresponding number to the result
2. Adjusts the value for IV, IX, XL, XC, CD, CM.

```python
def romanToInt(s: str) -> int:

    result = 0

    for i in range(len(s)):
        if s[i] == 'I':
            result += 1
        elif s[i] == 'V':
            if i != 0 and s[i-1] == 'I':
                        result += 3
            else:
                result += 5
        elif s[i] == 'X':
            if i != 0 and s[i-1] == 'I':
                        result += 8
            else:
                result += 10
        elif s[i] == 'L':
            if i != 0 and s[i-1] == 'X':
                        result += 30
            else:
                result += 50
        elif s[i] == 'C':
            if i != 0 and s[i-1] == 'X':
                        result += 80
            else:
                result += 100
        elif s[i] == 'D':
            if i != 0 and s[i-1] == 'C':
                        result += 300
            else:
                result += 500
        elif s[i] == 'M':
            if i != 0 and s[i-1] == 'C':
                        result += 800
            else:
                result += 1000
    
    return result
```
**Alternative Solution**
1. Create a mapping value for each basic roman numeral.
2. Rewrite IV, IX, XL, XC, CD, CM to more straightforward roman numerals.

```python
def romanToInt(self, s: str) -> int:
    translations = {
        "I": 1,
        "V": 5,
        "X": 10,
        "L": 50,
        "C": 100,
        "D": 500,
        "M": 1000
    }
    number = 0
    s = s.replace("IV", "IIII").replace("IX", "VIIII")
    s = s.replace("XL", "XXXX").replace("XC", "LXXXX")
    s = s.replace("CD", "CCCC").replace("CM", "DCCCC")
    for char in s:
        number += translations[char]
    return number
```
# Medium
### Group Anagrams
**Tags:** `Array`, `String`, `Hash Table`, `Sorting` \
**Link:**
[Group Anagrams Problem](https://leetcode.com/problems/group-anagrams/description/) \
\
**Description:** \
Given an array of strings `strs`, group the anagrams together. You can return the answer in any order.

An anagram is a word or phrase formed by rearranging the letters of a different word or phrase, typically using all the original letters exactly once.
pically using all the original letters exactly once.

**Example:**
```
Input: strs = ["eat","tea","tan","ate","nat","bat"]
Output: [["bat"],["nat","tan"],["ate","eat","tea"]]

Input: strs = [""]
Output: [[""]]

Input: strs = ["a"]
Output: [["a"]]
```
**Personal Intuition**
1. Sort each word by character, then group the similar words into a list.
2. The list index is used to determine in what group the word should belong.
```python
def groupAnagrams(strs):

    if len(strs) == 0:
        return [[""]]


    if len(strs) == 1:
        return [strs]
   
    holder = []
    anagram_holder = []
   
    for item in strs:
        if sorted(item) in anagram_holder:
            ind = anagram_holder.index(sorted(item))
            holder[ind].append(item)
        else:
            anagram_holder.append(sorted(item))
            holder.append([item])
   
    return holder
```
**Alternative Solution**
1. Uses a dictionary to store key-value pairs of the sorted tuple form and the string respectively.

```python
def groupAnagrams(strs):
    hash_table = {}
    for i in range(len(strs)):
        s = list(strs[i])
        s.sort()
        # list is not hashable, so cast it to tuple which is hashable
        if tuple(s) in hash_table.keys():
            hash_table[tuple(s)].append(strs[i])
        else:
            hash_table[tuple(s)] = [strs[i]]
    return hash_table.values()
```
**Alternative Solution**
1. Utilizes `defaultdict()` to store key-value pairs of characters in tuple form.
2. Uses `ord()` to count the occurrence of each character in the string, making it the key in the defaultdict object.

```python
import collections
def groupAnagrams(strs):
    ans = collections.defaultdict(list)

    for s in strs:
        count = [0] * 26
        for c in s:
            count[ord(c) - ord("a")] += 1
        ans[tuple(count)].append(s)
    return ans.values()
```
<hr>

### Valid Sudoku
**Tags:** `Array`, `Hash Table`, `Matrix` \
**Link:**
[Valid Sudoku Problem](https://leetcode.com/problems/valid-sudoku/description/) \
\
**Description:** \
Determine if a 9 x 9 Sudoku board is valid. Only the filled cells need to be validated according to the following rules:

1. Each row must contain the digits 1-9 without repetition.
2. Each column must contain the digits 1-9 without repetition.
3. Each of the nine 3 x 3 sub-boxes of the grid must contain the digits 1-9 without repetition.

Note:

- A Sudoku board (partially filled) could be valid but is not necessarily solvable.
- Only the filled cells need to be validated according to the mentioned rules.

**Example:**
```
Input: board = 
[["5","3",".",".","7",".",".",".","."]
,["6",".",".","1","9","5",".",".","."]
,[".","9","8",".",".",".",".","6","."]
,["8",".",".",".","6",".",".",".","3"]
,["4",".",".","8",".","3",".",".","1"]
,["7",".",".",".","2",".",".",".","6"]
,[".","6",".",".",".",".","2","8","."]
,[".",".",".","4","1","9",".",".","5"]
,[".",".",".",".","8",".",".","7","9"]]
Output: true

Input: board = 
[["8","3",".",".","7",".",".",".","."]
,["6",".",".","1","9","5",".",".","."]
,[".","9","8",".",".",".",".","6","."]
,["8",".",".",".","6",".",".",".","3"]
,["4",".",".","8",".","3",".",".","1"]
,["7",".",".",".","2",".",".",".","6"]
,[".","6",".",".",".",".","2","8","."]
,[".",".",".","4","1","9",".",".","5"]
,[".",".",".",".","8",".",".","7","9"]]
Output: false
Explanation: Same as Example 1, except with the 5 in the top left corner being modified to 8. Since there are two 8's in the top left 3x3 sub-box, it is invalid.
```
**Personal Intuition**
1. Brute-force approach on checking each square, then the columns, then the rows. If either of the three criteria fails, then it will return False.
```python
def validSubBoxes(board):
   
    first_sub = [board[i][j] for i in range(3) for j in range(3) if board[i][j] != '.']
    second_sub = [board[i][j] for i in range(3) for j in range(3,6) if board[i][j] != '.']
    third_sub = [board[i][j] for i in range(3) for j in range(6,9) if board[i][j] != '.']
    fourth_sub = [board[i][j] for i in range(3,6) for j in range(3) if board[i][j] != '.']
    fifth_sub = [board[i][j] for i in range(3,6) for j in range(3,6) if board[i][j] != '.']
    sixth_sub = [board[i][j] for i in range(3,6) for j in range(6,9) if board[i][j] != '.']
    seventh_sub = [board[i][j] for i in range(6,9) for j in range(3) if board[i][j] != '.']
    eighth_sub = [board[i][j] for i in range(6,9) for j in range(3,6) if board[i][j] != '.']
    ninth_sub = [board[i][j] for i in range(6,9) for j in range(6,9) if board[i][j] != '.']

    return len(first_sub) == len(set(first_sub)) and len(second_sub) == len(set(second_sub)) and \
        len(third_sub) == len(set(third_sub)) and len(fourth_sub) == len(set(fourth_sub)) and \
        len(fifth_sub) == len(set(fifth_sub)) and len(sixth_sub) == len(set(sixth_sub)) and \
        len(seventh_sub) == len(set(seventh_sub)) and len(eighth_sub) == len(set(eighth_sub)) and \
        len(ninth_sub) == len(set(ninth_sub))

def validCol(board):

    for i in range(9):
        holder = []
        for j in range(9):
            if board[j][i] != '.':
                holder.append(board[j][i])
           
        if len(holder) != len(set(holder)):
            return False

    return True

def validRow(board):

    for i in range(9):
        holder = []
        for j in range(9):
            if board[i][j] != '.':
                holder.append(board[i][j])
       
        if len(holder) != len(set(holder)):
            return False

    return True

def isValidSudoku(board):

    if not validSubBoxes(board):
        print('sub_box')
        return False
   
    if not validCol(board):
        print('col')
        return False
   
    if not validRow(board):
        print('row')
        return False
   
    return True
```
**Alternative Solution**
1. Using defaultdict with set as default_factory to store values of columns, rows, and squares.
2. The squares are regarded as a larger 3x3 matrix.

<img width="191" height="199" alt="image" src="https://github.com/user-attachments/assets/b02adef5-c6cd-4183-b542-4367923d8711" />

3. The set helps detect duplicate values.
```python
import collections
def isValidSudoku(self, board: List[List[str]]) -> bool:
    cols = collections.defaultdict(set)
    rows = collections.defaultdict(set)
    squares = collections.defaultdict(set)  # key = (r /3, c /3)

    for r in range(9):
        for c in range(9):
            if board[r][c] == ".":
                continue
            if (
                board[r][c] in rows[r]
                or board[r][c] in cols[c]
                or board[r][c] in squares[(r // 3, c // 3)]
            ):
                return False
            cols[c].add(board[r][c])
            rows[r].add(board[r][c])
            squares[(r // 3, c // 3)].add(board[r][c])

    return True
```
<hr>

### Top K Frequent Elements
**Tags:** `Array`, `Hash Table`, `Divide and Conquer`, `Sorting`, `Heap`, Bucket Sort, Counting, Quickselect \
**Link:**
[Top K Frequent Elements Problem](https://leetcode.com/problems/top-k-frequent-elements/description/) \
\
**Description:** \
Given an integer array `nums` and an integer `k`, return the `k` most frequent elements. You may return the answer in any order.

**Example:**
```
Input: nums = [1,1,1,2,2,3], k = 2
Output: [1,2]

Input: nums = [1], k = 1
Output: [1]
```
**Personal Intuition**
1. Using a dictionary to store key-value pairs of each unique element and its occurrence count.
2. Sort the dictionary in descending order by occurrence count, then return only the keys.
```python
def topKFrequent(nums, k: int):
    countNums = {}

    for i in range(len(nums)):
        countNums[nums[i]] = 1 + countNums.get(nums[i], 0)

    countNums = dict(sorted(countNums.items(), key=lambda item: item[1], reverse=True))

    return list(countNums.keys())[:k]
```
**Alternative Solution**
1. Uses a dictionary to store key-value pairs of each unique element and its occurrence count.
2. Uses a list of lists to group keys by their count.
3. Iterate through the list of lists until the right number of keys is found.
```python
def topKFrequent(nums, k: int):
    count = {}
    freq = [[] for i in range(len(nums) + 1)]

    for n in nums:
        count[n] = 1 + count.get(n, 0)
    for n, c in count.items():
        freq[c].append(n)

    res = []
    for i in range(len(freq) - 1, 0, -1):
        for n in freq[i]:
            res.append(n)
            if len(res) == k:
                return res
```
<hr>

### Product of Array Except Self
**Tags:** `Array`, `Prefix Sum` \
**Link:**
[Product of Array Except Self Problem](https://leetcode.com/problems/product-of-array-except-self/description/) \
\
**Description:** \
Given an integer array `nums`, return an array answer such that `answer[i]` is equal to the product of all the elements of nums except `nums[i]`.

The product of any prefix or suffix of nums is guaranteed to fit in a 32-bit integer.

You must write an algorithm that runs in `O(n)` time and without using the division operation.

**Example:**
```
Input: nums = [1,2,3,4]
Output: [24,12,8,6]

Input: nums = [-1,1,0,-3,3]
Output: [0,0,9,0,0]
```
**Personal Intuition**
1. Get the prefix product and postfix product in two different arrays, then multiply the two arrays together.
```python
def productExceptSelf(nums):

    left_products = [1] * len(nums)
    right_products = [1] * len(nums)

    for i in range(1, len(nums)):
        left_products[i] = left_products[i - 1] * nums[i - 1]

    for i in range(len(nums) - 2, -1, -1):
        right_products[i] = right_products[i + 1] * nums[i + 1]

    product_of_array_excluding_self = [
        left_products[i] * right_products[i] for i in range(len(nums))
    ]

    return product_of_array_excluding_self
```
<hr>

### Longest Consecutive Sequence
**Tags:** `Array`, `Hash Table`, `Union Find` \
**Link:**
[Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) \
\
**Description:** \
Given an unsorted array of integers `nums`, return the length of the longest consecutive elements sequence.

You must write an algorithm that runs in `O(n)` time.

**Example:**
```
Input: nums = [100,4,200,1,3,2]
Output: 4
Explanation: The longest consecutive elements sequence is [1, 2, 3, 4]. Therefore its length is 4.

Input: nums = [0,3,7,2,5,8,4,6,0,1]
Output: 9
```
**Personal Intuition**
1. The array will be on sorted set form (to remove duplicates).
2. If there’s an adjacent element, it will increment the counter and update the max counter value.
```python
def longestConsecutive(nums):
    max = 0
    counter = 0
    nums = sorted(list(set(nums)))

    for i in range(len(nums)-1):
        if nums[i+1] - nums[i] == 1:
            counter += 1
            if max < counter:
                max = counter
        else:
            counter = 0

    return max + 1
```
**Alternative Solution**
1. Using a lookahead within the for loop to check if succeeding numbers are existing in the list.
2. Records the longest number streak within the loop.
```python
def longestConsecutive(nums: List[int]) -> int:
    numSet = set(nums)
    longest = 0

    for n in nums:
        if (n - 1) not in numSet:
            length = 1
            while (n + length) in numSet:
                length += 1
            longest = max(length, longest)
    return longest
```
<hr>

### Evaluate Reverse Polish Notation
**Tags:** `Array`, `Math`, `Stack` \
**Link:**
[Evaluate Reverse Polish Notation Problem](https://leetcode.com/problems/evaluate-reverse-polish-notation/description/) \
\
**Description:** \
You are given an array of string `tokens` that represents an arithmetic expression in a Reverse Polish Notation.

Evaluate the expression. Return an integer that represents the value of the expression.

Note that:

1. The valid operators are '+', '-', '*', and '/'.
2. Each operand may be an integer or another expression.
3. The division between two integers always truncates toward zero.
4. There will not be any division by zero.
5. The input represents a valid arithmetic expression in a reverse polish notation.
6. The answer and all the intermediate calculations can be represented in a 32-bit integer.

**Example:**
```
Input: tokens = ["2","1","+","3","*"]
Output: 9
Explanation: ((2 + 1) * 3) = 9

Input: tokens = ["4","13","5","/","+"]
Output: 6
Explanation: (4 + (13 / 5)) = 6

Input: tokens = ["10","6","9","3","+","-11","*","/","*","17","+","5","+"]
Output: 22
Explanation: ((10 * (6 / ((9 + 3) * -11))) + 17) + 5
= ((10 * (6 / (12 * -11))) + 17) + 5
= ((10 * (6 / -132)) + 17) + 5
= ((10 * 0) + 17) + 5
= (0 + 17) + 5
= 17 + 5
= 22
```
**Personal Intuition**
1. Iterating through tokens to push operands into a stack.
2. Once an operator is encountered, two operands will be popped from the stack and they will be evaluated upon the operator.
```python
def evalRPN(tokens):
    operand = []
    operators = '+-*/'
    ans = int(tokens[0])

    for i in tokens:
        if i not in operators:
            operand.append(i)
            continue
        if i in operators:
            op_2 = operand.pop()
            op_1 = operand.pop()
            ans = int(eval(str(op_1) + i + str(op_2)))
            operand.append(ans)
       
    return ans
```
<hr>

### Daily Temperatures
**Tags:** `Array`, `Monotonic Stack`, `Stack` \
**Link:**
[Daily Temperatures Problem](https://leetcode.com/problems/daily-temperatures/description/) \
\
**Description:** \
Given an array of integers `temperatures` represents the daily temperatures, return an array `answer` such that `answer[i]` is the number of days you have to wait after the ith day to get a warmer temperature. If there is no future day for which this is possible, keep `answer[i]` == 0 instead.

**Example:**
```
Input: temperatures = [73,74,75,71,69,72,76,73]
Output: [1,1,4,2,1,1,0,0]

Input: temperatures = [30,60,90]
Output: [1,1,0]

Input: temperatures = [30,40,50,60]
Output: [1,1,1,0]
```
**Personal Intuition**
1. Using a monotonic stack to detect whether the succeeding element is greater than the previous.
```python
def dailyTemperatures(temperatures):
    stack = []
    res = [0 for i in range(len(temperatures))]
    index = {i: [] for i in temperatures}

    for i in range(len(temperatures)-1, -1, -1):
        if len(stack) != 0:
            while len(stack) != 0 and temperatures[i] >= stack[-1]:
                stack.pop()
            if len(stack) != 0:
                res[i] = index[stack[-1]][-1] - i
            stack.append(temperatures[i])
            index[temperatures[i]].append(i)
            continue
        stack.append(temperatures[i])
        index[temperatures[i]].append(i)
   
    return res
```
**Alternative Solution**
1. A more comprehensive approach on using monotonic stack.
```python
def dailyTemperatures(self, temperatures: List[int]) -> List[int]:
    res = [0] * len(temperatures)
    stack = []  # pair: [temp, index]

    for i, t in enumerate(temperatures):
        while stack and t > stack[-1][0]:
            stackT, stackInd = stack.pop()
            res[stackInd] = i - stackInd
        stack.append((t, i))
    return res
```
<hr>

### Car Fleet
**Tags:** `Array`, `Monotonic Stack`, `Stack`, `Sorting` \
**Link:**
[Car Fleet Problem](https://leetcode.com/problems/car-fleet/description/) \
\
**Description:** \
There are `n` cars at given miles away from the starting mile 0, traveling to reach the mile `target`.

You are given two integer array `position` and `speed`, both of length `n`, where `position[i]` is the starting mile of the `ith` car and `speed[i]` is the speed of the `ith` car in miles per hour.

A car cannot pass another car, but it can catch up and then travel next to it at the speed of the slower car.

A `car fleet` is a car or cars driving next to each other. The speed of the car fleet is the `minimum` speed of any car in the fleet.

If a car catches up to a car fleet at the mile `target`, it will still be considered as part of the car fleet.

Return the number of car fleets that will arrive at the destination.

**Example:**
```
Input: target = 12, position = [10,8,0,5,3], speed = [2,4,1,1,3]

Output: 3

Explanation:
The cars starting at 10 (speed 2) and 8 (speed 4) become a fleet, meeting each other at 12. The fleet forms at `target`.
The car starting at 0 (speed 1) does not catch up to any other car, so it is a fleet by itself.
The cars starting at 5 (speed 1) and 3 (speed 3) become a fleet, meeting each other at 6. The fleet moves at speed 1 until it reaches `target`.

Input: target = 10, position = [3], speed = [3]

Output: 1

Explanation:
There is only one car, hence there is only one fleet.

Input: target = 100, position = [0,2,4], speed = [4,2,1]

Output: 1

Explanation:
The cars starting at 0 (speed 4) and 2 (speed 2) become a fleet, meeting each other at 4. The car starting at 4 (speed 1) travels to 5.
Then, the fleet at 4 (speed 2) and the car at position 5 (speed 1) become one fleet, meeting each other at 6. The fleet moves at speed 1 until it reaches `target`.
```
**Personal Intuition** \
I haven't come up with a solution to this one personally.

**Alternative Solution**
1. Creates a list of tuples for position and speed sorted in reverse order.
2. Uses the distance formula to get the time and determine if there will be an overtake for each element.
```python
def carFleet(self, target: int, position: List[int], speed: List[int]) -> int:
    pair = [(p, s) for p, s in zip(position, speed)]
    pair.sort(reverse=True)
    stack = []
    for p, s in pair:  # Reverse Sorted Order
        stack.append((target - p) / s)
        if len(stack) >= 2 and stack[-1] <= stack[-2]:
            stack.pop()
    return len(stack)
```