# Introduction
In this page, I will enumerate the exercises that I solved in Leetcode. Most problems here are written in Python because it's my primary language, but it may include other languages such as SQL.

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
### Weighted Uniform Strings
**Tags:** `Strings`, `Algorithms` \
**Link:**
[Weighted Uniform Strings Problem](https://www.hackerrank.com/challenges/weighted-uniform-string/problem) \
\
**Description:** \
A weighted string is a string of lowercase English letters where each letter has a weight. Character weights are 1 to 26 from a to z as shown below:

<img width="434" height="257" alt="image" src="https://github.com/user-attachments/assets/023208e9-7671-4ac2-9cea-b36ca6996028" /> 

The weight of a string is the sum of the weights of its characters. For example:

<img width="434" height="257" alt="image" src="https://github.com/user-attachments/assets/3d813c33-5675-4dfc-8a8c-b3e6434bf624" />

A uniform string consists of a single character repeated zero or more times. For example, `ccc` and `a` are uniform strings, but `bcb` and `cd` are not.

Given a string, `s`, let `U` be the set of weights for all possible uniform contiguous substrings of string `s`. There will be `n` queries to answer where each query consists of a single integer. Create a return array where for each query, the value is `Yes` if `query[i]` is an element of `U`. Otherwise, append `No`.

**Example:**
```
Input:
abccddde
6
1
3
12
5
9
10

Output:
Yes
Yes
Yes
Yes
No
No
```
Explanation:
The weights of every possible uniform substring in the string abccddde are shown below:

<img width="548" height="326" alt="image" src="https://github.com/user-attachments/assets/5580537b-a305-4a22-9e03-76f1f76775e9" />

We print Yes on the first four lines because the first four queries match weights of uniform substrings of s. We print No for the last two queries because there are no uniform substrings in s that have those weights.

Note that while de is a substring of s that would have a weight of 9, it is not a uniform substring.

Note that we are only dealing with contiguous substrings. So ccc is not a substring of the string ccxxc.

**Personal Intuition**
1. Use a `for-loop` to iterate through the string and check for uniform strings.
2. Use `ord()` function to retrieve the weights and use a counter for multiplier.

```python
def weightedUniformStrings(s, queries):
    holder = []
    counter = 1


    for i in range(len(s)):
        if i != 0 and s[i-1] == s[i]:
            counter += 1
            holder.append((ord(s[i]) - 96 ) * counter)
        else:
            counter = 1
            holder.append(ord(s[i]) - 96)


    return ['Yes' if i in holder else 'No' for i in queries]
```