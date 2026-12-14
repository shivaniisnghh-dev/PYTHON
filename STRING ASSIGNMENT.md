# STRING ASSIGNMENT

1. Create a string "Python Programming" and print only "Programming" using slicing.


```python
my_string = 'python programming'
print(my_string[7::])
```

    programming
    

2. From "Hello World", print "World" using negative indexing.


```python
my_string = 'hello world'
print(my_string[-5::])
```

    world
    

3. Given text = "Developer", print every second character using slicing.


```python
my_string = 'developer'
print(my_string[::2])
```

    dvlpr
    

4. Reverse the string "OpenAI" using slicing.


```python
my_string = 'OpenAI'
print(my_string[::-1])
```

    IAnepO
    

5. Extract "gram" from "Programming" using slicing.


```python
my_string = 'programming'
print(my_string[3:7:])
```

    gram
    

6. Given text = "Data Science", replace "Science" with "Analysis".


```python
my_string = 'data science'
print(my_string.replace('science' , 'Analysis'))
```

    data Analysis
    

7. Convert "python is fun" into uppercase and store it in a new variable.


```python
string = 'python is fun'
new_string = print(string.upper())
```

    PYTHON IS FUN
    

8. Convert "WELCOME" into lowercase and print it.


```python
my_string = 'WELCOME'
print(my_string.lower())
```

    welcome
    

9. Count how many times "e" appears in "experience".


```python
my_string = 'experience'
print(my_string.count('e'))
```

    4
    

10. Find the index of "a" in "banana" (first occurrence).


```python
my_string = 'banana'
print(my_string.index('a'))
```

    1
    

11. Remove leading and trailing spaces from " Hello Python ".


```python
string = ' hello python '
print(string.strip())
```

    hello python
    

12. Replace all spaces in "I love coding" with _.


```python
my_string = 'i love codding'
print(my_string.replace(' ' , '_'))
```

    i_love_codding
    

13. From "ABCDEFGHIJ", extract "CDEFG" using slicing.


```python
my_string = 'ABCDEFGHIJ'
print(my_string[2:7:])
```

    CDEFG
    

14. Print the last 4 characters of "JavaScript".


```python
my_string = 'JavaScript'
print(my_string[:4:])
```

    Java
    

15. From "FullStack", print characters from index 1 to second last.


```python
my_string = 'FULLSTACK'
print(len(my_string))
print(my_string[1:8:])
```

    9
    ULLSTAC
    

16. Create variables: name = "Aman", age = 25. Use f-string to print "My name is Aman and I am 25
years old".


```python
name = 'aman'
age = 25
print(f"my name is {name} and my age is {age}" )
```

    my name is aman and my age is 25
    

17. Create variables: apples = 3, bananas = 2. Use .format() to print "I have 3 apples and 2
bananas".


```python
apples = 3
bananas = 2
print("I have {} apples and {} bananas".format(apples , bananas))
```

    I have 3 apples and 2 bananas
    

18. Print the string: This is "Python" using escape characters.


```python
print('this is "python"')
```

    this is "python"
    

19. Create a multi-line string for an address using triple quotes.


```python
address = '''name
s/o
city'''
print(address)
```

    name
    s/o
    city
    

20. Print a string with a new line using \n.


```python
print('this is first line\nand this is second line')
```

    this is first line
    and this is second line
    

21. Convert "hello world" into "Hello World" using string methods.


```python
my_string = 'hello world'
print(my_string.title())
```

    Hello World
    

22. Swap the case of "PyThOn".


```python
string =  "PyThOn"
print(string.swapcase())
```

    pYtHoN
    

23. Find the length of "Artificial Intelligence".


```python
string = 'Artificial Intelligence'
print(len(string))
```

    23
    

24. From "MachineLearning", extract "Learning" using slicing.


```python
string = "MachineLearning"
print(string[7::])
```

    Learning
    

25. Print characters from index 2 to 8 in "DataAnalytics".


```python
string = "DataAnalytics"
print(string[2:8:])
```

    taAnal
    

26. Replace "2024" with "2025" in "Happy New Year 2024".


```python
string = 'happy new year 2024'
print(string.replace('2024','2025'))
```

    happy new year 2025
    

27. Find the position of "@" in "user@gmail.com".


```python
string = "user@gmail.com"
print(string.find('@'))
```

    4
    

28. Convert "123" (string) into integer.


```python
string = '123'
print(type(string))
string2 = int(string)
print(type(string2))
```

    <class 'str'>
    <class 'int'>
    

29. Convert integer 456 into string and concatenate with "Number: ".


```python
string = 456
string2 = str(string)
result = (string2 + 'number')
print(result)
```

    456number
    

30.remove all occurences of "a" from "banana" using string method


```python
string = 'banana'
print(string.replace('a',''))
```

    bnn
    


```python

```
