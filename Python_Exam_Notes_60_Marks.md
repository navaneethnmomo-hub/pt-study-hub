# Python Programming and Problem Solving (1131): Exam Notes

Four chapters, 15 marks each, 60 marks in all. Paper pattern: Part A 8 x 1 mark, Part B 8 x 3 marks (answer any two per chapter), Part C 4 x 7 marks (one of two per chapter).

## Problem Solving and Python Fundamentals (Chapter 1 · 15 marks)

The exam map for this chapter: 2 marks from Part A, 6 marks from Part B and 7 marks from Part C. The chapter covers how a problem becomes a program (algorithms, flowcharts and the development cycle) and the basics of Python (variables, data types, conversion, operators, input and output).

### Exam map: how the 15 marks of this chapter are set

- Part A (2 marks): two one-mark questions. Write the exact term, value or symbol that is asked. Typical questions: the names of two IDEs, the return type of input(), the keyword used to define a function, the symbol of a comment.
- Part B (6 marks): answer any two of three three-mark questions. Typical topics: flowchart symbols and their use, the purpose of comments, why type conversion is needed with an example.
- Part C (7 marks): answer one of two seven-mark questions. Typical topics: the program development cycle with a neat diagram, or the Python operators grouped by type with their symbols.
- Scoring plan: 2 + 6 + 7 = 15 marks. Full marks come from exact technical words, a labelled diagram, a correct syntax box and an example with its output.

### Problem solving: the first step

- Problem solving means understanding a task clearly and then finding a step-by-step method that a computer can carry out.
- Before any code is written, answer three questions: (1) what must the software do (the functional requirement)? (2) who will use it, and how? (3) what inputs are available and what output is expected?
- Non-functional requirements describe the constraints on the solution, such as speed, ease of use and compatibility with other systems.
- Worked problem: find the simple interest on a loan. Input: principal P, rate R (percent per year), time T (years). Output: interest SI. Process: SI = P x R x T / 100.

### Algorithmic and heuristic methods (compare them in the exam)

```
Comparison table
Basis              Algorithmic method                 Heuristic method
Approach           fixed, precise, ordered steps      rules of thumb, exploration
Result             correct and optimal                good, not always the best
Repeatability      same answer for the same input     may differ between runs
Proof              correctness can be proved          cannot be proved in general
Speed/precision    exact, may be slow on hard problems fast, gives up some precision
Typical examples   sorting, searching, simple interest route shortcuts, antivirus pattern scans, chess engines
```

- Write one example for each method in the exam. For the algorithmic method use a precise task such as sorting a list. For the heuristic method use a task where a good answer is enough, such as a navigation app choosing a quick route.

### Program development cycle: the five stages (Part C favourite)

- Stage 1 - Problem analysis: understand the problem, list the inputs, the processing and the outputs, and note the functional and non-functional requirements.
- Stage 2 - Design: plan the solution in plain steps (an algorithm, often in pseudocode) and draw a flowchart. The design does not depend on any programming language.
- Stage 3 - Coding: translate the design into a Python program, following the design exactly. Use meaningful variable names and comments.
- Stage 4 - Testing and debugging: run the program with normal, boundary and invalid inputs. A difference between the expected and the actual output is a bug. Finding and fixing the bug is debugging.
- Stage 5 - Documentation and maintenance: record what the program does, how it works and how to use it (a docstring is one form). Maintenance means fixing faults, improving performance and adding features later.
- If a later stage reveals a flaw, go back to the earlier stage that caused it. The cycle is not a straight line.
```
Diagram of the program development cycle (draw this in the exam and label each box)
  +-----------------------+
  | 1. Problem analysis   |
  +-----------+-----------+
              |
              v
  +-----------------------+
  | 2. Design             |
  |    (algorithm,        |
  |     flowchart)        |
  +-----------+-----------+
              |
              v
  +-----------------------+
  | 3. Coding (Python)    |
  +-----------+-----------+
              |
              v
  +-----------------------+
  | 4. Testing and        |
  |    debugging          |
  +-----------+-----------+
              |
              v
  +-----------------------+
  | 5. Documentation and  |
  |    maintenance        |
  +-----------------------+
  (return to an earlier stage whenever a fault is found)
```

- Worked cycle for simple interest: analysis (inputs P, R, T; output SI); design (algorithm and flowchart); coding (the Python program in the Worked programs section); testing (P = 1000, R = 5, T = 2 must give 100.0); documentation (a comment or docstring at the top).

### Algorithms: definition, properties and standard format

- An algorithm is a finite, ordered set of unambiguous, executable steps that solves a specific problem or completes a specific task.
- Five properties to name in the exam: Finiteness (it ends after a finite number of steps); Definiteness (every step is precise); Input (zero or more well-defined inputs); Output (one or more well-defined outputs); Effectiveness (every step can be done exactly in a finite time).
```
Standard format 1: simple interest
Algorithm : Simple interest
Input     : P (principal), R (rate in percent), T (time in years)
Output    : SI (simple interest)
Step 1: Start
Step 2: Read P, R, T
Step 3: SI = (P * R * T) / 100
Step 4: Print SI
Step 5: Stop
```

```
Standard format 2: decision (odd or even)
Algorithm : Odd or even
Input     : n
Output    : the word Even or Odd
Step 1: Start
Step 2: Read n
Step 3: r = n modulo 2
Step 4: If r is 0, print Even; otherwise print Odd
Step 5: Stop
```

```
Standard format 3: largest of three numbers
Algorithm : Largest of three
Input     : a, b, c
Output    : largest
Step 1: Start
Step 2: Read a, b, c
Step 3: If a > b and a > c, set largest = a
Step 4: Otherwise, if b > c, set largest = b
Step 5: Otherwise, set largest = c
Step 6: Print largest
Step 7: Stop
```


### Flowcharts: symbols, meaning and standard conventions

```
Flowchart symbols (learn the shape, the name and the use)
Symbol           Shape               Use in the flowchart
Start / Stop     oval (terminal)     begins or ends the chart
Process          rectangle           calculation or assignment
Input / Output   parallelogram       read data or display data
Decision         diamond             a condition with labelled exits
Flow line        arrow               direction of control
Connector        small circle        joins parts of a large chart
```

- Conventions to follow: flow goes top to bottom and left to right; exactly one Start and at least one Stop; each decision has labelled exits (Yes/No or True/False); no arrow is left dangling; use connectors for a very large chart.
```
Example flowchart 1: simple interest
        ( START )
            |
            v
   / Read P, R, T /          <- input (parallelogram)
            |
            v
   [ SI = P * R * T / 100 ]  <- process (rectangle)
            |
            v
   / Print SI /              <- output (parallelogram)
            |
            v
        ( STOP )
```

```
Example flowchart 2: odd or even (decision)
           ( START )
               |
               v
        / Read number n /
               |
               v
        [ r = n % 2 ]
               |
               v
        < r == 0 ? >          <- decision (diamond)
          |Yes        |No
          v            v
  / Print "Even" /  / Print "Odd" /
          |            |
          +-----+------+
                |
                v
           ( STOP )
```


### Comments and documentation

```
Syntax of comments
# single-line comment: everything after # on the line is ignored
"""Multi-line comment, or docstring:
placed at the start of a module, function or class."""
```

- Why comments matter: they explain the logic to a human reader, they help the programmer returning to the code months later, and they let you switch off a line temporarily while testing.
```
Comment example
total = 1000 * 5 / 100  # interest for one year, in rupees
print(total)
Output:
50.0
```


### Type conversion (a 3-mark favourite)

- Type conversion changes a value from one data type to another. It is needed because input() always returns text, and arithmetic needs numbers. Mixing text and numbers without conversion causes an error.
- Implicit conversion: Python changes the smaller type automatically when no information is lost.
```
Implicit conversion: an int becomes a float
print(5 + 2.5)
print(type(5 + 2.5))
Output:
7.5
<class 'float'>
```

