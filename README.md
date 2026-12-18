#  Python Data Structures – Strings & Tuples

## 📌 Project Overview

### 🎯 Objective

Build a strong foundation in Python's core data structures, strings and tuples, which are the base for cleaning and analysing data later with Pandas, SQL and Power BI.

### 📖 Scope

The project covers the full workflow of working with text and fixed collections of values:

- Taking input from the user and building a message with string concatenation.
- Extracting parts of a string using indexing and slicing.
- Transforming text with built-in string methods.
- Creating, combining, repeating and accessing elements in tuples.

### 🛠️ Tools Used

- Google Colab Notebook

### 🏆 Outcome

Every task is solved with clean, commented code, and the actual output is shown beside it, so the logic is easy to follow and verify.

---

## 📚 Project Modules

| 🧵 Strings                    | 📦 Tuples                              |
| ----------------------------- | -------------------------------------- |
| Concatenation with user input | Creating and joining tuples            |
| Indexing and slicing          | Repeating elements                     |
| Built-in string methods       | Accessing single and multiple elements |

---

## 🧰 Skills Demonstrated

| Skill             | Where it is used                                                       |
| ----------------- | ---------------------------------------------------------------------- |
| 🔹 User Input     | `input()` to build a personalised greeting                             |
| 🔹 Operators      | `+` to join strings and tuples, `*` to repeat a tuple                  |
| 🔹 Indexing       | Positive and negative indexes (`[0]`, `[-1]`, `[2]`)                   |
| 🔹 Slicing        | `[:5]`, `[-11:]`, `[::-1]` and `[start:stop]`                          |
| 🔹 String Methods | `upper()`, `lower()`, `capitalize()`, `count()`, `replace()`, `find()` |
| 🔹 Immutability   | Understanding that strings and tuples are never changed in place       |

---

# 🧵 Part 1: Strings

## 1️⃣ String Concatenation

Three pieces of text are joined step by step into one message.

```mermaid
flowchart LR
    A["'Hello '"] --> D(("+"))
    B["name from input()"] --> D
    D --> E["Greeting"]
    E --> F(("+"))
    C["', welcome to Python programming'"] --> F
    F --> G["Full_string"]
    style A fill:#dbeafe,stroke:#2563eb,color:#000
    style B fill:#fef3c7,stroke:#d97706,color:#000
    style C fill:#dcfce7,stroke:#16a34a,color:#000
    style G fill:#f3e8ff,stroke:#7c3aed,color:#000
```

```python
String1 = "Hello "
String2 = input("Enter your name: ")
Greeting = String1 + String2
print(Greeting)

String3 = ", welcome to Python programming"
Full_string = Greeting + String3
print(Full_string)
```

**Output**

```text
Enter your name: Moni
Hello Moni
Hello Moni, welcome to Python programming
```

---

## 2️⃣ String Slicing and Indexing

Every character has a position. Here is the final string with its index numbers:

```text
 H  e  l  l  o     M  o  n  i  ,     w  e  l  c  o  m  e     t  o     P  y  t  h  o  n     p  r  o  g  r  a  m  m  i  n  g
 0  1  2  3  4  5  6  7  8  9  10 11 12 13 14 15 16 17 18 19 20 21 22 23 24 25 26 27 28 29 30 31 32 33 34 35 36 37 38 39 40
```

```python
print(Full_string[0])                       # a. first character
print(Full_string[-1])                      # b. last character
print(Full_string[:5])                      # c. first 5 characters
print(Full_string[-11:])                    # d. last 11 characters
print(Full_string[::-1])                    # e. reversed string

start = Full_string.find("Python")          # f. find where "Python" begins
print(Full_string[start:start + 6])         #    slice exactly 6 characters
```

### 📊 Results

| Task                  | Code                 | Output                                      |
| --------------------- | -------------------- | ------------------------------------------- |
| a. First character    | `Full_string[0]`     | `H`                                         |
| b. Last character     | `Full_string[-1]`    | `g`                                         |
| c. First 5 characters | `Full_string[:5]`    | `Hello`                                     |
| d. Last 11 characters | `Full_string[-11:]`  | `programming`                               |
| e. Reverse            | `Full_string[::-1]`  | `gnimmargorp nohtyP ot emoclew ,inoM olleH` |
| f. The word "Python"  | `Full_string[23:29]` | `Python`                                    |

