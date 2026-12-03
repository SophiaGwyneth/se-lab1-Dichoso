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

- What I changed: I did not change anything, I let AI identify the error but I am trying to understand what changed in the code.
