
# EX 4D – Longest Common Subsequence using Dynamic Programming

## DATE:
20/12/2026

## AIM:
To write a Java program to find the length of the longest common subsequence of two given strings using Dynamic Programming.

## Algorithm
1. Read two strings, `text1` and `text2`, from the user.
2. Find the lengths of both strings and create a 2D DP array of size `(m + 1) × (n + 1)`.
3. Initialize the first row and first column with zeros.
4. If the characters match, set `dp[i][j] = 1 + dp[i-1][j-1]`. Otherwise, set `dp[i][j] = max(dp[i-1][j], dp[i][j-1])`.
5. Return `dp[m][n]` as the length of the longest common subsequence and display the result.

## Program:
```java
/*
Program to find the Longest Common Subsequence using Dynamic Programming
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.Scanner;

public class Main {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        String text1 = sc.nextLine();
        String text2 = sc.nextLine();

        int m = text1.length();
        int n = text2.length();

        int[][] dp = new int[m + 1][n + 1];

        for (int i = 1; i <= m; i++) {
            for (int j = 1; j <= n; j++) {

                if (text1.charAt(i - 1) == text2.charAt(j - 1)) {
                    dp[i][j] = 1 + dp[i - 1][j - 1];
                } else {
                    dp[i][j] = Math.max(
                        dp[i - 1][j],
                        dp[i][j - 1]
                    );
                }
            }
        }

        System.out.println("Length of Longest Common Subsequence: " + dp[m][n]);

        sc.close();
    }
}
```

## Output:
```text
Input:
abcde
ace

Output:
Length of Longest Common Subsequence: 3
```

## Result:
The Java program was successfully executed to find the length of the Longest Common Subsequence using Dynamic Programming, and the expected output was verified.
