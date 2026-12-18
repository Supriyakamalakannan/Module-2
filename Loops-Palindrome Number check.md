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
<img width="1267" height="338" alt="Screenshot 2026-12-18 134407" src="https://github.com/user-attachments/assets/f3fcf792-4a74-4fa1-80ff-6e779e2f9332" />

## Output
<img width="1265" height="308" alt="Screenshot 2026-12-18 134418" src="https://github.com/user-attachments/assets/6da768ad-3422-4a20-bcb2-7fb31493ca2e" />

## Result