```
Explicit conversion (casting) with the built-in functions
Function    Converts to          Example          Result
int(x)      whole number         int("25")        25
float(x)    decimal number       float("3.14")    3.14
str(x)      text                 str(100)         "100"
bool(x)     True or False        bool(0)          False
```

```
Explicit conversion in use
print(int("25") + 5)
print(float("3.14") * 2)
print(str(100) + "!")
print(bool(0), bool("a"))
Output:
30
6.28
100!
False True
```

```
Why conversion is needed: text plus a number
age = "20"  # the text input() returns when the user types 20
print(age + 1)
Error:
TypeError: can only concatenate str (not "int") to str
```

```
A text that is not a whole number cannot be converted
int("3.5")
Error:
ValueError: invalid literal for int() with base 10: '3.5'
```


### Variables, keywords and identifiers

- A variable is a named memory location that holds a value. It is created the moment a value is first assigned with the = operator. Python needs no separate declaration, and the type is decided by the value (dynamic typing).
```
Syntax of assignment
variable_name = value
# examples:
age = 20
name = "Anu"
pi = 3.14
```

```
Rules for identifiers (variable names)
1. Start with a letter (a-z, A-Z) or an underscore (_), never a digit.
2. Use only letters, digits and underscores. No spaces, hyphens or symbols.
3. Names are case-sensitive: age, Age and AGE are three different variables.
4. A name cannot be a keyword.
5. Choose meaningful names, for example total_marks rather than tm.
```

```
Valid and invalid names
Name         Valid?   Reason
total_1      yes      letters, digits and underscore
_count       yes      may start with an underscore
Marks        yes      case-sensitive; different from marks
2nd_value    no       starts with a digit
my-name      no       hyphen is not allowed
class        no       a keyword
```

```
The keywords of Python (keyword.kwlist)
False None True and as assert async await break class continue def del elif else except finally for from global if import in is lambda nonlocal not or pass raise return try while with yield
Number of keywords: 35. match and case are soft keywords (Python 3.10 and later). They are allowed as names outside match-case, but avoid them.
```


### Literals and the basic data types

- A literal is a fixed value written directly in the code. The main data types are int, float, complex, bool, str and NoneType. The built-in type() function returns the type of a value.
```
Data types with type()
print(type(10))
print(type(3.5))
print(type(3 + 4j))
print(type(True))
print(type("Python"))
print(type(None))
Output:
<class 'int'>
<class 'float'>
<class 'complex'>
<class 'bool'>
<class 'str'>
<class 'NoneType'>
```

```
Data types table
Type        Meaning                              Example
int         whole number, unlimited size          x = 25
float       number with a decimal point           x = 25.6
complex     real part plus imaginary part         x = 3 + 4j
bool        True or False                         flag = True
str         text (Unicode characters)             name = "Python"
NoneType    the absence of a value                result = None
```

- Remember: bool is a kind of int in Python, so True behaves as 1 and False as 0 in arithmetic. Integers in Python have no fixed size limit.

### Operators (a Part C favourite): all the types with their symbols

```
Arithmetic operators with a = 10 and b = 3
a = 10
b = 3
print(a + b, a - b, a * b)
print(a / b)
print(a // b, a % b, a ** b)
Output:
13 7 30
3.3333333333333335
3 1 1000
```

```
Arithmetic operators
Symbol  Name             Example (a = 10, b = 3)   Result
+       addition         a + b                     13
-       subtraction      a - b                     7
*       multiplication   a * b                     30
/       true division    a / b                     3.3333333333333335
//      floor division   a // b                    3
%       remainder        a % b                     1
**      power            a ** b                    1000
```

```
Assignment operators (x op= y means x = x op y)
Symbol   Example    Same as
=        x = 5      x = 5
+=       x += 3     x = x + 3
-=       x -= 3     x = x - 3
*=       x *= 3     x = x * 3
/=       x /= 3     x = x / 3
//=      x //= 3    x = x // 3
%=       x %= 3     x = x % 3
**=      x **= 3    x = x ** 3
```

```
Comparison operators (they return True or False)
a = 10
b = 3
print(a == b, a != b)
print(a > b, a < b)
print(a >= 10, b <= 2)
Output:
False True
True False
True False
```

```
Logical operators (truth table)
A       B       A and B   A or B   not A
True    True    True      True      False
True    False   False     True      False
False   True    False     True      True
False   False   False     False     True
```

```
Logical operators in use
print((5 > 2) and (3 > 7))
print((5 > 2) or (3 > 7))
print(not (5 > 2))
Output:
False
True
False
```

```
Identity and membership operators
a = [1, 2]
b = [1, 2]
print(a == b, a is b)
print("P" in "Python", 5 not in [1, 2, 3])
Output:
True False
True True
```

```
Bitwise operators with 6 and 3 (work on the binary digits)
print(6 & 3, 6 | 3, 6 ^ 3)
print(~6, 6 << 1, 6 >> 1)
Output:
2 7 5
-7 12 3
```

```
Operator precedence (highest first; use brackets to be safe)
1  ( )                  brackets
2  **                     power
3  unary + - ~            sign, bitwise NOT
4  * / // %               multiplication and division
5  + -                    addition and subtraction
6  << >>                  shifts
7  &                      bitwise AND
8  ^                      bitwise XOR
9  |                      bitwise OR
10 == != > < >= <= in is  comparisons and membership
11 not                    logical NOT
12 and                    logical AND
13 or                     logical OR
```


### Input, output and f-strings

```
Syntax
variable = input(prompt)          # always returns a str
print(value1, value2, sep=" ", end="\n")
f"text {variable} text {expression:format}"
```

- input() waits for the user to type something and returns it as text. To use it as a number, convert it: age = int(input('Age: ')).
```
print() with sep and end
print("a", "b", "c", sep="-")
print("Hello", end="!")
print()
print("next line")
Output:
a-b-c
Hello!
next line
```

```
f-strings: values inside text, and a format specification
name = "Anu"
age = 20
print(f"{name} is {age} years old.")
pi = 3.14159
print(f"{pi:.2f}")
Output:
Anu is 20 years old.
3.14
```


### Worked programs (model answers you can copy into the exam)

```
Program 1: simple interest (input, process, output)
p = float(input("Enter principal: "))
r = float(input("Enter rate: "))
t = float(input("Enter time in years: "))
si = (p * r * t) / 100
print(f"Simple Interest = {si}")
```

```
Program 1 with the values 1000, 5 and 2 (the testing step)
p = 1000.0
r = 5.0
t = 2.0
si = (p * r * t) / 100
print(f"Simple Interest = {si}")
Output:
Simple Interest = 100.0
```

```
Program 2: Celsius to Fahrenheit
c = float(input("Enter temperature in Celsius: "))
f = c * 9 / 5 + 32
print(f"{c} C is {f} F")
```

```
Program 2 with 25 degrees Celsius
c = 25.0
f = c * 9 / 5 + 32
print(f"{c} C is {f} F")
Output:
25.0 C is 77.0 F
```

```
Program 3: display the data type of a value
x = 3.5
print(type(x))
Output:
<class 'float'>
```


### Exam technique for this chapter

- One-mark answer: write only the exact term, value or symbol. Do not write a sentence when a word is asked for.
- Three-mark answer: give three distinct points, or a definition, one example and one further point. For a symbol question, draw the symbol and state its use.
- Seven-mark answer (template): (1) a one-line definition or introduction, 1 mark; (2) a labelled diagram or a standard syntax box, 2 marks; (3) a step-by-step explanation, 2 marks; (4) a complete example with its output, 2 marks. Total 7.
- Labelling: write the name under each diagram symbol (Start, Process, Input/Output, Decision). An unlabelled diagram loses marks even when it is correct.

### Quick revision: one-line facts for Part A

- An algorithm is a finite set of unambiguous steps. Its five properties are finiteness, definiteness, input, output and effectiveness.
- The oval is the start/stop symbol, the rectangle is a process, the parallelogram is input/output and the diamond is a decision.
- The development cycle stages are analysis, design, coding, testing and debugging, documentation and maintenance.
- # starts a single-line comment. Triple quotes start a multi-line comment or docstring.
- input() returns a string. int(), float() and str() convert between types. type() shows the type of a value.
- Python 3 print is a function, so it needs brackets: print('Hello'). Python 3 division 5 / 2 gives 2.5.
- % gives the remainder. // gives the floor of the quotient. ** raises a power.

