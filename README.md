# Password-Generator
This is a simple password generator built with python. The program creates a random, secure password based on how many letters, symbols and numbers the user wants.

## The program asks the user for:
- How many letters they want in the password
- How many symbols they want
- How many numbers they want

## How the program works:
- The program stores lists of:
  Letters (A-Z, a-z)
  Numbers (0, 9)
  Symbols (!,@,#,$,%,*, etc.)
- It asks the user how many of each type of character they want
- It randomly selects:
  The chosen number of letters
  The chosen number of symbols
  The chosen number of numbers
- All characters are added into a list
- The list is shuffled using random.shuffle() so the password is in random order
- The characters are joined together in a single string
- The finl password is displayed to the user

## What I learnt:
- How to use lists to store groups of characters
- How to use random.choice() to pick random items from a list
- How to use random.shuffle() to mix items in a list
- How to build a string step by step using a loop
- How to combine user input with program logic
