1. Write a for loop to print numbers from 1 to 10.


```python
for i in range(1,11):
    print(i)
```

    1
    2
    3
    4
    5
    6
    7
    8
    9
    10
    

2. Write a for loop to print numbers from 10 to 1.


```python
for i in range(10,0,-1):
    print(i)
```

    10
    9
    8
    7
    6
    5
    4
    3
    2
    1
    

3. Write a for loop to print all even numbers from 1 to 20.


```python
for i in range(1,20):
    if i % 2 == 0:
        print(i)
```

    2
    4
    6
    8
    10
    12
    14
    16
    18
    

4. Write a for loop to print all odd numbers from 1 to 15.


```python
for i in range(1,15):
    if i % 2 != 0:
        print(i)
```

    1
    3
    5
    7
    9
    11
    13
    

5. Write a for loop to print your name 5 times.


```python
name = input("enter your name")
for i in range(1,6):
    print(name)
```

    enter your name shivani
    

    shivani
    shivani
    shivani
    shivani
    shivani
    

6. Write a for loop to print the multiplication table of 7.


```python
num = int(input("enter a number"))
for i in range(1,11):
    print(num ,"*",i ,"=",i*num)
```

    enter a number 4
    

    4 * 1 = 4
    4 * 2 = 8
    4 * 3 = 12
    4 * 4 = 16
    4 * 5 = 20
    4 * 6 = 24
    4 * 7 = 28
    4 * 8 = 32
    4 * 9 = 36
    4 * 10 = 40
    

7. Write a for loop to find the sum of numbers from 1 to 50.


```python
sum = 0
for i in range(1,51):
    sum = sum + i
print(sum)
```

    1275
    

8. Write a for loop to find the factorial of a given number.


```python
fact = 1
num = int(input("enter a number"))
for i in range(1,num+1):
    fact = fact * i
    print(fact)
```

    enter a number 5
    

    1
    2
    6
    24
    120
    

9. Write a for loop to print each element of a list.


```python
list = [1,22,32,23,43,421]
for i in list:
    print(i)    
```

    1
    22
    32
    23
    43
    421
    

10. Write a for loop to find the largest number in a list.


```python
list = [1,22,32,23,43,421]
larggest = list[0]
for i in list:
    if i > larggest:
        larggest = i
        print(larggest)
```

    22
    32
    43
    421
    

11. Write a for loop to count the number of elements in a list.


```python
list = [1,22,32,23,43,421]
count = 0
for i in list:
    count = count+1
print(count)
```

    6
    

12. Write a for loop to print squares of numbers from 1 to 10.


```python
for i in range(1,10):
    print(i ** 2)
```

    1
    4
    9
    16
    25
    36
    49
    64
    81
    

13. Write a for loop to reverse a string.


```python
string = str(input("Enter a string"))
reverse_str = ""
for char in string:
    reverse_str = char + reverse_str
print(reverse_str)
```

    Enter a string asdf
    

    fdsa
    

14. Write a for loop to count vowels in a string.


```python
string = str(input("Enter a string"))
count = 0
for vowel in string:
    count += 1
print(count)
```

    Enter a string asdf
    

    4
    

15. Write a for loop to print numbers from 1 to 20 but stop when the number is 12 (use
break).


```python
for i in range(1,21):
    print(i)
    if i == 12:
        break        
```

    1
    2
    3
    4
    5
    6
    7
    8
    9
    10
    11
    12
    

16. Write a for loop to print numbers from 1 to 20 but skip multiples of 4 (use continue).


```python
for i in range(1,20):
    if i % 4 == 0:
        continue
    print(i)
```

    1
    2
    3
    5
    6
    7
    9
    10
    11
    13
    14
    15
    17
    18
    19
    

17. Write a for loop to search for a number in a list and stop when it is found (use break).


```python
num = int(input("enter a number"))
list = [1,2,4,3,6,5,7,8]
for i in list:
    if num == i:
        print(num,"found")
        break
```

    enter a number 3
    

    3 found
    

18. Write a for loop to print characters of a string but skip vowels (use continue).


```python
#,,first method
string = str(input("enter a string"))
print(string)
for i in string:
    if i == 'a' or i == 'A':
        continue
    if i == 'e' or i == 'E':
        continue
    if i == 'i' or i == 'I':
        continue
    if i == 'o' or i == 'O':
        continue
    if i == 'u' or i == 'U':
        continue
    print(i)
```

    enter a string Aashish
    

    Aashish
    s
    h
    s
    h
    


```python
#,,second method
string = str(input("enter a string"))
print(string)
for i in string:
    if i in "aeiouAEIOU":
        continue
    print(i)
```

    enter a string Aashish
    

    Aashish
    s
    h
    s
    h
    

19. Write a for loop to print numbers from 1 to 50 and stop when a number divisible by 9
is found (use break).


```python
for i in range(1,51):
    print(i)
    if i % 9 == 0:
        break
```

    1
    2
    3
    4
    5
    6
    7
    8
    9
    
