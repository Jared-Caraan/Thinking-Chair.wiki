# Introduction
In this page, I will enumerate the exercises that I solved in Hackerrank. Most problems here are written in Python because it's my primary language, but it may include other languages such as SQL.

The coding problems will be categorized into three difficulties - Easy, Medium, and Hard. I might also include alternative solutions to provide a better or clever approach.

Main Page: https://www.hackerrank.com/dashboard \
Personal Profile: https://www.hackerrank.com/profile/Jargolastik

# Easy
### Super Reduced String
**Tags:** `Strings`, `Algorithms` \
**Link:**
[Super Reduced String Problem](https://www.hackerrank.com/challenges/reduced-string/problem) \
\
**Description:** \
Reduce a string of lowercase characters in range ascii[‘a’..’z’]by doing a series of operations. In each operation, select a pair of adjacent letters that match, and delete them.

Delete as many characters as possible using this method and return the resulting string. If the final string is empty, return 'Empty String'.

**Example:**
```
Input: aaabccddd
Output: abd
Explanation: aaabccddd → abccddd → abddd → abd

Input: aa
Output: Empty String

Input: baab
Output: Empty String
Explanation: baab → bb → Empty String
```
**Personal Intuition**
1. Use a recursive approach until base case is reached.
2. The base case for this is when no consecutive letters are formed or if there are no letters left.
3. To reduce the letters, a `for-loop` is used to look for adjacent and consecutive letters.

```python
def superReducedString(s):
   
    flag = False
   
    s = list(s)
    for i in range(0, len(s)-1):
        if s[i] == s[i+1]:
            s[i] = ''
            s[i+1] = ''
            flag = True
           
    s = ''.join(s)
   
    if len(s) == 0:
        return 'Empty String'
    elif flag == False:
        return s
    else:
        return superReducedString(s)
```
**Alternative Solution**
1. Go through each character in the string and store them in a stack.
2. Pop the stack if the current character matches the last element in the stack.

```python
def reduce_string(s: str) -> str:
    result = []
    for char in s:
        # Check if the list is not empty and the current character
        # matches the last character in the list.
        if result and result[-1] == char:
            result.pop()
        else:
            result.append(char)

    # Join the list of characters back into a string.
    final_string = "".join(result)

    # Return "Empty String" if the result is empty, otherwise return the string.
    return final_string if final_string else "Empty String"
```
<hr>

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
**Alternative Solution**
1. Go through each character in the string and determine if it's a substring.
2. Store each possible weight in a set, then cross-check the set with the queries later.

```python
def weighted_uniform_strings(s: str, queries: list[int]) -> list[str]:
    """
    Determines if each query can be formed by the weight of a uniform substring.

    A uniform substring is a contiguous block of a single character.
    The weight of a character is its 1-based alphabetical position (a=1, b=2, etc.).
    The weight of a uniform substring is the sum of its character weights.

    Args:
        s: A string of lowercase English letters.
        queries: A list of integers representing the weights to check.

    Returns:
        A list of strings, 'Yes' or 'No', for each query.
    """
    
    # Use a set for efficient O(1) average-time lookups.
    possible_weights = set()
    current_char = ''
    current_weight = 0

    # Iterate through the string to find all uniform substrings and their weights.
    for char in s:
        # Check if the current character is a continuation of the previous uniform substring.
        if char == current_char:
            # If so, add the character's weight to the current running weight.
            current_weight += (ord(char) - ord('a') + 1)
        else:
            # If not, a new uniform substring has started.
            # Reset the current character and its weight.
            current_char = char
            current_weight = (ord(char) - ord('a') + 1)
        
        # Add the current running weight to our set of possible weights.
        possible_weights.add(current_weight)

    # Process each query.
    results = []
    for query in queries:
        if query in possible_weights:
            results.append('Yes')
        else:
            results.append('No')

    return results
```