# Lab Reflection: Unit 8 Lab 1 - Git Version Control + Debugging (BuggyProgram)

## Student Name
Alexander Cole DuLaney.

## GitHub Repository URL
Paste your GitHub repository URL here.
https://github.com/charomoro3-boop/cmsc115_unit8_lab1
---

# Commit 1: Initial Commit

## What did you include in this commit?
- The original code with no modifications

## What was the purpose of this commit?
- To have an original version of the code to
return to in case an attempted fix causes
more issues.

---

# Commit 2: Task 1 (getGrade)

## Which tests in Task1Test were failing before your fix?
- The ones for Exceeding and Meeting for testGrades,
- 90 and 80 exactly for testEdges

## What was the issue in the code?
- The strings for the first two conditionals
were reversed.
- The code only used > signs, couldn't account for being
on the number at all.

## What change did you make to fix it?
- Swapped the strings for the first two conditionals
- Added an = sign to the > to account for 90 and 80.

## How did the tests help guide your fix?
- It have me an idea of the actual issue, making it easier
to realize both sets of mistakes quickly

---

# Commit 3: Task 2 (sumEvenNumbers)

## Which tests in Task2Test were failing before your fix?
- Every single one

## What was the issue in the code?
- It had the initial sum before the ints as 1
instead of 0.

## What change did you make to fix it?
- Changed the 1 to the appropriate 0

## How did the tests help guide your fix?
- It helped me realize that the code needed no other changes
after testing with just that correction, saving time.

---

# Commit 4: Task 3 (sumRange)

## Which tests in Task3Test were failing before your fix?
- testSumRangeReverseOrder was the one that failed

## What was the issue in the code?
- The code was not built to work with start being more than end
to it would output 0

## What change did you make to fix it?
- I made a loop with i initialized as end, that goes until it is equal
to start.

## How did the tests help guide your fix?
- It gave me a way to figure out which potential
solution would actually work in practice

---

# Overall Reflection

## Which task was the easiest to fix? Why?
- Task1, it was the most obvious on a first glance

## Which task was the most difficult? Why?
- Task3, it took a few iterations to figure out how
I could achieve the correct result

## How did Git help you track your progress through the debugging process?
- It let me cross off the different fixes as I made them,
making it easier to remember that it all worked. It also gave a safety 
net if a change made another line of code fail

## Why is it important to make small, frequent commits when debugging code?
- It make sure you have something to come back to in event of a crash,
issue, or even just for future reference

## What did you learn about using JUnit tests to guide debugging?
- They are very useful, though you need to read the test file itself
to understand it fully.

---

# Commit 5: Final Reflection

## What did you complete or update before making this final commit?
- All 3 methods in BuggyProgram, and this Readme file

## Why is it useful to document your work after completing a programming task?
- To know what you were thinking when writing your code to understand it later.