**Exam tip:** Learn the five development stages in order and the flowchart symbols by shape. Write each operator symbol exactly. For a 7-mark answer, draw the diagram or syntax box first, then give a complete example with its output. Show your output every time you give an example.

---

## Control Structures and Looping (Chapter 2 · 15 marks)

The exam map for this chapter: 2 marks from Part A, 6 marks from Part B and 7 marks from Part C. The chapter covers the decision statements (if, if-else, if-elif-else, nested if, match-case), the loops (for and while), range(), nested loops, and the loop control statements break, continue and pass.

### Exam map: how the 15 marks of this chapter are set

- Part A (2 marks): two one-mark questions. Typical answers: the while loop is used for indefinite iteration; nested loops occur when one loop is placed inside another (True); the keyword that skips the current iteration is continue.
- Part B (6 marks): answer any two of three three-mark questions. Typical topics: the difference between if, if-else and if-elif; a program with range() that prints the even numbers from 1 to 20; break, continue and pass with examples.
- Part C (7 marks): answer one of two seven-mark questions. Typical topics: compare the for and while loops with examples (a comparison table and two examples), or develop a program that calculates a library fine for late returns, with an algorithm, a flowchart and the program.
- Scoring plan: 2 + 6 + 7 = 15 marks. Full marks need the exact keyword, the syntax box, a flowchart with labelled decisions, and an example with its output.

### Selection: why decisions are needed

- A selection structure lets a program choose which statements to run. The choice depends on a condition, which evaluates to True or False.
- Conditions are built with the comparison operators (==, !=, >, <, >=, <=) and combined with the logical operators (and, or, not).
- Python marks the body of a block by indentation, not by braces. The header line must end with a colon (:). All statements at the same indentation belong to the same block.

### Selection: syntax (standard formats)

```
if statement: runs the block only when the condition is True
if condition:
    statement(s)
next_statement      # runs whatever the condition is
```

```
if-else statement: exactly one of two blocks runs
if condition:
    block for True
else:
    block for False
```

```
if-elif-else ladder: the first True condition wins; else is optional
if condition1:
    block 1
elif condition2:
    block 2
elif condition3:
    block 3
else:
    block for all other cases
```

```
nested if: an if inside another block
if outer_condition:
    if inner_condition:
        block A
    else:
        block B
else:
    block C
```

```
match-case statement (Python 3.10 and later): matches one value against patterns
match subject:
    case pattern1:
        block 1
    case pattern2:
        block 2
    case _:
        default block      # _ matches anything, like else
```


### Flowcharts for selection (draw these in the exam)

```
Flowchart of if-else
          ( START )
              |
              v
       / Read the value /
              |
              v
      < condition true? >--- Yes ---> [ block for True ] ----+
              |No                                             |
              v                                               |
       [ block for False ]                                    |
              |                                               |
              +-------------------------+---------------------+
                                        |
                                        v
                                   ( STOP )
```

```
Flowchart of an if-elif-else ladder
          ( START )
              |
              v
     < condition 1 true? >--Yes--> [ block 1 ] ----------+
              |No                                        |
              v                                          |
     < condition 2 true? >--Yes--> [ block 2 ] ----------+
              |No                                        |
              v                                          |
           [ else block ] -------------------------------+
                                                         |
                                                         v
                                                     ( STOP )
```


### Selection: worked examples with outputs

```
if: the block runs only for a True condition
n = 7
if n > 0:
    print("positive")
print("finished")
Output:
positive
finished
```

```
if-else: odd or even
n = 7
if n % 2 == 0:
    print("Even")
else:
    print("Odd")
Output:
Odd
```

```
if-elif-else: a grade from marks
marks = 75
if marks >= 90:
    print("Grade: A")
elif marks >= 75:
    print("Grade: B")
elif marks >= 50:
    print("Grade: C")
else:
    print("Grade: Fail")
Output:
Grade: B
```

```
Nested if: zero, positive or negative
num = 0
if num >= 0:
    if num == 0:
        print("zero")
    else:
        print("positive")
else:
    print("negative")
Output:
zero
```

```
match-case: a day name from a number
day = 3
match day:
    case 1:
        print("Monday")
    case 2:
        print("Tuesday")
    case 3:
        print("Wednesday")
    case _:
        print("Invalid day")
Output:
Wednesday
```


### Comparing the selection statements (3-mark favourite)

```
if versus if-else versus if-elif-else versus match-case
Basis             if             if-else          if-elif-else        match-case
Choice            run or skip    one of two       one of many         one of many fixed values
Best for          one check      yes / no         ranges and compound  one value against
                                                  conditions           fixed patterns
Default branch    none           else             else (optional)      case _ (optional)
Available         all versions   all versions     all versions         Python 3.10 onward
```

- Explanation to write for 3 marks: if runs its block only when the condition is True. if-else always runs exactly one of two blocks. if-elif-else checks conditions in order and runs only the first true block. match-case compares one value with several fixed patterns.

### Loops: why repetition is needed

- A loop repeats a block of statements. Each single run of the loop body is called an iteration. A loop avoids writing the same statements many times.
- for loop: used when the items of a sequence (a range, a string or a list) are to be visited one by one. The number of repetitions is known or set by the sequence.
- while loop: repeats while a condition remains True. Used when the number of repetitions is not known in advance (indefinite iteration). The condition is tested before every iteration, including the first.

### Loops: syntax and flowcharts (standard formats)

```
for loop syntax
for variable in sequence:
    body (indented)
next_statement
```

```
while loop syntax
variable = starting value          # set up before the loop
while condition:
    body (indented)
    update the variable             # without this the loop never ends
next_statement
```

```
Flowchart of a for loop
        ( START )
            |
            v
   [ take the next item from the sequence ]
            |
            v
   < any item left? >--- No ---> ( STOP )
            |Yes
            v
   [ body: process the item ]
            |
            +----------- back to "any item left?" ----+
```

```
Flowchart of a while loop
        ( START )
            |
            v
   [ set the counter, e.g. count = 1 ]
            |
            v
   < condition true? >--- No ---> ( STOP )
            |Yes
            v
   [ body, e.g. print count ]
            |
            v
   [ update: count = count + 1 ]
            |
            +----------- back to the condition ------+
```


### The range() function (know every form)

```
Forms of range()
Form                         Values produced               Example
range(stop)                   0 up to stop, not including   range(5)      -> 0 1 2 3 4
range(start, stop)            start up to stop, not incl.   range(2, 6)   -> 2 3 4 5
range(start, stop, step)      stepping by step              range(1,10,2)-> 1 3 5 7 9
range(start, stop, -step)     counting down                 range(5,0,-1)-> 5 4 3 2 1
```

```
range() examples
print(list(range(5)))
print(list(range(2, 6)))
print(list(range(1, 10, 2)))
print(list(range(5, 0, -1)))
Output:
[0, 1, 2, 3, 4]
[2, 3, 4, 5]
[1, 3, 5, 7, 9]
[5, 4, 3, 2, 1]
```

```
for loop with range() prints 1 to 5 on one line
for i in range(1, 6):
    print(i, end=" ")
Output:
1 2 3 4 5 
```


### for and while loops with examples

```
for loop over a list
fruits = ["apple", "banana"]
for fruit in fruits:
    print(fruit)
Output:
apple
banana
```

```
for loop over a string
for ch in "Py":
    print(ch)
Output:
P
y
```

```
while loop: count from 1 to 5
count = 1
while count <= 5:
    print(count)
    count = count + 1
Output:
1
2
3
4
5
```

```
while loop: sum of the digits of 1234
num = 1234
total = 0
while num > 0:
    total = total + num % 10
    num = num // 10
print(total)
Output:
10
```

