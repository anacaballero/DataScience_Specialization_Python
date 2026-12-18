# Python Programming — Lesson 1: Foundations

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/anacaballero/DataScience_Specialization_Python/blob/main/02-python-programming/01-python-foundations.ipynb)

Open the notebook in Colab to run the examples and exercises in your browser.

Python lets us express the steps of an analysis as code we can read, run and improve. In this lesson you will work with variables, common data types, collections, conditions, loops and functions using a small learning-platform example.

## What you will be able to do

- Store and inspect values in Python.
- Choose between a list and a dictionary for a simple task.
- Use conditions and loops to process records.
- Write a function and interpret its return value.
- Handle an empty dataset and distinguish missing information from zero.

## Running the examples

Run the snippets in a Python notebook cell or save them in a file ending in `.py` and run `python filename.py` in a terminal. On some systems use `python3` or `py` instead. The examples below use only Python's standard library.

## 1. Variables and types

A variable is a name referring to a value. It makes code easier to read and lets us reuse a result.

```python
course_name = "Python for Data Science"  # str: text
enrolled = 100                           # int: integer
completion_rate = 0.62                   # float: decimal number
is_active = True                         # bool: True or False

print(course_name)
print(type(enrolled))
```

The first line prints the course name; the second prints `<class 'int'>`. The equals sign assigns a value to a name. For comparison, Python uses `==`.

```python
print(enrolled == 100)  # True: compare values
print(enrolled > 120)   # False
```

### Numbers and percentages

A rate of `0.62` corresponds to 62%. Divide the number of completed enrolments by the number of enrolments to calculate it:

```python
completed = 62
enrolled = 100
rate = completed / enrolled

print(rate)        # 0.62
print(f"{rate:.1%}")  # 62.0%
```

Division produces a decimal value. The `f` before the string allows an expression in braces; `:.1%` formats that value as a percentage with one decimal place.

**Avoid a common error:** `62 / 100` is a proportion; `62` on its own is already a percentage number. Do not multiply by 100 twice.

## 2. Strings

Strings contain text. Python can join text and make it easier to read:

```python
name = "Ana"
course = "Data Science"
message = f"{name} is studying {course}."
print(message)
```

Strings are case-sensitive: `"Python"` and `"python"` are different values. You can use `name.strip()` to remove whitespace at the beginning and end, and `name.lower()` to convert letters to lowercase. These methods return a new string; they do not change the existing value unless you assign the result.

## 3. Lists: a sequence of values

A list stores an ordered collection. This list contains study minutes for four learners:

```python
minutes = [30, 45, 0, 60]
print(minutes[0])  # 30
print(len(minutes))  # 4
minutes.append(20)
print(minutes)  # [30, 45, 0, 60, 20]
```

Indexes start at **zero**. `minutes[0]` selects the first item; `minutes[-1]` selects the last. Asking for an index that does not exist raises an `IndexError`.

```python
average = sum(minutes) / len(minutes)
print(average)  # 31.0
```

This mean is total minutes divided by the number of recorded values. It includes the zero because zero is a recorded value. It would be a mistake to treat a missing value as zero without evidence.

## 4. Dictionaries: values with labels

A dictionary maps keys to values. It is useful for describing one record:

```python
learner = {
    "name": "Ana",
    "minutes": 45,
    "completed": True,
}

print(learner["name"])       # Ana
print(learner["completed"])  # True
```

Keys make the meaning of each value explicit. Accessing a missing key with square brackets raises a `KeyError`. `learner.get("age")` instead returns `None` if the key is absent.

`None` represents the absence of a value. It is different from `0`, `False`, and an empty string. In a real dataset a missing value may have several causes; investigate before deciding how to handle it.

## 5. Conditions: make a decision

An `if` statement executes code only when its condition is true. Indentation defines the block belonging to the condition.

```python
study_minutes = 45

if study_minutes >= 30:
    print("Study goal reached")
else:
    print("Study goal not reached")
```

Here, `>=` means “greater than or equal to”, so exactly 30 minutes also reaches the goal. Conditions can be combined with `and`, `or` and `not`.

```python
has_enrolled = True
has_completed = False

if has_enrolled and not has_completed:
    print("Enrolled and not yet completed")
```

A condition does not explain *why* something happened. It only applies the rule we wrote.

## 6. Loops: repeat a task

