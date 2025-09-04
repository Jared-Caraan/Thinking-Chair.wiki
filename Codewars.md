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
# 7 Kyu
# 8 Kyu