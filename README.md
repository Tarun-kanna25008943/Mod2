# EX-01 Program to Print "LINUX" n Number of Times

## AIM:
To write a C program that reads a number n from the user and prints the string "LINUX" n number of times.

## ALGORITHM:
1. Start
2. Declare an integer variable n to store the number of repetitions.
3. Prompt the user to enter the value of n.
4. Read the value using scanf.
5. Use a for loop that runs from 1 to n.
6. Inside the loop, print the string "LINUX" each time.
7. Stop

## PROGRAM:
```
#include <stdio.h>

int main()
{
    int N;
    printf("Enter the number of times it should print: ");
    scanf("%d",&N);
    for(int i = 1;i<=N;i++)
    {
        printf("LINUX\n");
    }
    return 0;
}
```

## OUTPUT:

<img width="654" height="244" alt="image" src="https://github.com/user-attachments/assets/256ae80a-9fbe-4cfe-9833-d85511388475" />


## RESULT:

The program successfully reads the number n from the user and prints the string "LINUX" the specified number of times using a loop.


# EX-02 Program to Print Number Pattern

## AIM:
To write a C program that prints the following number pattern using nested loops:

12345

4321

123

21

1

## ALGORITHM:
1. Start
2. Declare integer variables i and j for loop control.
3. Use a for loop to print each line of the pattern based on the line number.
4. For odd-numbered lines (1, 3, 5, ...), print numbers in increasing order.
5. For even-numbered lines (2, 4, ...), print numbers in decreasing order.
6. Use nested loops — outer loop for rows, inner loop for printing numbers.
7. Stop

## PROGRAM:
```
#include <stdio.h>

int main()
{
    int N=5,row,col;
    
    printf("The pattern is: \n");
    for(row=1;row<=N;row++)
    {
        int temp = 1;
        int temp1 = N;
        int temp2 = 2;
        for(col=N;col>=row;col--)
        {
            if(row%2==1)
            {
                printf("%d",temp);
                temp++;
            }
            else if(row==2)
            {
                temp1--;
                printf("%d",temp1);
            }
            else
            {
                printf("%d",temp2);
                temp2--;
            }
        }
        printf("\n");
    }
}
```

## OUTPUT:

<img width="682" height="247" alt="image" src="https://github.com/user-attachments/assets/edfe469a-3a98-4af6-9f12-04b9f49b2361" />

## RESULT:

The program successfully prints the required number pattern using nested loops and conditional statements.

# EX-03 Program to Perform Addition and Subtraction Using Functions

## AIM:
To write a C program that performs addition and subtraction of two numbers a and b using user-defined functions.

## ALGORITHM:

1. Start
2. Declare two integer variables a and b to store the input numbers.
3. Create two user-defined functions:
4. int add(int x, int y) → returns the sum of x and y.
5. int subtract(int x, int y) → returns the difference between x and y.
6. In the main() function:
7. Read the values of a and b from the user.
8. Call the add() and subtract() functions.
8. Display the results.
10. Stop

## PROGRAM:
```
#include <stdio.h>

void AddSub();

int main()
{
	printf("Enter the two numbers: ");
    AddSub();
    return 0;
}

void AddSub()
{
    int num1,num2;
    scanf("%d %d",&num1,&num2);
    printf("Addition: %d\n",num1+num2);
    printf("Subtraction: %d",num1-num2);
}
```

## OUTPUT:

<img width="656" height="155" alt="image" src="https://github.com/user-attachments/assets/701978a5-d7f8-4ceb-bdea-70004656f819" />


## RESULT:

The program successfully performs addition and subtraction of two numbers using user-defined functions and displays the results correctly.

# EX-04 Program to Find the Sum of Odd Digits in a Given Range

## AIM:
To write a C program to find the sum of all odd digits in a given range using a for loop.

## ALGORITHM:
1. Start
2. Declare integer variables start, end, i, and sum.
3. Initialize sum = 0.
4. Prompt the user to enter the starting and ending values of the range.
5. Use a for loop to iterate from start to end.
6. Inside the loop, check whether each number is odd using the condition i % 2 != 0.
7. If the condition is true, add the number to sum.
8. After the loop ends, display the value of sum.
9. Stop

## PROGRAM:
```
#include <stdio.h>

int main()
{
    int num1,num2,sum=0;
    printf("Enter the two numbers: ");
    scanf("%d %d",&num1,&num2);
    for(int i = num1;i<=num2;i++)
    {
        if(i%2==1)
        {
            printf("%d  ",i);
            sum = sum + i;
        }
    }
    printf("\n%d",sum);
    return 0;
}
```

## OUTPUT:

<img width="665" height="148" alt="image" src="https://github.com/user-attachments/assets/2fe621c6-8e4c-4996-8534-ca00d5245223" />


## RESULT:
The program successfully reads the range from the user and finds the sum of all odd numbers within the given range using a for loop.

# EX - 05 Program to Check Whether 2150 is a Leap Year or Common Year Using Conditional Operator

## AIM:
To write a C program to check whether the year 2150 is a leap year or a common year using the conditional (ternary) operator.

## ALGORITHM:
1. Start
2. Declare an integer variable year.
3. Assign year = 2150.
4. Apply the leap year condition:
5. A year is a leap year if it is divisible by 400, or if it is divisible by 4 but not by 100.
6. Use a ternary operator to check the condition and print whether it is a Leap Year or Common Year.
7. Stop

## PROGRAM:
```
#include <stdio.h>

int main()
{
    int year;
    int leap;
    printf("Enter the year: ");
    scanf("%d",&year);
    leap = (year%4==0)? 1 : 2;
    if(leap == 1)
    {
        printf("LEAP YEAR");
    }
    else
    {
        printf("COMMON YEAR");
    }
    return 0;
}
```

## OUTPUT:

<img width="663" height="126" alt="image" src="https://github.com/user-attachments/assets/018897ab-e1ee-4a16-9f38-1f4c4ba8ac2b" />

## RESULT:
The program successfully checks whether the year 2150 is a leap year or a common year using the conditional (ternary) operator, and displays the correct result.