```
while loop: factorial of 5 (5 x 4 x 3 x 2 = 120)
n = 5
fact = 1
while n > 1:
    fact = fact * n
    n = n - 1
print(fact)
Output:
120
```


### Nested loops: a loop inside a loop

- For every single pass of the outer loop, the whole inner loop runs to completion. The outer loop usually controls the rows and the inner loop controls the columns.
```
Nested loops: a right-angled triangle of stars
rows = 4
for i in range(1, rows + 1):
    for j in range(i):
        print("*", end="")
    print()
Output:
*
**
***
****
```

```
Nested loops: a number pattern (row i shows the digit i, i times)
rows = 3
for i in range(1, rows + 1):
    for j in range(1, i + 1):
        print(i, end="")
    print()
Output:
1
22
333
```

```
Nested loops: a multiplication table for 3
n = 3
for i in range(1, 4):
    print(f"{n} x {i} = {n * i}")
Output:
3 x 1 = 3
3 x 2 = 6
3 x 3 = 9
```


### Loop control: break, continue and pass

```
Syntax and meaning
break      # leaves the loop at once; no further iterations
continue   # skips the rest of this iteration; the loop goes on
pass       # does nothing; a placeholder where a statement is required
```

```
break: stops the loop when num equals 5
for num in range(1, 10):
    if num == 5:
        break
    print(num)
Output:
1
2
3
4
```

```
continue: skips 3 but keeps looping
for num in range(1, 6):
    if num == 3:
        continue
    print(num)
Output:
1
2
4
5
```

```
pass: changes nothing at all
for num in range(1, 6):
    if num == 3:
        pass
    print(num)
Output:
1
2
3
4
5
```

```
Summary table
Statement   Effect on the loop
break       ends the loop immediately
continue    skips only the current iteration
pass        does nothing; the next line runs
```


### Model answers: Part B questions of this chapter

```
Model answer 1 (3 marks): a program with range() that prints the even numbers from 1 to 20
for n in range(2, 21, 2):     # starts at 2, steps by 2, stops before 21
    print(n, end=" ")
print()
```

```
Program output for the even numbers
for n in range(2, 21, 2):
    print(n, end=" ")
print()
Output:
2 4 6 8 10 12 14 16 18 20 
```

- Why this works: range(2, 21, 2) produces 2, 4, 6, ..., 20. The stop value 21 is excluded, so 20 is included. A common error is range(2, 20, 2), which stops at 18.
- Model answer 2 (3 marks): explain break, continue and pass. break ends the loop completely, continue skips the rest of one pass, and pass is an empty placeholder that does nothing. Give one example of each, as in the loop control section.

### Model answer: Part C fine program (7 marks, with algorithm and flowchart)

```
Problem
A library lends books for 14 days. A fine of Rs 5 is charged for each extra day. Develop a program to calculate the fine for the number of days a book is returned late.
```

```
Algorithm (standard format)
Algorithm : Library fine
Input     : days (number of days the book was kept)
Output    : fine
Step 1: Start
Step 2: Read days
Step 3: If days is at most 14, set fine = 0
Step 4: Otherwise, set extra = days - 14 and fine = extra * 5
Step 5: Print fine
Step 6: Stop
```

```
Flowchart
        ( START )
            |
            v
     / Read days /
            |
            v
    < days <= 14 ? >--- Yes ---> [ fine = 0 ] ---------+
            |No                                        |
            v                                          |
    [ extra = days - 14 ]                              |
    [ fine = extra * 5  ]                              |
            |                                          |
            +------------------+-----------------------+
                               |
                               v
                       / Print fine /
                               |
                               v
                          ( STOP )
```

```
Program
days = int(input("Enter the number of days: "))
if days <= 14:
    fine = 0
else:
    extra = days - 14
    fine = extra * 5
print("Fine: Rs", fine)
```

```
Program with 20 days
days = 20
if days <= 14:
    fine = 0
else:
    extra = days - 14
    fine = extra * 5
print("Fine: Rs", fine)
Output:
Fine: Rs 30
```


### Model answer: Part C comparison of the for and while loops (7 marks)

```
Comparison table
Basis                  for loop                            while loop
Use                    known number of repetitions         unknown number of repetitions
Control                the sequence ends the loop          the condition ends the loop
Counter                handled by the loop                 must be set and updated by you
Risk                   very low                            infinite loop if the update is missing
Example                for n in range(1, 11): print(n)     count = 1; while count <= 10: ...; count += 1
```

```
for loop: print the numbers 1 to 3
for n in range(1, 4):
    print(n)
Output:
1
2
3
```

```
while loop: the same output, with a counter you update
n = 1
while n <= 3:
    print(n)
    n = n + 1
Output:
1
2
3
```

- Conclusion to write: for is chosen when the repetitions are known; while is chosen when the stopping point depends on a condition, and the programmer must update the variable inside the loop.

### Model answer: counting characters with a loop (loop practice)

```
Count the characters of a name with a for loop
name = "Anu"
count = 0
for ch in name:
    count = count + 1
print(count)
Output:
3
```

- The loop runs once per character, so the counter ends at the length of the string. This is the same result as len(name), which you will meet in Chapter 3.

### Infinite loops and common mistakes

```
Infinite loop: the update is missing
count = 1
while count <= 5:
    print(count)          # count never changes, so the condition is always True
# Fix: add   count = count + 1   inside the loop
```

- Mistake 1: a missing colon after if, elif, else, for or while gives a syntax error.
- Mistake 2: wrong indentation. Every line of a block must be indented the same amount under its header.
- Mistake 3: using = in a condition. Write == to compare; = assigns a value.
- Mistake 4: off-by-one errors in range(). range(1, 5) gives 1 to 4, not 5.
- Mistake 5: an elif or else placed after an unindented line, which breaks the ladder into separate if statements.

### Exam technique for this chapter

- Part A answers: write the single word or the single fact asked: while, True, continue, 3.10 (for match-case).
- Part B answers: a definition or a rule, one syntax box, one example with its output. Three points score three marks.
- Part C answers (7 marks): (1) define the structure in one line; (2) give its syntax box and its flowchart with labelled decisions; (3) explain the steps; (4) give a full program with a sample run and its output. Draw the flowchart with the same shapes as in Chapter 1.
- Always trace the loop once on paper before writing it: write the value of the counter after each pass. This catches off-by-one errors and missing updates.

### Quick revision: one-line facts for Part A

- if runs its block only when the condition is True; if-else always runs one of two blocks; if-elif-else runs the first true block.
- range(stop) starts at 0 and does not include stop. range(start, stop, step) steps by step.
- A while loop tests its condition before every pass; a for loop visits each item of a sequence.
- break leaves the loop; continue skips one pass; pass does nothing.
- match-case needs Python 3.10 or later; its default pattern is the underscore, case _.

**Exam tip:** Draw the flowchart with labelled Yes and No exits, and write the exact syntax with its colon and indentation. For loops, trace the counter on paper before you write the answer. Give the output of every example, and remember that range(stop) never includes stop.

---

## Strings, Lists, Tuples, Dictionaries and Sets (Chapter 3 · 15 marks)

The exam map for this chapter: 2 marks from Part A, 6 marks from Part B and 7 marks from Part C. The chapter covers strings in full (creation, indexing, slicing, operators, and every common method), then the four collection types: lists, tuples, dictionaries and sets.

### Exam map: how the 15 marks of this chapter are set

- Part A (2 marks): two one-mark questions. Typical answers: a dictionary stores data as key-value pairs; a set method is add() (or remove(), discard(), union()).
- Part B (6 marks): answer any two of three three-mark questions. Typical topics: append() and remove() on a list with examples; how elements are accessed in a dictionary (square brackets and get(), with the KeyError case); a program that accepts a string and converts it to uppercase and lowercase.
- Part C (7 marks): answer one of two seven-mark questions. Typical topics: a program that counts the characters of a string with a loop (algorithm, flowchart, program), or the string data type with indexing, slicing and built-in methods, each with an example.
- Scoring plan: 2 + 6 + 7 = 15 marks. Full marks come from exact method names, correct brackets and quotes, and an example that shows its output.

