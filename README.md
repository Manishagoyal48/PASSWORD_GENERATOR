# PASSWORD_GENERATOR
🔐 Python Password Generator
A simple, interactive command-line password generator using Python. It supports user-defined length, and mixes letters, numbers, and symbols for password creation.

🧾 Features
Uses random.choice to pick characters from combined pools:

Lowercase & uppercase letters (a–z, A–Z)

Digits (0–9)

Symbols (@, #)

Handles invalid input by checking if the password length is numeric

Prints a friendly welcome and instructions

📦 What the Script Does
Greets the user and asks for password length.

Validates input with .isdigit() before converting to int.

Builds the character pool (letters + numbers + symbols).

Constructs the password by selecting random characters in a loop.

Prints the generated password or an error message for invalid input.
