# Day-76-Check-Substring

Day 76/100 - Python Program to Check if the Substring is Present in the Given String

# Check Substring Presence

A program to dynamically scan a user-provided string and determine whether a specific sequence of characters (a substring) exists within it.

## 📝 Description

This program analyzes a main body of text inputted by the user to find out if a smaller, specific target string is contained inside it.

The logic is efficiently handled within the `check_substring(main_string, substring)` function. Instead of relying on manual iteration or complex search algorithms, the script leverages Python's built-in membership operator: `in`. The condition `if substring in main_string:` instantly evaluates to `True` if the exact sequence of characters exists anywhere within the main string, and `False` if it does not. The driver code accepts both inputs from the user, calls the function, and uses an `if/else` block with f-strings to print a cleanly formatted result based on the boolean return value.

---

## 🎯 Problem Statement

### Input:

* **Input 1:** A string of text representing the `main_string` provided via the terminal prompt.


* **Input 2:** A string of text representing the `substring` to search for.



### Output:

* If found: A formatted string stating: "The substring '[substring]' is present in the main string.".


* If not found: A formatted string stating: "The substring '[substring]' is not present in the main string.".



### Rules:

1. The program must prompt the user for two separate string inputs.


2. The core search logic must be encapsulated in a function named `check_substring(main_string, substring)`.


3. The function must utilize the `in` keyword to evaluate the presence of the substring.


4. The function must return a boolean value (`True` or `False`).


5. The driver code must capture the return value and print the appropriate statement to the console.



---

## 💡 Examples

### Example 1 (Standard Word Match)

**Input:**

```text
Hello World
World

```

**Output:**

```text
The substring 'World' is present in the main string.

```

**Explanation:** The exact sequence of characters "World" perfectly matches a section within the main string, so the `in` operator evaluates to `True`.

### Example 2 (Case Sensitivity)

**Input:**

```text
Python Programming
python

```

**Output:**

```text
The substring 'python' is not present in the main string.

```

**Explanation:** Python's `in` operator is strictly case-sensitive. Because the main string contains a capital 'P' and the substring search uses a lowercase 'p', it is not considered a match, returning `False`.

### Example 3 (Partial Word Match)

**Input:**

```text
developer
op

```

**Output:**

```text
The substring 'op' is present in the main string.

```

**Explanation:** The substring does not have to be an entire word. The consecutive character sequence "op" exists right in the middle of the word "developer", so it is successfully found.

---

## 🚀 How to Use

1. **Clone this repository** (or save the script as "Day 76.py").

```bash
git clone https://github.com/adiaryaz/Day-76-Check-Substring.git
cd check-substring

```

2. **Run the program**:

```bash
python "Day 76.py"

```

Enter your main text first, followed by the specific text you want to search for, to instantly see if it is present!
