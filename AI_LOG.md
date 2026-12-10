# AI Usage Log

## Entry 1 - Week 1 Lab
- Tool: GitHub Copilot Chat
- What I asked: I asked the AI to write me a Python function average(grades) that returns the average of a list of numbers.
- What it gave me:

```
def average(grades):
     return sum(grades) / len(grades)
```
- What was wrong or missing: 

```
if not grades:
        return 0
```
- How I checked it: I only asked the AI to what could be the error in `test_grades.py` and check if the list is empty and if it is, it should return 0. 

- What I changed: I added the `if not grades: return 0 ` statement to `grades.py` after using AI to help spot the error, and I reviewed the code to make sure I understand it.