> 💡 **Tip:** In `[start:stop]`, the `stop` index is **not included**. That is why "Python" (6 letters, starting at index 23) ends at `29`, not `28`.

---

## 3️⃣ String Methods

Working on `strM = "Python beginner tutorial"`:

```python
strM = "Python beginner tutorial"

print(strM.upper())                                # a. uppercase
print(strM.lower())                                # b. lowercase
print(strM.lower().capitalize())                   # c. back to the original form
print(strM.count("t"))                             # d. occurrences of 't'
print(strM.replace("Python", "Machine Learning"))  # e. replace a word
```

### 📊 Results

| Task              | Method         | Output                               |
| ----------------- | -------------- | ------------------------------------ |
| a. Uppercase      | `upper()`      | `PYTHON BEGINNER TUTORIAL`           |
| b. Lowercase      | `lower()`      | `python beginner tutorial`           |
| c. Capitalize     | `capitalize()` | `Python beginner tutorial`           |
| d. Count of `'t'` | `count("t")`   | `3`                                  |
| e. Replace        | `replace()`    | `Machine Learning beginner tutorial` |

> 🔍 The letter `t` appears once in **Python** and twice in **tutorial**, so the count is 3. The search is case-sensitive.

---

# 📦 Part 2: Tuples

```python
tuple1 = (10, 20, 30)
tuple2 = (40, 50, 60)

t_combine = tuple1 + tuple2     # a. concatenate
print(t_combine)
print(t_combine * 3)            # b. repeat 3 times
print(t_combine[2])             # c. 3rd element
print(t_combine[:3])            # d. first three elements
print(t_combine[-3:])           # e. last three elements
```

### 📊 Results

| Task              | Code              | Output                                                                     |
| ----------------- | ----------------- | -------------------------------------------------------------------------- |
| a. Concatenate    | `tuple1 + tuple2` | `(10, 20, 30, 40, 50, 60)`                                                 |
| b. Repeat 3 times | `t_combine * 3`   | `(10, 20, 30, 40, 50, 60, 10, 20, 30, 40, 50, 60, 10, 20, 30, 40, 50, 60)` |
| c. 3rd element    | `t_combine[2]`    | `30`                                                                       |
| d. First three    | `t_combine[:3]`   | `(10, 20, 30)`                                                             |
| e. Last three     | `t_combine[-3:]`  | `(40, 50, 60)`                                                             |

---

## 🐞 Challenges I Faced and How I Solved Them

| Problem                                             | What I learned                                                                                                                                        |
| --------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| The greeting printed as `HelloMoni`                 | Spaces matter. I changed `"Hello"` to `"Hello "` so the space is part of the string.                                                                  |
| Slicing "Python" gave `python ` with an extra space | The range was one character too long. Using `find()` to get the start position and slicing exactly 6 characters is safer than guessing index numbers. |
| Capitalize looked like it did nothing               | `capitalize()` makes the first letter uppercase and the rest lowercase, so on this sentence it gives back the original form.                          |
| Index 3 is not the "3rd" element                    | Python counts from `0`, so the 3rd element is at index `2`.                                                                                           |

---

## 🧠 Key Takeaways

- ✅ Strings and tuples are **immutable**. Methods and slices return new values and never change the original.
- ✅ Slicing follows `[start:stop:step]`, and the `stop` index is excluded.
- ✅ Negative indexes count from the end (`-1` is the last item).
- ✅ `+` joins sequences and `*` repeats them.

---

## 📁 Repository Structure

```text
📦 Python-Strings-and-Tuples
 ┣ 📓 Python_Strings_and_Tuples.ipynb   ← Google Colab notebook with all solutions
 ┗ 📄 README.md                         ← Project documentation
```

---

## 👩‍💻 About Me

**Monisha**

🎯 Aspiring Data Analyst

📊 Excel | SQL | Power BI | Python

*Learning one concept at a time, and documenting every step.*

render.vercel.app/api?type=waving\&color=gradient\&customColorList=6,11,20\&height=100\&section=footer)" alt="footer"/>
\</p>
