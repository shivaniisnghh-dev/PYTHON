# if else assignment 

1.Take a number from the user and check whether it is positive or negative.


```python
num = int(input("enter a number"))
if num == 0:
    print("number is zero")
elif num > 0:
    print("number is positive")
else:
    print("number is nigative")
```

    enter a number 3
    

    number is positive
    

2.Take a number and check whether it is even or odd.


```python
num = int(input("enter a number"))
if num % 2 == 0:
    print("even")
else:
    print("odd number")
```

    enter a number 3
    

    odd number
    

3.Take a number and check whether it is greater than 10 or not.


```python
num = int(input("enter a number"))
if num >10:
    print("number is grater then 10")
elif num == 10:
    print("number is zero")
else:
    print("number is less thaan 0")
```

    enter a number 3
    

    number is less thaan 0
    

4.Take age as input and check whether the person is eligible to vote.


```python
age = int(input("enter your age"))
if age >= 18:
    print("eligible")
else:
    print("not eligible")
```

    enter your age 56
    

    eligible
    

5.Take marks as input and check whether the student passed or failed (passing marks = 40).


```python
marks = int(input("enter your marks"))
if marks >= 40:
    print("pass")
else:
    print("fail")
```

    enter your marks 67
    

    pass
    

6.Take two numbers and print which one is greater.


```python
num1 = int(input("enter fiest number"))
num2 = int(input("enter second number"))
if num1 > num2:
    print("num1 is grater")
elif num1 == num2:
    print("both are equal")
else:
    print("num2 is grater")
```

    enter fiest number 3
    enter second number 4
    

    num2 is grater
    

7.Take a number and check whether it is divisible by 5.


```python
num = int(input("enter a number"))
if num % 5 == 0:
    print("divisible by 5")
else:
    print(" not divisible by 5")
```

    enter a number 20
    

    divisible by 5
    

8. Take a number and check whether it is zero or not.


```python
num = int(input("enter a number"))
if num == 0:
    print("number is 0")
else:
    print("number is not 0")
```

    enter a number 0
    

    number is 0
    

9. Take three numbers and find the largest among them.


```python
num = int(input("enter 1st number"))
num1 = int(input("enter 2nd number"))
num2 = int(input("enter 3rd number"))
if (num > num1 ) and (num > num2):
    print(num,"is largest")
elif (num1 > num ) and (num1 > num2):
    print(num1,"is largest")
elif num == num2 == num3:
    print("numbers are equal")
else:
    print(num2,"is largest")    
```

    enter 1st number 3
    enter 2nd number 4
    enter 3rd number 5
    

    5 is largest
    

10.Take a year as input and check whether it is a leap year.


```python
year = int(input("enter year"))
if (year % 400 == 0) or (year % 100 == 0 or year % 4 == 0):
    print(year,"year is leap year")
else:
    print(year,"is not leap year")
```

    enter year 2001
    

    2001 is not leap year
    

11. Take
marks and assign grade:
90
and above → A
75
to 89 → B
50
to 74 → C
Below
50 → Fail


```python
marks = int(input("enter your marks"))
if marks >= 90:
    print("A")
elif marks > 75:
     print("B")
elif marks > 50:
     print("C")
else:
    print("fail")
```

    enter your marks 4
    

    fail
    

12.  Take a character as input and check whether it is a vowel or consonant.


```python
char = str(input("enter a charector"))
if char in("a" , "e" , "i" , "o" ,"u" , "A" , "E" , "I" , "O" ,"U"):
    print("vowel")
else:
    print("consonent")
```

    enter a charector a
    

    vowel
    

13.Take two numbers and find the smallest among them.


```python
num1 = int(input("enter 1st number"))
num2 = int(input("enter 2nd number"))
if num1 == num2:
    print("both are equal number")
elif num1 > num2:
    print(num2,"smallest number")
else:
    print(num1,"smallest number")
```

    enter 1st number 3
    enter 2nd number 4
    

    3 smallest number
    

14.Take a number and check whether it is a multiple of both 3 and 7.


```python
num = int(input("enter a number"))
if (num % 7 == 0):
    print("divisible by 7")
elif (num % 4 == 0):
    print("divisible by 4")
else:
    print(" not multiple of both 3 and 7")
```

    enter a number 77
    

    divisible by 7
    

15.  Create
a simple calculator:
. Take two
numbers and an operator (+, -, *, /)


```python
num = int(input("ener first number"))
print("first number is",num)
num2 = int(input("enter second number"))
print("second number is",num2)
operator = input("enter a operator { + , - , * ,% }")
print("second number is",num2)
if operator == "+":
    print(num + num2)
elif operator == "-":
    print(num - num2)
elif operator == "*":
    print(num * num2)
elif operator == "/":
    if (num == 0) or (num2 == 0):
        print("0")
    else:
        print(num / num2)
else:
    print(operator,"is invalid operator")
```

    ener first number 5
    

    first number is 5
    

    enter second number 4
    

    second number is 4
    

    enter a operator { + , - , * ,% } +
    

    second number is 4
    9
    


```python

```