### Strings: definition, creation and immutability

- A string is a sequence of characters enclosed in quotes. Single quotes, double quotes and triple quotes are all valid. Triple quotes allow several lines.
```
Creating strings
s1 = 'Python'
s2 = "Python"
s3 = """A string that
spans two lines"""
```

- Strings are immutable: once created, a character cannot be changed in place. A new string is created when you modify text.
```
Immutability: changing one character raises an error
s = "hello"
s[0] = "H"
Error:
TypeError: 'str' object does not support item assignment
```

```
Making a new string instead of changing the old one
s = "hello"
new = "H" + s[1:]
print(new)
print(s)
Output:
Hello
hello
```


### String indexing: positive and negative positions

```
Syntax
text[index]      index starts at 0 from the left
text[-index]     -1 is the last character, -2 the one before it
```

```
Index table for the word PYTHON
Character:  P  Y  T  H  O  N
Index:      0  1  2  3  4  5
Negative:  -6 -5 -4 -3 -2 -1
```

```
Indexing examples
word = "PYTHON"
print(word[0])
print(word[2])
print(word[-1])
print(word[-6])
Output:
P
T
N
P
```

```
An index outside the string
print("abc"[5])
Error:
IndexError: string index out of range
```


### String slicing: text[start:stop:step]

```
Syntax and rules
text[start:stop]          characters from start up to, not including, stop
text[start:stop:step]     every step-th character
Missing start means 0; missing stop means the end; a negative step runs backwards
```

```
Slicing the word PYTHON
w = "PYTHON"
print(w[0:3])
print(w[2:])
print(w[:4])
print(w[-3:])
Output:
PYT
THON
PYTH
HON
```

```
Steps and reversing with slicing
w = "PYTHON"
print(w[::2])
print(w[::-1])
print(w[4:1:-1])
Output:
PTO
NOHTYP
OHT
```


### String operators: concatenation, repetition, length, membership

```
Operators and functions
+        concatenation (joins two strings)
*        repetition (repeats a string n times)
len(s)   length (number of characters, spaces included)
in       True if the substring is found
not in   True if the substring is not found
==, <, > comparison (dictionary order; uppercase letters come before lowercase)
```

```
Concatenation
first = "Hello"
second = "World"
print(first + " " + second)
print("Age: " + str(20))
Output:
Hello World
Age: 20
```

```
Concatenation needs strings only
print("Age: " + 20)
Error:
TypeError: can only concatenate str (not "int") to str
```

```
Repetition, length and membership
print("ab" * 3)
print("-" * 10)
print(len("hello world"))
print("a" in "cat", "dog" not in "cat")
Output:
ababab
----------
11
True True
```

```
Comparison of strings
print("apple" < "banana")
print("Zebra" < "apple")
print("abc" == "abc")
Output:
True
True
True
```

```
Iterating over the characters of a string
for ch in "Py":
    print(ch)
Output:
P
y
```


### Escape sequences and raw strings

```
Escape sequences inside a string
\n    new line
\t    tab
\\    a single backslash
\'    single quote inside single quotes
\"    double quote inside double quotes
```

```
Escape sequences in use
print("Line one\nLine two")
print("Col1\tCol2")
print("He said \"hi\"")
Output:
Line one
Line two
Col1	Col2
He said "hi"
```

```
Raw string: the backslashes are kept
print(r"C:\new folder")
Output:
C:\new folder
```


### String methods: case conversion

```
Syntax
new_text = text.method()          # the original string is not changed
```

```
Case methods
s = "hELLO wORLD"
print(s.upper())
print(s.lower())
print(s.title())
print(s.capitalize())
print(s.swapcase())
Output:
HELLO WORLD
hello world
Hello World
Hello world
Hello World
```

- Remember: the original string is unchanged, because strings are immutable. Store the result in a new variable or print it directly.

### String methods: searching and counting

```
Searching methods
find(sub)         position of the first match, or -1 if not found
index(sub)        position of the first match, or an error if not found
count(sub)        number of non-overlapping matches
startswith(p)    True if the string starts with p
endswith(p)      True if the string ends with p
```

```
Searching methods in use
s = "banana"
print(s.find("na"))
print(s.find("z"))
print(s.index("na"))
print(s.count("a"))
print(s.startswith("ba"), s.endswith("na"))
Output:
2
-1
2
3
True True
```

```
index() raises an error when the text is not found
print("banana".index("z"))
Error:
ValueError: substring not found
```


### String methods: replacing, stripping and padding

```
Modifying methods
replace(old, new)         changes every occurrence of old into new
strip()                    removes spaces at both ends
lstrip() / rstrip()        removes spaces at the left / right end only
center(w, fill)            centres the text in a field of width w
ljust(w, fill) / rjust(w, fill)   left / right aligns the text in width w
zfill(w)                   pads a number string with zeros on the left
```

```
Modifying methods in use
print("  hi  ".strip() + "|")
print("I like cats".replace("cats", "dogs"))
print("ab".center(6, "*"))
print("ab".ljust(5, "-") + "|")
print("ab".rjust(5, "-"))
print("7".zfill(3))
Output:
hi|
I like dogs
**ab**
ab---|
---ab
007
```


### String methods: split and join

```
Splitting and joining
text.split(sep)        returns a list of the parts (default separator: spaces)
sep.join(list)         joins the list items, putting sep between them
```

```
split() and join()
print("a,b,c".split(","))
print("one two  three".split())
print(", ".join(["x", "y", "z"]))
print(len("the quick brown fox".split()))
Output:
['a', 'b', 'c']
['one', 'two', 'three']
x, y, z
4
```


### String methods: tests that return True or False

```
Test methods
isdigit()    only digits, and at least one character
isalpha()    only letters
isalnum()    only letters or digits
isspace()    only white space
isupper()    all letters are upper case
islower()    all letters are lower case
istitle()    every word starts with a capital letter
```

```
Test methods in use
print("123".isdigit(), "abc1".isalpha())
print("abc1".isalnum(), "   ".isspace())
print("ABC".isupper(), "abc".islower())
print("Hello World".istitle())
Output:
True False
True True
True True
True
```


### String formatting: format() and f-strings

```
Syntax
"{} is {}".format(name, age)
f"{value:format_spec}"

format_spec examples:  .2f  (2 decimals)   >6  (right, width 6)   03d  (3 digits, zero padded)
```

```
Formatting examples
print("{} is {}".format("Anu", 20))
print(f"{3.14159:.2f}")
print(f"[{'Anu':>6}]")
print(f"{7:03d}")
Output:
Anu is 20
3.14
[   Anu]
007
```


### Model answer 1 (Part B): convert a string to uppercase and lowercase

```
Program
text = input("Enter a string: ")
print("Uppercase:", text.upper())
print("Lowercase:", text.lower())
```

```
Program with the string Python Exam
text = "Python Exam"
print("Uppercase:", text.upper())
print("Lowercase:", text.lower())
Output:
Uppercase: PYTHON EXAM
Lowercase: python exam
```


### Model answer 2 (Part C): count the characters of a string with a loop

```
Algorithm (standard format)
Algorithm : Count characters with a loop
Input     : a string s
Output    : the number of characters, count
Step 1: Start
Step 2: Read s
Step 3: Set count = 0
Step 4: For each character ch in s, add 1 to count
Step 5: Print count
Step 6: Stop
```

```
Flowchart
        ( START )
            |
            v
      / Read string s /
            |
            v
      [ count = 0 ]
            |
            v
   < any character left in s? >--- No ---> [ print count ]
            |Yes                                  |
            v                                     v
   [ count = count + 1 ]                      ( STOP )
            |
            +------- back to the test --------+
```

```
Program
s = input("Enter a name: ")
count = 0
for ch in s:
    count = count + 1
print("Number of characters:", count)
```

```
Program output for the name Anu Krishnan
name = "Anu Krishnan"
count = 0
for ch in name:
    count = count + 1
print("Number of characters:", count)
Output:
Number of characters: 12
```

