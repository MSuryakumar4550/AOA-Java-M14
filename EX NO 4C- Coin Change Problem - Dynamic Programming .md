
# EX 4C – Coin Change Problem using Dynamic Programming

## DATE:
20/12/2026

## AIM:
To write a Java program to find the minimum number of coins required to make a given amount using Dynamic Programming. If the amount cannot be formed using the given denominations, return -1.

## Algorithm
1. Read the number of coin denominations, the coin values and the target amount from the user.
2. Create a DP array of size `amount + 1` and initialize all elements to a large value.
3. Initialize `dp[0] = 0`, since zero coins are required to make amount zero.
4. For each amount from 1 to the target amount, check every coin denomination. If the coin value is less than or equal to the current amount, update `dp[i] = min(dp[i], dp[i - coin] + 1)`.
5. If `dp[amount]` remains unchanged, print -1; otherwise, print the minimum number of coins required.

## Program:
```java
/*
Program to solve Coin Change Problem using Dynamic Programming
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.Scanner;
import java.util.Arrays;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter the number of coin denominations: ");
        int n = sc.nextInt();

        int[] coins = new int[n];

        System.out.println("Enter the coin denominations:");

        for (int i = 0; i < n; i++) {
            coins[i] = sc.nextInt();
        }

        System.out.print("Enter the target amount: ");
        int amount = sc.nextInt();

        int[] dp = new int[amount + 1];

        // Initialize DP array
        Arrays.fill(dp, amount + 1);

        // Base case
        dp[0] = 0;

        // Calculate minimum coins
        for (int i = 1; i <= amount; i++) {

            for (int coin : coins) {

                if (coin <= i) {
                    dp[i] = Math.min(dp[i], dp[i - coin] + 1);
                }
            }
        }

        if (dp[amount] > amount) {
            System.out.println("Minimum coins required: -1");
        } else {
            System.out.println("Minimum coins required: " + dp[amount]);
        }

        sc.close();
    }
}
```

## Output:
```text
Input:
Enter the number of coin denominations: 3
Enter the coin denominations:
1 2 5
Enter the target amount: 11

Output:
Minimum coins required: 3
```

Another Example:
```text
Input:
Enter the number of coin denominations: 2
Enter the coin denominations:
2 4
Enter the target amount: 7

Output:
Minimum coins required: -1
```

## Result:
The Java program was successfully executed using Dynamic Programming to find the minimum number of coins required to make the given amount, and the expected output was verified.
