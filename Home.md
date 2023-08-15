```
Author: jonathansel
Branch: homework_3
Commit: b002fc45656654a567c8fc621508811bb7742799
```
# Test results
| Homework Name | Task Name | Test Name | Result |
|---|---|---|:---:|
| Example homework | Example task | Ls output test | ✅ |
|  | Copy of the example (fill me) | Ls output test | ✅ |
| Homework 2 | Fortune teller | Build binary | ✅ |
|  |  | Fortune telling checks out for you in spring | ✅ |
|  |  | Fortune telling checks out for me in autumn | ✅ |
| Homework 3 | Guessing game | Build binary | ✅ |
|  |  | Guess 1 out of 1 numbers | ✅ |
|  |  | Guess after some searching | ❌ |

# Encountered errors

<details><summary><b>Homework 3 | Guessing game | Guess after some searching</b></summary>


**`Status code`** 13

**`Input`**
```
echo 1 1 0 2 1 | ./guessing_game
```

**`Output mismatch`**
```diff
--- Actual output

+++ Expected output

@@ -4,5 +4,5 @@

 Please provide the largest number:
 I've generated a number. Try to guess it!
 Please provide the next guess: Your number is too small. Try again!
-Please provide the next guess: Your number is too big. Try again!!
+Please provide the next guess: Your number is too big. Try again!
 Please provide the next guess: You've done it! You guessed the number 1 in 3 guesses!

```

**`stdout`**
```
Welcome to the GUESSING GAME!
I will generate a number and you will guess it!
Please provide the smallest number:
Please provide the largest number:
I've generated a number. Try to guess it!
Please provide the next guess: Your number is too small. Try again!
Please provide the next guess: Your number is too big. Try again!!
Please provide the next guess: You've done it! You guessed the number 1 in 3 guesses!

```


--------

</details>

--------
With ❤️ from Homework Bot 🤖