- Check: the loop result matches len(name). Spaces count as characters, so the answer for Anu Krishnan is 12.

### Model answer 3 (Part C): string data type, indexing, slicing and methods

- Definition (1 mark): a string is an immutable sequence of characters, written in quotes. Each character has a position (index) starting at 0.
```
Syntax (2 marks)
text[index]              single character
text[start:stop:step]    a part of the string
text.method(arguments)   a built-in method
```

```
Example with indexing, slicing and methods
text = "  Python Programming  "
clean = text.strip()
print(clean[0])
print(clean[0:6])
print(clean.upper())
print(clean.replace("Programming", "Language"))
print(len(clean))
Output:
P
Python
PYTHON PROGRAMMING
Python Language
18
```

- Explanation (2 marks): indexing selects one character; slicing selects a range; methods such as strip(), upper() and replace() return a new string and leave the original unchanged.

### Lists: creation, indexing, slicing and mutability

- A list is an ordered, changeable collection written in square brackets. Items can be of any type, and the same value may appear more than once.
```
Syntax
lst = [item1, item2, item3]
lst[index]        indexing works as for strings
lst[start:stop]   slicing works as for strings
lst[index] = v   a list can be changed in place (strings cannot)
```

```
Lists: indexing, slicing and changing an item
nums = [10, 20, 30, 40]
print(nums[0], nums[-1])
print(nums[1:3])
nums[0] = 99
print(nums)
Output:
10 40
[20, 30]
[99, 20, 30, 40]
```


### List methods (learn every method, with its effect)

```
Method table
Method            Effect
append(x)         adds x as ONE item at the end
extend(seq)       adds every item of seq at the end
insert(i, x)      inserts x at position i
remove(x)         removes the first item equal to x (error if not found)
pop(i)            removes and returns the item at i (last item if i is omitted)
index(x)          position of the first x (error if not found)
count(x)          how many times x occurs
sort()            sorts the list in place
reverse()         reverses the list in place
copy()            returns a new list with the same items
clear()           removes every item
```

```
append() versus extend()
a = [1, 2]
a.append([3, 4])
print(a, len(a))
b = [1, 2]
b.extend([3, 4])
print(b, len(b))
Output:
[1, 2, [3, 4]] 3
[1, 2, 3, 4] 4
```

```
append, insert, remove and pop
lst = [1, 2, 3]
lst.append(4)
print(lst)
lst.insert(0, 0)
print(lst)
lst.remove(3)
print(lst)
last = lst.pop()
print(last, lst)
Output:
[1, 2, 3, 4]
[0, 1, 2, 3, 4]
[0, 1, 2, 4]
4 [0, 1, 2]
```

```
index, count, sort, reverse, copy and clear
v = [5, 3, 9, 3]
print(v.index(9), v.count(3))
v.sort()
print(v)
v.reverse()
print(v)
w = v.copy()
v.clear()
print(v, w)
Output:
2 2
[3, 3, 5, 9]
[9, 5, 3, 3]
[] [9, 5, 3, 3]
```

```
remove() of an item that is not in the list
[1, 2].remove(9)
Error:
ValueError: list.remove(x): x not in list
```

```
pop() from an empty list
[].pop()
Error:
IndexError: pop from empty list
```


### List operators and built-in functions

```
List operators
print([1, 2] + [3])
print([0] * 3)
print(3 in [1, 2, 3])
print(len([4, 5, 6]), sum([4, 5, 6]), max([4, 5, 6]), min([4, 5, 6]))
print(sorted([3, 1, 2]))
Output:
[1, 2, 3]
[0, 0, 0]
True
3 15 6 4
[1, 2, 3]
```

```
A nested list: a 2 by 2 table
matrix = [[1, 2], [3, 4]]
print(matrix[1][0])
print(matrix[0])
Output:
3
[1, 2]
```


### Tuples: a fixed, unchangeable sequence

- A tuple is an ordered collection written in round brackets. It cannot be changed after creation.
```
Syntax
t = (1, 2, 3)
single = (5,)     # a comma is needed for one item; (5) is just the number 5
t.count(x)        how many times x occurs
t.index(x)        position of the first x
```

```
A tuple cannot be changed
t = (1, 2, 3)
t[0] = 9
Error:
TypeError: 'tuple' object does not support item assignment
```

```
Tuple indexing, unpacking and methods
t = (1, 2, 3, 2)
print(t[0] + t[2])
print(t.count(2), t.index(3))
a, b = (7, 8)
print(a, b)
print(tuple([4, 5]))
Output:
4
2 2
7 8
(4, 5)
```


### Dictionaries: key-value pairs

- A dictionary stores data as key-value pairs. Each key is unique and maps to one value. Keys are written in the braces with a colon between key and value.
```
Syntax
d = {"key1": value1, "key2": value2}
d[key]              access by key (error if the key is missing)
d.get(key, default) access by key; returns default if the key is missing
d[key] = value      adds the key, or changes its value if it exists
del d[key]          deletes the key and its value
```

```
Accessing, adding and changing values
d = {"name": "Anu", "age": 20}
print(d["name"])
print(d.get("city", "unknown"))
d["age"] = 21
d["city"] = "Kozhikode"
print(d)
Output:
Anu
unknown
{'name': 'Anu', 'age': 21, 'city': 'Kozhikode'}
```

```
A missing key with square brackets raises KeyError
d = {"a": 1}
print(d["b"])
Error:
KeyError: 'b'
```

```
Dictionary methods and membership
keys()     all keys
values()   all values
items()    (key, value) pairs
key in d   True if the key is present (it checks keys, not values)
pop(key)   removes the key and returns its value
```

```
Keys, values, items and membership
d = {"name": "Anu", "age": 20}
print(list(d.keys()))
print(list(d.values()))
print("name" in d, "Anu" in d)
for k, v in d.items():
    print(k, v)
Output:
['name', 'age']
['Anu', 20]
True False
name Anu
age 20
```


### Sets: unique, unordered items

- A set holds unique items, has no fixed order, and can be changed. To create an empty set, use set(); the braces {} make an empty dictionary.
```
Methods and operations
add(x)              adds x (nothing happens if already present)
remove(x)           removes x (KeyError if missing)
discard(x)          removes x (no error if missing)
pop()               removes and returns an arbitrary item
a | b  union()          all items in a or b
a & b  intersection()   items in both a and b
a - b  difference()     items in a but not in b
a ^ b  symmetric_difference()   items in exactly one of a and b
a <= b  issubset()      every item of a is in b
```

```
Set operations
a = {1, 2, 3}
b = {3, 4}
print(a | b)
print(a & b)
print(a - b)
print(a ^ b)
print({1, 2}.issubset(a))
Output:
{1, 2, 3, 4}
{3}
{1, 2}
{1, 2, 4}
True
```

```
Duplicates are removed and add() ignores repeats
s = {1, 2, 2, 3}
s.add(1)
print(s, len(s))
Output:
{1, 2, 3} 3
```

```
remove() of a missing item raises KeyError
s = {1}
s.remove(9)
Error:
KeyError: 9
```


### Choosing the right structure (3-mark comparison table)

```
Comparison of list, tuple, set and dictionary
Feature          list        tuple       set           dictionary
Brackets         [ ]         ( )         { }           { key: value }
Ordered          yes         yes         no            yes (insertion order)
Changeable       yes         no          yes           yes
Duplicates       allowed     allowed     not allowed   keys not allowed
Access           index       index       not indexed   by key
Typical use      a sequence  fixed data  unique items  lookup by name
```


### Model answer 4 (Part B): append() and remove() on a list

```
append() adds one item at the end; remove() deletes the first match
marks = [40, 55, 70]
marks.append(88)
print(marks)
marks.remove(55)
print(marks)
Output:
[40, 55, 70, 88]
[40, 70, 88]
```

- Explanation to write: append(x) adds x as one new item at the end of the list. remove(x) searches from the left and deletes the first item equal to x; if x is not in the list, Python raises ValueError.