Suppose each dictionary represents one enrolment. A loop visits each record in turn:

```python
enrolments = [
    {"name": "Ana", "completed": True},
    {"name": "Leo", "completed": False},
    {"name": "Mia", "completed": True},
]

for row in enrolments:
    print(row["name"], row["completed"])
```

`row` refers to each dictionary in sequence. We can combine the loop with a condition and a counter:

```python
completed_count = 0

for row in enrolments:
    if row["completed"]:
        completed_count += 1

print(completed_count)  # 2
```

`+= 1` means “add one to the current value”. This example assumes that every record contains a valid Boolean completion value. Real data needs validation.

## 7. Functions: give a reusable task a name

A function groups a task so it can be used with different inputs.

```python
def completion_rate(completed, total):
    """Return a proportion, or None when no enrolments exist."""
    if total == 0:
        return None
    return completed / total

rate = completion_rate(2, 3)
print(f"{rate:.1%}")  # 66.7%
print(completion_rate(0, 0))  # None
```

- `def` defines the function; `completed` and `total` are parameters.
- The indented string describes what the function returns.
- `return` gives the result back to the caller. It also ends that function call.
- `None` represents an undefined rate when the denominator is zero. It does **not** mean a 0% completion rate.

This small function assumes non-negative counts and that completed is no greater than total. In production code, validate these assumptions or document them clearly.

### Print versus return

`print(rate)` displays a value; `return rate` passes it back so another part of the program can use it in a calculation, chart or report.

## 8. Worked example: summarise enrolments

```python
def summarise_completion(records):
    """Summarise records with valid Boolean completion values."""
    known = [row for row in records if isinstance(row.get("completed"), bool)]
    completed = sum(row["completed"] for row in known)
    total_known = len(known)

    return {
        "records": len(records),
        "known": total_known,
        "unknown": len(records) - total_known,
        "completed": completed,
        "rate": completed / total_known if total_known else None,
    }


records = [
    {"name": "Ana", "completed": True},
    {"name": "Leo", "completed": False},
    {"name": "Mia", "completed": True},
    {"name": "Sam", "completed": None},
]

summary = summarise_completion(records)
print(summary)
if summary["rate"] is not None:
    print(f"Completion among known records: {summary['rate']:.1%}")
```

The output is:

```text
{'records': 4, 'known': 3, 'unknown': 1, 'completed': 2, 'rate': 0.6666666666666666}
Completion among known records: 66.7%
```

The list comprehension builds a list of records whose completion status is a Boolean. `isinstance(..., bool)` checks the type; this avoids silently counting text such as `"False"` as a true value. We divide two completed records by the three records with known status, and report the one unknown record separately. This is a rate **among known records**, not necessarily among all enrolments.

## 9. Practice

Try the exercises before opening the answers.

1. Store the integer `40` in a variable named `completed` and `80` in `total`. Print the completion rate as a percentage.
2. Given `scores = [10, 15, 20]`, print its first value and calculate its mean.
3. Write an `if` statement that prints `"Pass"` when `score` is at least 50 and `"Try again"` otherwise.
4. Write a function that returns the number of minutes given a number of hours. Test it with 1.5 hours.
5. In the worked example, what would the completion rate be if Sam's status became `False`? What does its denominator represent?
6. What should the summary return for a list with no records? Why is a rate of 0% misleading in that case?

<details>
<summary>Suggested answers</summary>

**1.**
```python
completed = 40
total = 80
print(f"{completed / total:.0%}")  # 50%
```

**2.**
```python
scores = [10, 15, 20]
print(scores[0])  # 10
print(sum(scores) / len(scores))  # 15.0
```

**3.**
```python
score = 50
if score >= 50:
    print("Pass")
else:
    print("Try again")
```

**4.**
```python
def hours_to_minutes(hours):
    return hours * 60

print(hours_to_minutes(1.5))  # 90.0
```

**5.** Two of four known enrolments completed: **50%**. The denominator is all four records with a known completion status.

**6.** The function returns zero records, zero known, zero unknown, zero completed and `None` for the rate. Zero per cent would suggest a defined proportion of non-completers, but no enrolments exist to provide a denominator.

</details>

## Key points

Values have types; collections organise them; conditions and loops control a workflow; and functions make tasks reusable. Always check what your data represents before interpreting the result.
