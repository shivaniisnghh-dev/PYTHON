# Assignment while loop

Task: Guess the Number Game

Description: Write a Python program that generates a random number between 1 and 100. The user should then repeatedly guess the number until they guess it correctly. After each guess, the program should provide feedback to the user, indicating whether their guess is too high, too low, or correct. Once the correct number is guessed, the program should print the number of attempts it took the user to guess the correct number.

Hints:

1.Use a while loop to repeatedly prompt the user for their guess until they guess the correct number. 2.Use the random module to generate a random number between 1 and 100. 3.Provide feedback to the user after each guess, indicating whether their guess is too high, too low, or correct. 4.Count the number of attempts it takes the user to guess the correct number and print this count when the correct number is guessed.


```python
import random
random_num = random.randint(1, 100)
```


```python
print(random_num)
attempts = 0
while True:
    guess = int(input("enter your gueess number: "))
    attempts += 1

    if guess > random_num:
        print("Too High")
        
    elif guess < random_num:
        print("Too Low")
        
    else:
        print("Correct Guess")
        print("Total attempts:", attempts)
        break
```

    76
    

    enter your guees number:  22
    

    Too Low
    

    enter your guees number:  33
    

    Too Low
    

    enter your guees number:  88
    

    Too High
    

    enter your guees number:  76
    

    Correct Guess!
    Total attempts: 4
    