### Model answer 5 (Part B): access to elements of a dictionary

- Explanation: each element is reached by its key. d[key] returns the value, but raises KeyError if the key does not exist. d.get(key) returns None, or the default you give, so it never raises an error.
```
Access by key, and the safe way with get()
student = {"roll": 7, "name": "Anu"}
print(student["name"])
print(student.get("grade", "not entered"))
Output:
Anu
not entered
```


### Exam technique for this chapter

- Part A: write the exact word. Key-value pairs = dictionary. Set methods = add, remove, discard, union, intersection, difference.
- Part B: for every method, write its name, its effect and one example with its output. Remember the errors: remove() raises ValueError for a list, and KeyError for a set or a missing dictionary key.
- Part C (7 marks): use the three parts of the model answer 3 (definition, syntax, example with output), or the algorithm, flowchart and program of model answer 2 for the counting question.
- Always show the result of each example. Examiners check the output as well as the code.

### Quick revision: one-line facts

- Strings are immutable. s[0] is the first character; s[-1] is the last. s[start:stop:step] excludes stop.
- + joins strings; * repeats a string; len() counts all characters including spaces.
- upper, lower, title, capitalize, swapcase change case; find returns -1 when absent; index raises ValueError when absent.
- split() makes a list; sep.join(list) makes a string; strip() removes the outer spaces.
- append adds one item; extend adds many; remove deletes by value; pop deletes by position.
- A tuple is immutable. A dictionary uses keys; d[key] raises KeyError, d.get(key) does not.
- A set has no duplicates and no order; the empty set is set(), not {}.

**Exam tip:** Learn each method with its effect and one example. Write the brackets exactly: [] for lists, () for tuples, {} with keys for dictionaries. Show the output of each example, and state the error that occurs when a key, a value or a position is missing.

---

## Functions, Scope, Modules, Packages and NumPy (Chapter 4 · 15 marks)

The exam map for this chapter: 2 marks from Part A, 6 marks from Part B and 7 marks from Part C. The chapter covers functions and their arguments (positional, keyword and default), scope and the global keyword, recursion, the built-in functions, modules and packages, and the NumPy array attributes asked in Part A.

### Exam map: how the 15 marks of this chapter are set

- Part A (2 marks): two one-mark questions. Typical answers: the keyword used to define a function is def; the NumPy attribute that gives the dimensions of an array is shape.
- Part B (6 marks): answer any two of three three-mark questions. Typical topics: name any three built-in functions (with what each does); explain local and global variables with an example; list the advantages of using functions.
- Part C (7 marks): answer one of two seven-mark questions. Typical topics: explain positional and default arguments and compare them with examples; explain the purpose of packages and how they differ from modules, with examples.
- Scoring plan: 2 + 6 + 7 = 15 marks. Write the exact keyword, give a syntax box for each construct, and show the output of each example.

### Functions: definition and standard syntax

- A function is a named, reusable block of statements that performs one task. It is defined with the keyword def, called by its name with brackets, and may return a value with return.
```
Standard syntax
def function_name(parameter1, parameter2):
    statements (indented)
    return value          # optional; without it the function returns None

result = function_name(argument1, argument2)     # a call
```

```
A function that returns a value
def add(a, b):
    return a + b

print(add(2, 3))
Output:
5
```

```
A function without return gives None
def greet():
    print("hi")

print(greet())
Output:
hi
None
```

- Terms to use exactly: a parameter is the name in the definition (a, b); an argument is the value passed in the call (2, 3).

### Advantages of using functions (a 3-mark favourite)

- Reusability: a function is written once and called many times, from many places in the program.
- Modularity: a large problem is divided into smaller, separate tasks, each in its own function, which makes the program easier to plan.
- Easier testing and debugging: each function can be tested alone, so a fault is found in a small part instead of the whole program.
- Readability and maintenance: the program reads like a list of named tasks, and a change in one function does not disturb the rest.
- Less repetition: the same statements are not copied again and again, which reduces errors.

### Arguments: positional, keyword and default

```
Syntax of the three kinds of arguments
def function_name(p1, p2=default):   # p2 has a default value
    ...
function_name(10, 20)              # positional: matched by position
function_name(p2=5, p1=10)         # keyword: matched by name
function_name(10)                  # default: p2 takes its default value

Rule 1: positional arguments come before keyword arguments in a call.
Rule 2: a parameter with a default must come after the parameters without one.
```

```
Positional arguments are matched by position
def area(length, width):
    return length * width

print(area(3, 4))
Output:
12
```

```
Keyword arguments are matched by name, so the order does not matter
def area(length, width):
    return length * width

print(area(width=4, length=3))
Output:
12
```

```
Default arguments are used when the value is left out
def greet(name, msg="Hello"):
    return msg + ", " + name

print(greet("Anu"))
print(greet("Anu", "Hi"))
Output:
Hello, Anu
Hi, Anu
```

```
Comparison table
Feature            Positional                 Keyword                       Default
What it is         value matched by order    value matched by name         value used when none is given
Written in a call  area(3, 4)                 area(width=4, length=3)       greet("Anu")
Must be given?     yes, in order              yes, by name                  no
Main benefit       short and simple           clear, any order              optional values
```


### Model answer (Part C): positional arguments and default arguments (7 marks)

- Definition (1 mark): a positional argument is a value passed in the order of the parameters. A default argument is a parameter with a value written in the definition, which is used when the caller does not supply one.
```
Syntax (2 marks)
def interest(principal, rate=5):      # rate is a default argument
    return principal * rate / 100

interest(1000, 4)        # positional: principal = 1000, rate = 4
interest(1000)           # default: rate takes 5
```

```
Example with output
def interest(principal, rate=5):
    return principal * rate / 100

print(interest(1000, 4))
print(interest(1000))
Output:
40.0
50.0
```

- Explanation (2 marks): with positional arguments every value must be given, in order. Default arguments make a value optional, so the function can be called with fewer arguments. A default must come after the parameters that have none, otherwise Python reports a syntax error.
- Comparison (2 marks): positional arguments depend on order and must all be given; defaults can be left out and still give a correct answer; keyword arguments can be given in any order when the name is written.

### Scope: where a variable can be used

- The scope of a variable is the part of the program where its name can be used. A local variable is created inside a function and exists only while that function runs. A global variable is created outside every function and can be read everywhere.
```
Scope table
Variable    Created                     Visible in
local       inside a function           that function only
global      outside all functions       the whole module (read everywhere)
built-in    provided by Python          everywhere (len, print, max, ...)
```

```
A global variable can be read inside a function
x = 10
def show():
    print(x)

show()
Output:
10
```

```
A local variable does not change the global one
x = 10
def f():
    x = 5
    print("inside", x)

f()
print("outside", x)
Output:
inside 5
outside 10
```

```
The global keyword lets a function change a global variable
x = 1
def g():
    global x
    x = 5

g()
print(x)
Output:
5
```

```
Using a local variable before it is assigned
def h():
    print(y)
    y = 3

h()
Error:
UnboundLocalError: cannot access local variable 'y' where it is not associated with a value
```


### Model answer (Part B): local and global variables with an example

- A global variable is defined outside all functions and is available throughout the program. A local variable is defined inside a function, is created each time the function is called, and cannot be used outside it.
```
Example of both kinds
total = 100
def add_bonus():
    bonus = 20
    print("local bonus:", bonus)
    print("global total:", total)

add_bonus()
print("global total after the call:", total)
Output:
local bonus: 20
global total: 100
global total after the call: 100
```

- Explanation to write: bonus is local, so printing it outside add_bonus() would cause a NameError. total is global, so the function can read it, and it keeps its value after the call.

### Recursion: a function that calls itself

- A recursive function solves a problem by calling itself on a smaller problem. It must have a base case (where it stops) and a recursive case (the call on a smaller input).
```
Standard form
def f(n):
    if n is the base case:       # stop here
        return the simple answer
    return n combined with f(smaller n)
```

```
Factorial by recursion
def fact(n):
    if n <= 1:
        return 1
    return n * fact(n - 1)

print(fact(5))
Output:
120
```

