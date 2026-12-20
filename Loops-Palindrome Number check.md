## Loops in Python: Palindrome Number Checker

## 🎯 Aim
To write a Python program that checks whether a given number is a **palindrome** using loops.

## 🧠 Algorithm
1. Get input from the user and assign it to a variable `num`.
2. Assign the value of `num` to a temporary variable `temp`.
3. Initialize a variable `rev` to 0 (used to store the reversed number).
4. Use a `while` loop to reverse the digits:
   - While `temp > 0`:
     - `rev = (10 * rev) + temp % 10`
     - `temp = temp // 10`
5. After the loop, compare `rev` with `num`:
   - If equal, print that the number is a palindrome.
   - Else, print that it is not a palindrome.

## 🧾 Program
<img width="452" height="398" alt="m2 5" src="https://github.com/user-attachments/assets/5e0658ca-2b31-4018-8cde-17141f652281" />

## Output
<img width="466" height="186" alt="m2 5o" src="https://github.com/user-attachments/assets/0264ad68-24bc-4663-9600-0c380697ce56" />

## Result
Successfully wrote a Python program that checks whether a given number is a **palindrome** using loops.
