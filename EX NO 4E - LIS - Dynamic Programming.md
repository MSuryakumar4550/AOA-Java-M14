
# EX 4E – Longest Increasing Subsequence using Dynamic Programming

## DATE:
20/12/2026

## AIM:
To write a Java program to find the length of the longest strictly increasing subsequence in a given integer array using Dynamic Programming.

## Algorithm
1. Read the size of the array and its elements from the user.
2. Create a DP array where each element is initialized to 1, representing a subsequence containing that element.
3. Traverse the array using two nested loops.
4. If `nums[i] > nums[j]`, update `dp[i] = max(dp[i], dp[j] + 1)`.
5. Find and display the maximum value in the DP array as the length of the longest increasing subsequence.

## Program:
```java
/*
Program to find the Longest Increasing Subsequence using Dynamic Programming
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        int n = sc.nextInt();
        int[] nums = new int[n];

        for (int i = 0; i < n; i++) {
            nums[i] = sc.nextInt();
        }

        int[] dp = new int[n];

        for (int i = 0; i < n; i++) {
            dp[i] = 1;
        }

        int maxLength = 1;

        for (int i = 1; i < n; i++) {
            for (int j = 0; j < i; j++) {
                if (nums[i] > nums[j]) {
                    dp[i] = Math.max(dp[i], dp[j] + 1);
                }
            }

            maxLength = Math.max(maxLength, dp[i]);
        }

        System.out.println("Length of Longest Increasing Subsequence: " + maxLength);

        sc.close();
    }
}
```

## Output:
```text
Input:
8
10 9 2 5 3 7 101 18

Output:
Length of Longest Increasing Subsequence: 4
```

## Result:
The Java program was successfully executed to find the length of the Longest Increasing Subsequence using Dynamic Programming, and the expected output was verified.