```
Sum of the digits by recursion
def dsum(n):
    if n < 10:
        return n
    return n % 10 + dsum(n // 10)

print(dsum(1234))
Output:
10
```

```
Fibonacci numbers by recursion
def fib(n):
    if n <= 1:
        return n
    return fib(n - 1) + fib(n - 2)

for i in range(8):
    print(fib(i), end=" ")
Output:
0 1 1 2 3 5 8 13 
```


### Built-in functions (name any three in Part B; know these)

```
Table of built-in functions
Function        What it does                      Example            Result
len(x)          number of items or characters     len("hi")          2
max(a, b, ...)  largest value                     max(3, 9, 4)       9
min(a, b, ...)  smallest value                    min(3, 9, 4)       3
sum(seq)        total of the items                sum([1, 2, 3])     6
abs(x)          absolute (positive) value         abs(-5)            5
round(x, n)     round to n decimal places         round(3.14159, 2)  3.14
pow(x, y)       x raised to the power y           pow(2, 5)          32
sorted(seq)     a new sorted list                 sorted([3, 1, 2])  [1, 2, 3]
type(x)         the data type of x                type(5)            <class 'int'>
range(...)      a sequence of numbers             range(3)           0, 1, 2
```

```
Built-in functions in use
print(len("hi"), max(3, 9, 4), min(3, 9, 4), sum([1, 2, 3]))
print(abs(-5), round(3.14159, 2), pow(2, 5))
print(sorted([3, 1, 2]), type(5))
Output:
2 9 3 6
5 3.14 32
[1, 2, 3] <class 'int'>
```


### Modules: importing code from a file

- A module is a Python file (with the extension .py) that contains definitions and statements. Python's standard library is a collection of ready-made modules. A module is brought into a program with import.
```
Import statements
import math                  # use as math.sqrt(16)
import math as m              # use as m.sqrt(16)
from math import sqrt         # use as sqrt(16), only this name
from math import *            # every name of math (use sparingly)
```

```
Using the math module
import math
print(math.sqrt(16))
print(math.factorial(5))
print(math.floor(3.7), math.ceil(3.2))
Output:
4.0
120
3 4
```

```
from ... import and alias imports
from math import sqrt
import math as m
print(sqrt(25))
print(round(m.pi, 2))
Output:
5.0
3.14
```

```
Common functions of the math module
Function        Meaning
sqrt(x)         square root
pow(x, y)       x to the power y
ceil(x)         round up to the next whole number
floor(x)        round down to the previous whole number
fabs(x)         absolute value as a float
factorial(n)    n factorial (n x (n-1) x ... x 1)
pi, e           the constants pi and e
```

```
Creating and importing your own module
import sys
sys.path.insert(0, "/tmp/notesdemo_mod")
import mymath
print(mymath.add(2, 3))
Output:
5
```

```
The __name__ check (a module can also run as a program)
def main():
    print("running as a program")

if __name__ == "__main__":     # True only when this file is run directly
    main()
```


### Packages: a folder of related modules

- A package is a directory that groups related modules. The directory contains an __init__.py file, which marks it as a package (it may be empty). Packages keep large programs organised and avoid name clashes.
```
Structure of a package (draw this in the exam)
shapes/                  <- the package (a folder)
    __init__.py          <- marks the folder as a package
    area.py              <- a module inside the package
    volume.py            <- another module inside the package
```

```
Import statements for packages (the dot separates the levels)
import shapes.area                  # use as shapes.area.square(4)
from shapes import area              # use as area.square(4)
from shapes.area import square       # use as square(4)
```

```
Importing a function from a module inside a package
import sys
sys.path.insert(0, "/tmp/notesdemo_pkg")
from shapes.area import square
print(square(4))
Output:
16
```


### Model answer (Part C): packages and how they differ from modules (7 marks)

- Definition and purpose (1 mark): a package is a folder of related modules. It groups code by topic, keeps large programs organised, and lets two modules share a name without a clash, because each module is named by its full path (shapes.area and shapes.volume).
```
Structure (2 marks)
shapes/
    __init__.py
    area.py        (def square(n))
    volume.py      (def cube(n))
```

```
Difference between a module and a package (2 marks)
Basis          Module                          Package
What it is     one .py file                    a folder of modules with __init__.py
Contains       functions, classes, variables   other modules (and sub-packages)
Imported as    import area                    import shapes.area
Purpose        one related set of code         a whole family of related modules
```

```
Example: importing from a package and from a single module
import sys
sys.path.insert(0, "/tmp/notesdemo_pkg")
import shapes.area
print(shapes.area.square(5))
sys.path.insert(0, "/tmp/notesdemo_mod")
import mymath
print(mymath.add(10, 20))
Output:
25
30
```

- Explanation (2 marks): a module is a single file, imported directly. A package is a folder whose modules are imported with dotted names; the __init__.py file is what makes the folder a package.

### NumPy: arrays and their attributes (Part A asks for shape)

- NumPy is a library for arrays of numbers. It is imported with import numpy as np. An array holds items of the same type, and its operations work on every item at once.
```
Attributes of an array
arr.ndim     number of dimensions (1 for a list of numbers, 2 for a table)
arr.shape    a tuple giving the length of each dimension, for example (2, 3)
arr.size     total number of items
arr.dtype    the data type of the items
```

```
ndim, shape and size of a 2 by 3 array
import numpy as np
arr = np.array([[1, 2, 3], [4, 5, 6]])
print(arr.ndim)
print(arr.shape)
print(arr.size)
Output:
2
(2, 3)
6
```

```
Operations work on every item; indexing uses commas
import numpy as np
a = np.array([1, 2, 3])
print(a * 2)
b = np.array([[1, 2, 3], [4, 5, 6]])
print(b[0, 2], b[1])
Output:
[2 4 6]
3 [4 5 6]
```

```
Creating arrays
np.array([1, 2, 3])          from a list
np.arange(1, 7)              like range(1, 7), as an array
np.zeros((2, 3))             an array of zeros with shape (2, 3)
np.ones(4)                   an array of ones with 4 items
```

```
Array versus list (compare in the exam)
List                           NumPy array
[1, 2, 3] * 2 gives [1,2,3,1,2,3]      np.array([1,2,3]) * 2 gives [2 4 6]
can hold mixed types                   holds one type for speed
needs a loop for each item             works on all items at once
no shape attribute                     has shape, ndim and size
```


### Model answers for the short questions of this chapter

- Part A: the keyword that defines a function is def. The NumPy attribute that gives the dimensions is shape.
- Part B: three built-in functions are len() (number of items), max() (largest value) and sum() (total of the items). Give one example of each with its output, as in the table above.
- Part B: the advantages of functions are reusability, modularity, easier testing and debugging, readability and less repetition. Give three of these, each with one sentence of explanation.

### Exam technique for this chapter

- Part A: write one exact word. def for functions, shape for the dimensions of an array.
- Part B: a three-mark answer needs three clear points or a definition, an example and one more point. Give the output of any example you show.
- Part C (7 marks): use the structure definition (1), syntax or diagram (2), explanation (2), example with output (2). For the package question, draw the folder structure with __init__.py and show a dotted import.
- Keep argument terms exact: parameter (in the definition) and argument (in the call). Keep scope terms exact: local (inside a function), global (outside every function).

### Quick revision: one-line facts for Part A

- def defines a function; return sends a value back; a function without return gives None.
- Positional arguments match by order; keyword arguments match by name; default arguments are used when a value is omitted.
- A local variable exists only inside its function; a global variable is defined outside all functions; global lets a function change a global variable.
- A module is one .py file; a package is a folder of modules with __init__.py; import math.sqrt / from math import sqrt.
- arr.shape gives the dimensions of a NumPy array, as a tuple; arr.ndim gives the number of dimensions.

**Exam tip:** Use the exact keywords: def, return, global, import, __init__.py, shape. For every argument or scope answer, write the call and its output. For a package answer, draw the folder structure first, then show a dotted import.

---
