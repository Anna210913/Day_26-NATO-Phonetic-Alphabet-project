# Day_26-NATO-Phonetic-Alphabet-project
This project converts any word inputted by the user into its NATO phonetic alphabet equivalent.
It uses a CSV file containing the NATO phonetic alphabet and translates each letter of a word into its corresponding code word. For example:
Input: HELLO
Output: "Hotel", "Echo", "Lima", "Lima", "Oscar"

## How the code works:
- The program reads a CSV file (nato_phonetic_alphabet.csv) using the pandas       library
- It creates a dictionary where:
    Keys = letters (A, B, C...)
    Values = NATO code words (Alpha, Bravo, Charlie...)
- The user is prompted to enter a word
- The input is converted to uppercase to match the dictionary keys
- A list comprehension is used to loop through each letter and convert it into its   phonetic equivalent
- The final result is displayed as a list of code words

## What I learned:
- Reading structured data from CSV files
- Iterating through rows using .iterrows()
- Creating dictionaries efficiently from data
- Mapping one set of values (letters) to another (code words)

This project reinforced how to combine user input with real-world datasets.
