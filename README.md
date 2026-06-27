# Madlibs-generator

## Description
This is a simple Python project that creates a fun story by asking the user to fill in missing words. The program reads a story from a text file, replaces placeholders with the user's input, and prints the completed story.

## Features
- Reads a story from a text file (`story.txt`)
- Detects placeholders enclosed in `< >`
- Prompts the user to enter words for each placeholder
- Replaces placeholders with the user's answers
- Displays the completed story

## Requirements
- Python 3.x
- A `story.txt` file containing placeholders like `<noun>`, `<verb>`, `<adjective>`

## How to Run
1. Save the Python code as `mad_libs.py`.
2. Create a `story.txt` file with placeholders.
3. Open a terminal or command prompt.
4. Run the program:
   ```bash
   python mad_libs.py
   ```
5. Enter the requested words and enjoy the completed story.

## Example

### story.txt
```
Today I went to the <place> and saw a <animal>. It was very <adjective>.
```

### Output
```
Enter a word for <place>: zoo
Enter a word for <animal>: lion
Enter a word for <adjective>: funny

Today I went to the zoo and saw a lion. It was very funny.
```
