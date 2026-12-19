# Conditional Statements in Python: Even or Odd Checker

## 🎯 Aim
To write a Python program to check whether the given number is **even** or **odd** using `if...else` statements.

## 🧠 Algorithm
1. Get an input from the user.
2. Convert the input to an integer and store it in a variable `a`.
3. Use the modulo operator `%` to check if `a % 2 == 0`.
   - If true, print `"EVEN"`.
   - Else, print `"ODD"`.
4. End the program.

## 🧾 Program
~~~
a=int(input())
if a%2==0 and a>=25 :
    print(f"""{a} is an Even number
{a} is greater than or equal to 25""")
elif a%2==0 and a<25:
    print(f"""{a} is an Even number
{a} is lesser than 25""")
else:
    print(f"{a} is NOT an Even number")
~~~
## Output

<img width="792" height="355" alt="image" src="https://github.com/user-attachments/assets/864180aa-0064-449b-9921-8bc4258fe24a" />

## Result
Thus, to check whether the given number is even or odd using if...else statements has been successfully executed.
