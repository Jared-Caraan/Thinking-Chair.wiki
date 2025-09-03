# Introduction
In this page, I will enumerate the exercises that I solved in Codewars. Most problems here are written in Python because it's my primary language, but it may include other languages such as SQL, R, Java, or Javascript.

The coding problems will be categorized into _kyus_. _Kyus_ represents the difficulty of a problem, at least that's what they call it in Codewars. I might also include alternative solutions which comes from the discussion section, if I found it interesting or clever.

Main Page: https://www.codewars.com/dashboard \
Personal Profile: https://www.codewars.com/users/jargolastik

# 1 Kyu
## Test problem
# 2 Kyu
# 3 Kyu
# 4 Kyu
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
# 7 Kyu
# 8 Kyu