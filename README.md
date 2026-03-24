# Password-Strength-Detector
This is project that checks the strength of a password. The program analyses different password features such as length, numbers, and special characters and then classifies the password as Weak, Medium, or Strong. This project demonstrates basic concepts of Python programming, loops, conditions, and string handling.
1. Overview<br>
This is a Python program that helps users check the strength of their password.<br>
The program asks the user to enter a password and then analyzes it based on its length, numbers, and special characters. The result is displayed in the terminal.<br>

2. Structure<br>
The program uses simple Python logic:<br>
-input() – Takes the password from the user<br>
-len() – Calculates the length of the password<br>
-for loop – Checks each character in the password<br>
-isdigit() – Detects numbers<br>
-if conditions – Determines the password strength<br>

3. Rules Used<br>
The password strength is determined using these rules:<br>
-Strong Password<br>
  Length ≥ 8 characters<br>
  Contains at least one number<br>
  Contains at least one special character<br>
-Medium Password<br>
  Length ≥ 6 characters<br>
  Contains at least one number<br>
-Weak Password<br>
  Does not satisfy the above conditions<br>

4. How It Works<br>
User runs the program<br>
The program asks the user to enter a password<br>
Each character of the password is checked<br>
The program detects numbers and symbols<br>
Based on the rules, the program prints the password strength<br>

5. Limitations<br>
Only checks a few special characters (!@#$%^&*)<br>
Does not check uppercase or lowercase letters<br>
Works only in the terminal<br>
No password storage or security encryption<br>
