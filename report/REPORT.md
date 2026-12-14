# ICS 2175 Lab 03 Report

**Name:** Gloria Mwendwa
**Registration Number:** ENB211-0021/2025
**GitHub:** Joygloria013
**Fork URL:** https://github.com/Joygloria013/kioto-ics2175-lab03
**Pull Request URL:** [Insert pull request URL after creating the PR]

## 1. Objective

The objective of this laboratory was to apply the C programming concepts covered in Weeks 5 to 9. These included variables, constants, data types, type casting, arithmetic operators, selection statements, loops, arrays of calculations, functions, scope and recursion.

The exercises also helped me practise input validation, solving problems using algorithms, compiling programs and checking their outputs.

## 2. Environment

- **Operating system:** Windows 11 Pro
- **Development environment:** Ubuntu through Windows Subsystem for Linux (WSL)
- **Programming language:** C
- **Compiler:** GCC 15.2.0
- **Compilation standard:** C11
- **Editor/terminal:** Linux terminal in WSL

I compiled the programs using GCC with the `-Wall` and `-Wextra` options to check for compiler warnings. All seven standalone programs and the functions source file compiled successfully.

## 3. One bug or programming challenge I addressed per week (Weeks 5–9)

**Week 5 – Variables, constants, data types and conversion**

One challenge was handling integer division when calculating averages. Integer division removes the decimal part, which can produce an inaccurate average. I used type casting when calculating the real average and used an upward-rounding calculation when determining the number of bags required.

**Week 6 – Operators and expressions**

One challenge was calculating the total production cost correctly. I calculated seed, fertiliser and labour costs separately, added them to obtain the subtotal, and then calculated VAT as 16% of the subtotal.

**Week 7 – Selection statements and switch**

One challenge was ensuring that the menu accepted both uppercase and lowercase letters. I handled both cases in the switch statement and used the default case to display an error for an invalid choice. I also checked the moisture classification boundaries carefully.

**Week 8 – Loops and accumulators**

One challenge was making sure the rainfall loop stopped when the sentinel value was entered. I used a sentinel-controlled loop and ensured that invalid rainfall readings were skipped without affecting the total, average or maximum.

For the nested-loop exercise, I used an outer loop for rows and an inner loop for columns to calculate and display the table values.

**Week 9 – Functions, scope and recursion**

One challenge was implementing the functions according to their declarations in `functions.h`. I included the header using the correct include path during compilation. I also used recursion for the factorial function and a static local variable to maintain the ticket sequence between function calls.

## 4. Two tracing questions: how I worked out the answers by hand

**Question 1 – Answer: 21**

I followed the statements in their given order:

1. The initial value of `x` was 6.
2. I added 5, giving 11.
3. I multiplied the result by 2, giving 22.
4. I subtracted the remainder when 22 was divided by 3. The remainder is 1.
5. Therefore, the final value was 22 − 1 = **21**.

**Question 3 – Answer: Adequate**

I used the moisture reading of 58 and compared it with my personal thresholds:

- Dry threshold = 20
- Low threshold = 35
- Adequate threshold = 59

Since 58 is greater than or equal to 35 but less than 59, the correct classification is **Adequate**.

## 5. Reflection

The laboratory helped me understand how C programming concepts can be applied to practical agricultural and engineering calculations. I found input validation, loops and the use of functions important because they make programs more reliable and organised.

The most challenging part was ensuring that each program followed the required input and output format and used the correct personal constants. I also learnt the importance of checking compiler warnings and testing programs before submission.

In future, I would begin testing each exercise immediately after writing it instead of waiting until several exercises are complete. I would also make regular Git commits so that my progress is properly recorded and easier to track.

Overall, this laboratory improved my problem-solving skills, understanding of C programming and confidence in using the terminal and Git for programming assignments.