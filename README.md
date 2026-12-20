## AVINASH L (26018162)

---

# 1. List Operations in Python: Sum of List Items

## 🎯 Aim
To write a Python program that calculates the **sum of all elements** in a list.

## 🧠 Algorithm
1. Define a list of numbers.
2. Use Python’s built-in `sum()` function to calculate the total.
3. Print the result.

## 🧾 Program
```py
numbers = [10, 20, 30, 40, 50]
total = sum(numbers)
print("Sum of list items:", total)
```

![Program](images/program_01.png)

## Output
![Output](images/output_01.png)

## Result
Successfully wrote a Python program that calculates and prints the **sum of all elements** in a list.

---

# 2. Regex in Python: Filter Words Without the Letter 'e'

## 🎯 Aim
To write a Python program that filters out and returns all elements from a list **that do not contain the letter `'e'`**, using **regular expressions (regex)**.

## 🧠 Algorithm
1. Import the `re` module.
2. Initialize an empty list `l1` to store results.
3. Define a list of words:  
   `items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']`
4. Iterate through each word in the list:
   - Use `re.search(r"e", i)` to check if the word contains `'e'`.
   - If **not**, append the word to `l1`.
5. Print the final filtered list.

## 🧾 Program
```py
import re

l1 = []
items = ['goal', 'new', 'user', 'sit', 'eat', 'dinner']
for i in items:
    if not re.search(r"e", i):
        l1.append(i)
print(l1)
```

![Program](images/program_02.png)

## Output
![Output](images/output_02.png)

## Result
Successfully wrote a Python program that filters out and prints all elements from a list that do not contain the letter `'e'` using regular expressions.

---

# 3. Strings-Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## 💻 Program
```py
def remove(s):
    n = int(input("Enter index to remove: "))
    a = ""
    for i in range(len(s)):
        if i != n:
            a = a + s[i]
    return a


string = input("Enter a string: ")
result = remove(string)
print("Modified string:", result)
```

![Program](images/program_03.png)

## Output
![Output](images/output_03.png)

## Result
Successfully wrote a Python program that accepts a string and removes the character at the specified index.

---

# 4. Strings-Palindrome Check in Python (Without Built-in Functions)

## 🎯 Aim
To write a Python program to check whether the string `"google"` is a **palindrome** or not, without using built-in palindrome checking functions.

## 🧠 Algorithm
1. Assign the string `"google"` to a variable.
2. Reverse the string manually using slicing (`[::-1]`).
3. Compare the original string with the reversed string.
   - If they are equal, print that the string is a palindrome.
   - Otherwise, print that it is not a palindrome.
4. Execute the program.

## 🧾 Program
```py
text = "google"
reversed_text = text[::-1]
if text == reversed_text:
    print(f'"{text}" is a palindrome')
else:
    print(f'"{text}" is not a palindrome')
```

![Program](images/program_04.png)

## Output
![Output](images/output_04.png)

## Result
Successfully wrote a Python program to check whether the string `"google"` is a **palindrome** or not without using built-in palindrome checking functions.

---

# 5. Tuple in Python: Check Element Existence

## 🎯 Aim
To write a Python program that checks if the element `'n'` and the element `8` exist within a given tuple.

## 🧠 Algorithm
1. Define a tuple `x` with some letters and numbers.
2. Use the `in` operator to check if the string `'n'` exists within the tuple.
3. Use the `in` operator to check if the integer `8` exists within the tuple.
4. Print the results.

## 🧾 Program
```py
x = ('p', 'y', 't', 'h', 'o', 'n', 3, 8, 10)
print('n' in x)
print(8 in x)
```

![Program](images/program_05.png)

## Output
![Output](images/output_05.png)

## Result
Successfully wrote a Python program that checks whether the elements `'n'` and `8` exist within a given tuple.
