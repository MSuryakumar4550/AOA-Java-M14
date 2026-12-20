
# EX 4B – Frog Jump using Dynamic Programming

## DATE:
20/12/2026

## AIM:
To write a Java program to find the number of distinct ways a frog can reach the top of an n-step staircase when it can jump either 1 or 2 steps at a time, using Dynamic Programming.

## Algorithm
1. Read the number of steps `n` from the user.
2. Initialize the base cases: `dp[0] = 1` and `dp[1] = 1`.
3. For each step from 2 to n, calculate the number of ways using `dp[i] = dp[i-1] + dp[i-2]`.
4. Continue the calculation until the n-th step is reached.
5. Print `dp[n]` as the total number of distinct ways to reach the top.

## Program:
```java
/*
Program to find the number of ways for Frog Jump using Dynamic Programming
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter the number of steps: ");
        int n = sc.nextInt();

        int[] dp = new int[n + 1];

        // Base cases
        dp[0] = 1;

        if (n >= 1) {
            dp[1] = 1;
        }

        // Calculate number of ways
        for (int i = 2; i <= n; i++) {
            dp[i] = dp[i - 1] + dp[i - 2];
        }

        System.out.println("Number of distinct ways: " + dp[n]);

        sc.close();
    }
}
```

## Output:
```text
Input:
Enter the number of steps: 5

Output:
Number of distinct ways: 8
```

Another Example:
```text
Input:
Enter the number of steps: 4

Output:
Number of distinct ways: 5
```

## Result:
The Java program was successfully executed using Dynamic Programming to calculate the number of distinct ways the frog can reach the top, and the expected output was verified.
