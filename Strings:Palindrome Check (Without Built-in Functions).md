# Strings-Palindrome Check in Python (Without Built-in Functions)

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
