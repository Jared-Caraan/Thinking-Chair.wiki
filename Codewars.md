# Introduction
In this page, I will enumerate the exercises that I solved in Codewars. Most problems here are written in Python because it's my primary language, but it may include other languages such as SQL, R, Java, or Javascript.

The coding problems will be categorized into _kyus_. _Kyus_ represents the difficulty of a problem, at least that's what they call it in Codewars. I might also include alternative solutions which comes from the discussion section, if I found it interesting or clever.

Main Page: https://www.codewars.com/dashboard \
Personal Profile: https://www.codewars.com/users/jargolastik

# 4 Kyu
### Organize a Round-robin tournament
**Tags:** `Arrays`, `Logic`, `Algorithms` \
**Link:**
[Organize a Round-robin Tournament Problem](https://www.codewars.com/kata/561c20edc71c01139000017c) \
\
**Description:** \
You are organizing a soccer tournament, so you need to build a matches table.

The tournament is composed of 20 teams. It is a round-robin tournament (all-play-all), so it has 19 rounds, and each team plays once per round. Each team confronts the others once in the tournament (each match does not repeat in the tournament).

Your mission is to implement a function `build_matches_table` that receives the number of teams (always a positive and even number) and returns a matrix.

Each line of the matrix represents one round. Each column of the matrix represents one match. The match is represented as an array with two teams. Each team is represented as a number, starting from 1 until the number of teams.

You should not care about the order of the teams in the match, nor the order of the matches in the round. You should just care about the rules of the tournament.

**Example:**
```
build_matches_table(4)

Should return a matrix like this:
[
  [(1, 2), (3, 4)],  # first round:  1 vs 2, 3 vs 4
  [(1, 3), (2, 4)],  # second round: 1 vs 3, 2 vs 4
  [(1, 4), (2, 3)]   # third round:  1 vs 4, 2 vs 3
]
```
**Personal Intuition**
1. Hard-code the two and four-team permutations.
2. Apply the round-robin algorithm.
3. Use `deque` function from the `collections` library to utilize list rotations.

```python
from collections import deque

def match_table(teams):
    if teams == 2:
        return [[1,2]]
    elif teams == 4:
        return [[(1, 2), (3, 4)],[(1, 3), (2, 4)],[(1, 4), (2, 3)]]

    matches = [[] for i in range(teams-1)]
    team_list = deque([i for i in range(2,teams+1)])

    for i in range(teams-1):
        matches[i].append((1,team_list[-1]))
        j,k = 0,len(team_list)-2
       
        while k > j:
            matches[i].append((team_list[j], team_list[k]))
            j += 1
            k -= 1

        team_list.rotate(1)
       
    return matches
```
### Snail
**Tags:** `Arrays`, `Algorithms` \
**Link:**
[Snail Problem](https://www.codewars.com/kata/521c2db8ddc89b9b7a0000c1) \
\
**Description:** \
Given an `n x n` array, return the array elements arranged from outermost elements to the middle element, traveling clockwise.

**Example:**
```
array = [[1,2,3],
         [4,5,6],
         [7,8,9]]
snail(array) #=> [1,2,3,6,9,8,7,4,5]

array = [[1,2,3],
         [8,9,4],
         [7,6,5]]
snail(array) #=> [1,2,3,4,5,6,7,8,9]
```
<img width="1173" height="566" alt="image" src="https://github.com/user-attachments/assets/95ffcf1e-c8f8-4ab1-ad1e-8b94bd3f2bfe" />

**Personal Intuition**
1. Separated the four directions into four `if-conditions`.
2. Used the pattern of the indexes to write the conditions.

```python
def solution(snail_map):
   
    visited = []
    start = 0
    iter = 0
    base = 0
    counter = len(snail_map)
    direction = "right"
   
    if len(snail_map[0]) == 0:
        return visited
 
    while(len(visited) != len(snail_map)**2):
       
        ## Right
        if direction == "right":
            for i in range(start + iter, start + counter + iter):
                visited.append(snail_map[base][i])
               
                if (i + 1) == (start + counter + iter):
                    base = i
                   
            direction = "down"
            start += 1
            counter -= 1
       
        ## Down
        if direction == "down":
            for i in range(start + iter, start + counter + iter):
                visited.append(snail_map[i][base])
               
                if (i + 1) == (start + counter + iter):
                    base = i
                   
            direction = "left"
            start = (len(snail_map) - 2) - iter
       
        ## Left
        if direction == "left":
            for i in range(start, start - counter, -1):
                visited.append(snail_map[base][i])
               
                if (i - 1) == (start - counter):
                    base = i
               
            direction = "up"
            counter -= 1
           
        ## Up
        if direction == "up":
            for i in range(start, (start - counter), -1):
                visited.append(snail_map[i][base])
               
                if (i - 1) == (start - counter):
                    base = i
                   
            direction = "right"
            start = 0
            iter += 1
       
    return visited
```
### Sum of Intervals
**Tags:** `Performance`, `Algorithms` \
**Link:**
[Sum of Intervals Problem](https://www.codewars.com/kata/52b7ed099cdc285c300001cd) \
\
**Description:** \
Write a function called `sumIntervals`/`sum_intervals` that accepts an array of intervals, and returns the sum of all the interval lengths. Overlapping intervals should only be counted once.

Intervals are represented by a pair of integers in the form of an array. The first value of the interval will always be less than the second value. Interval example: [1, 5] is an interval from 1 to 5. The length of this interval is 4.

Overlapping Intervals
List containing overlapping intervals:

[
   [1, 4],
   [7, 10],
   [3, 5]
]

The sum of the lengths of these intervals is 7. Since [1, 4] and [3, 5] overlap, we can treat the interval as [1, 5], which has a length of 4.

**Example:**
```
sumIntervals( [
   [1, 2],
   [6, 10],
   [11, 15]
] ) => 9

sumIntervals( [
   [1, 4],
   [7, 10],
   [3, 5]
] ) => 7

sumIntervals( [
   [0, 20],
   [-100000000, 10],
   [30, 40]
] ) => 100000030

sumIntervals( [
   [1, 5],
   [10, 20],
   [1, 6],
   [16, 19],
   [5, 11]
] ) => 19
```
**Personal Intuition**
1. It's easier to sort the intervals first.
2. Looked at it from two ways - it’s either a new interval or an overlapping interval.

```python
def sum_of_intervals(intervals):
    intervals.sort()

    counter = intervals[0][1] - intervals[0][0]
    max = intervals[0][1]
    min = intervals[0][0]

    for i in range(1,len(intervals)):
        # new range or single point
        if intervals[i][0] >= max and intervals[i][0] != intervals[i][1]:
            counter += intervals[i][1] - intervals[i][0]
            min,max = intervals[i][0], intervals[i][1]
        elif (intervals[i][0] >= min and intervals[i][0] < max) and intervals[i][1] > max:
            counter += intervals[i][1] - max
            max = intervals[i][1]

    return counter
```
# 5 Kyu
# 6 Kyu
### Counting Duplicates
**Tags:** `Strings`, `Fundamentals` \
**Link:**
[Counting Duplicates Problem](https://www.codewars.com/kata/54bf1c2cd5b56cc47f0007a1) \
\
**Description:** \
Write a function that will return the count of distinct case-insensitive alphabetic characters and numeric digits that occur more than once in the input string. The input string can be assumed to contain only alphabets (both uppercase and lowercase) and numeric digits.

**Example:**
```
"abcde" -> 0 # no characters repeats more than once  
"aabbcde" -> 2 # 'a' and 'b'
"aabBcde" -> 2 # 'a' occurs twice and 'b' twice (`b` and `B`)
"indivisibility" -> 1 # 'i' occurs six times
"Indivisibilities" -> 2 # 'i' occurs seven times and 's' occurs twice
"aA11" -> 2 # 'a' and '1'
"ABBA" -> 2 # 'A' and 'B' each occur twice
```
**Personal Intuition**
1. It is easier to handle the string if all letters are in lowercase (or uppercase).
2. Use `for-loop` to go through each character.
3. Use another data structure, like a list, to handle multiple-occurring characters.
4. To determine if it's occuring more than once, use the String functions `find` and `rfind` on the character. From there, deduce the positioning of that character.

```python
def duplicateCount(string):
   
    string = string.lower()
    holder = []
    count = 0
   
    for i in str(string):
        if i not in holder and ( ((string.rfind(i)) - (string.find(i))) > 0 ):
            holder.append(i)
            count += 1
   
    return count
```
**Alternative Solution**
1. Use a list comprehension which filters only characters that occur more than once.

```python
def duplicate_count(s):
  return len([c for c in set(s.lower()) if s.lower().count(c)>1])
```
### Uniq (UNIX style)
**Tags:** `Arrays`, `Filtering`, `Algorithms` \
**Link:**
[Uniq (UNIX style) Problem](https://www.codewars.com/kata/52249faee9abb9cefa0001ee) \
\
**Description:** \
Implement a function which behaves like the uniq command in UNIX.
It takes as input a sequence and returns a sequence in which all duplicate elements following each other have been reduced to one instance.

**Example:**
```
["a", "a", "b", "b", "c", "a", "b", "c"]  =>  ["a", "b", "c", "a", "b", "c"]
```
**Personal Intuition**
1. Use a list to purposely hold the elements. Start by storing the first element inside.
2. Go through the list and compare each element to the last element of the list. Skip if they're similar.

```python
def uniq(seq):
   
    if(len(seq) <= 0):
        return []
   
    ans_seq = []
   
    ans_seq.append(seq[0])
   
    for i in range(1, len(seq)):
       
        if seq[i] != ans_seq[-1]:
            ans_seq.append(seq[i])
   
    return ans_seq
```
**Alternative Solution**
1. Use `groupby` function from the `itertools` library and apply it on the list

```python
from itertools import groupby

def uniq(seq):
    return [k for k,_ in groupby(seq)]
```
### Zozonacci
**Tags:** `Fundamentals`, `Algorithms` \
**Link:**
[Zozonacci Problem](https://www.codewars.com/kata/5b7c80094a6aca207000004d) \
\
**Description:** \
Compute the first n elements of the Zozonacci sequence for a given pattern p.

Rules:
1. n is given as integer and p is given as a list of as abbreviations as strings (e.g. ["fib", "jac", "pad"])
2. When n is 0 or p is empty, return an empty list.
3. The first four elements of the sequence are determined by the first abbreviation in the pattern (see the table below).
4. Compute the fifth element using the formula corespoding to the first element of the pattern, the sixth element using the formula for the second element and so on. (see the table below and the examples)
5. If n is more than the length of p repeat the pattern.
<img width="935" height="299" alt="image" src="https://github.com/user-attachments/assets/0a3a7628-3399-4c8e-a290-3d8f87e5023e" />

**Example:**
```
zozonacci(["fib", "tri"], 7) == [0, 0, 0, 1, 1, 2, 3]

Explanation: 
a - [0, 0, 0, 1] as "fib" is the first abbreviation
b - 5th element is 1 as the 1st element of the pattern is "fib": 1 = 0 + 1
c - 6th element is 2 as the 2nd element of the pattern is "tri": 2 = 0 + 1 + 1
d - 7th element is 3 as the 3rd element of the pattern is "fib" (see rule no. 5): 3 = 2 + 1

```
**Personal Intuition**
1. It will be easier to strategize if each pattern has its own function.
2. Use `for-loop` through the pattern and call the required method.
3. A modulo could be used to cycle through the list if necessary.

```python
def fib(arr):
    return arr[-1] + arr[-2]

def jac(arr):
    return arr[-1] + (2 * arr[-2])

def pad(arr):
    return arr[-2] + arr[-3]

def pel(arr):
    return (2 * arr[-1]) + arr[-2]

def tet(arr):
    return arr[-1] + arr[-2] + arr[-3] + arr[-4]

def tri(arr):
    return arr[-1] + arr[-2] + arr[-3]

def zozo(pattern, length):
    if len(pattern) == 0 or length == 0:
        return []    
   
    if pattern[0] == "pad":
        holder = [0,1,0,0]
    else:
        holder = [0,0,0,1]
       
    if length <= 4:
        return holder[0:length]
       
    for i in range(0 ,length-4):
        if pattern[i % len(pattern)] == 'fib':
            holder.append(fib(holder))
        elif pattern[i % len(pattern)] == 'jac':
            holder.append(jac(holder))
        elif pattern[i % len(pattern)] == 'pad':
            holder.append(pad(holder))
        elif pattern[i % len(pattern)] == 'pel':
            holder.append(pel(holder))
        elif pattern[i % len(pattern)] == 'tet':
            holder.append(tet(holder))
        elif pattern[i % len(pattern)] == 'tri':
            holder.append(tri(holder))
           
    return holder
```
### Digital Root
**Tags:** `Mathematics`, `Algorithms` \
**Link:**
[Digital Root Problem](https://www.codewars.com/kata/541c8630095125aba6000c00) \
\
**Description:** \
Digital root is the recursive sum of all the digits in a number.

Given n, take the sum of the digits of n. If that value has more than one digit, continue reducing in this way until a single-digit number is produced. The input will be a non-negative integer.

**Example:**
```
16  -->  1 + 6 = 7
132189  -->  1 + 3 + 2 + 1 + 8 + 9 = 24  -->  2 + 4 = 6
942  -->  9 + 4 + 2 = 15  -->  1 + 5 = 6
493193  -->  4 + 9 + 3 + 1 + 9 + 3 = 29  -->  2 + 9 = 11  -->  1 + 1 = 2
```
**Personal Intuition**
1. Use recursion to add the digits until a single digit remains.

```python
def digital_root(n):
    total = 0
   
    for i in str(n):
        total += int(i)
       
    if len(str(total)) <= 1:
        return total
    else:
        return digital_root(total)
```
**Alternative Solution**
1. Using recursion but the `map` function.

```python
def digital_root(n):
    return n if n < 10 else digital_root(sum(map(int,str(n))))
```
# 7 Kyu
### Find the divisors!
**Tags:** `Mathematics`, `Algorithms` \
**Link:**
[Find the divisors! Problem](https://www.codewars.com/kata/544aed4c4a30184e960010f4) \
\
**Description:** \
Create a function named `divisors`/`Divisors` that takes an integer n > 1 and returns an array with all of the integer's divisors(except for 1 and the number itself), from smallest to largest. If the number is prime return the string '(integer) is prime' (`null` in C#, empty table in COBOL) (use Either String a in Haskell and `Result<Vec<u32>, String>` in Rust).

**Example:**
```
divisors(12); #should return [2,3,4,6]
divisors(25); #should return [5]
divisors(13); #should return "13 is prime"
```
**Personal Intuition**
1. Use `brute-force` approach to check the divisibility of each number.

```python
def divisors(integer):
    arr = [x for x in range(2,integer) if integer % x == 0 ]
   
    if(len(arr) == 0 ):
        return "{} is prime".format(str(integer))
       
    return arr
```
# 8 Kyu