1. What is Python, do you know who created Python?
ANS-Python is a high-level, interpreted programming language. It was created by Guido van Rossum.

2. Tell me when was the first version of python released? What is the current version of Python.
ANS-Python was first released in 1991. Python 3.15 is the current major version.

3. Where is Python being used? Tell me the areas?
ANS-Python is used in web development, data science, machine learning, AI, automation, testing, and software development.

5. What is PEP 8,and why do developers use it?
ANS-PEP 8 is the official coding style guide for Python. It helps developers write clean and readable code.\
       Developers use it to write clean, readable, and consistent code, making it easier for teams to understand and maintain the code.

6. What is pip and why do we use it?
ANS-pip is Python's package manager. It is used to install and manage Python libraries.

7. What is the difference between high-level and low-level languages? Give an example of each.
ANS-*High-Level Language: Easy for humans to read and write. Example: Python.
    *Low-Level Language: Close to machine language and harder to understand. Example: Assembly Language.

8. What is the difference between an interpreted language and a compiled language? Explain with examples.
ANS-*Interpreted Language: Executes code line by line. Example: Python.
    *Compiled Language: Converts the whole program into machine code before execution. Example: C, C++.

9. What is the difference between statically typed and dynamically typed language? Explain with examples.
ANS-*Statically Typed: Type is declared before execution. Example: Java.(INT X=5)
    *Dynamically Typed: Type is decided at runtime. Example: Python.(A=2)

10. What is the difference between strongly typed and weakly typed language? Explain with examples.
ANS-*Strongly Typed: Does not automatically mix different data types. Python is strongly typed.EXA-PYTHON("10" + 20   # Error)
    *Weakly Typed: Automatically converts data types when needed.EXA-JAVASCRIPT("10" + 200 UTPUT=10200)

11. How does CPython run a Python program end to end? Explain Each One
a) Source File?
b) Byte code(.pyc file)?
c)  PVM?
d) __pycach__?
ANS-*SOURCE FILE-The .py file that contains Python code is called the source file.
*Bytecode (.pyc)-Python converts source code into bytecode. Bytecode is stored in a .pyc file.
*PVM-PVM (Python Virtual Machine) executes the bytecode.
*pycache-It is a folder where Python stores .pyc files.
Flow:
Plain Text
Source Code (.py)
↓
Bytecode (.pyc)
↓
PVM
↓
Output


Python Source File
      (.py)
         |
         v
   Python Compiler
         |
         v
   Bytecode (.pyc)
         |
         v
   __pycache__
   (stores .pyc)
         |
         v
Python Virtual Machine
       (PVM)
         |
         v
       Output

12. Why do we say that  CPython is compiled as well as interpreted language?
ANS-CPython first compiles Python code into bytecode and then interprets the bytecode using PVM. Therefore, it is both compiled and interpreted.

13. What are the differences among CPython, PyPy, Jython, and IronPython? Explain with examples.
ANS-*CPython-The default and most widely used Python implementation.
    *PyPy-Faster than CPython because it uses JIT compilation.
    *Jython-Python implementation that runs on the Java platform (JVM).
    *IronPython-Python implementation that runs on the .NET platform.

14. What are variables and keywords in Python? Tell me Five Naming rule of variable in Python.
ans-*VARIABLE-A variable is a name used to store data.  EXA-name = "Rahul"
    *KEYWORDS-Keywords are reserved words with special meanings.  EXA-IF ,ELSE,PRINT ETC

    ----Variable Naming Rules
1.Must start with a letter or underscore.
2.Cannot start with a number.
3.Cannot contain spaces.
4.Cannot use keywords.
5.Variable names are case-sensitive.

15. What are Python's common built-in data types? Name all.
ANS-*Common Built-in Data Types
     int
     float
     complex
     str
     bool
     list
     tuple
     set
     dict
     NoneType

16. Explain Naming conventions. How should Python variables, functions, classes, and constants
be named? Explain snake_case, camelCase, PascalCase, and UPPER_SNAKE_CASE
(SCREAMING_SNAKE_CASE).
ANS-(1)snake_case=Used for variables and functions.
    Python
    student_name
    calculate_salary()

    (2)camelCase=Python
                 studentName
    (3)PascalCase=Used for class names.
       Python
       StudentDetails
    
    (4)UPPER_SNAKE_CASE=Used for constants.
       Python
       MAX_SIZE = 100

17. What is the difference between type () and isinstance()? Explain with examples.
ANS-*type() = Returns the exact type.
         Python
         type(10)
Output:
         Python
         <class 'int'>

*isinstance() = Checks whether an object belongs to a type.
                Python
                isinstance(10, int)
Output:
       Python
       True

18. What is the walrus operator (: =)?
ANS-The walrus operator assigns and returns a value in a single expression.
    Example:Python
    if (n := len("Python")) > 5:
     print(n)
OUTPUT- 6

19. What is the difference between == and is Operator? Explain with examples.
ANS-* == -Checks values.
         Python
         a = [1,2]
         b = [1,2]
    a == b
Output:
      Python
      True
 *is-Checks memory location (object identity).
   Python
   a is b
Output:Python
       False

20. What is the difference between / and // in Python? Explain with positive and negative examples
ANS-* / -Returns float division.
       Python
       10 / 3
Output:
       Python
       3.3333

 * // -Returns floor division.
       Python
       10 // 3
Output:
      Python
       3

Negative example:
                 Python
                  -10 // 3
Output:Python
       -4

21. What is the difference between implicit and explicit type conversion? Explain with examples.
ANS-*implicit conversiion-Done automatically by Python.
    Python
    a = 10
    b = 5.5
    c = a + b
   *Explicit Conversion -Done manually by the programmer.
    Python
    x = "10"
    y = int(x)

22. What are membership, identity, logical, and bitwise operators. Tell me the name of all.
a) How does a chained
   comparison such as a < b < c work?
ANS-*Membership Operators
    Python
    in
    not in
 *Identity Operators
   Python
   is
   is not
 *Logical Operators
  Python
  and
  or
  not
*Bitwise Operators
 Python
  &
  |
  ^
  ~
  <<
  >>
*Chained Comparison
  Python
  a < b < c
  Means:Python
  a < b and b < c

23. What are operator precedence and associativity in Python? Explain how they determine the order in which operators are evaluated, with examples.
ANS- *Operator Precedence -Precedence decides which operator is evaluated first.
    Example:Python
    2 + 3 * 4
Output:
      Python
      14
      (* runs before +)

 *Associativity -Associativity decides the order when operators have the same precedence.
   Example:Python
    10 - 5 - 2
    Evaluated as:Python
    (10 - 5) - 2
Output:Python
       3
