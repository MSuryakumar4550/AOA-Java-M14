
# EX 4A – Maximum Circular Subarray Sum using Kadane's Algorithm

## DATE:
20/12/2026

## AIM:
To write a Java program to find the maximum sum of a contiguous subarray in a circular array using Kadane's Algorithm. The subarray may wrap around from the end of the array to the beginning.

## Algorithm
1. Read the number of elements and the array elements from the user.
2. Initialize the total sum, maximum sum, minimum sum, maximum ending sum and minimum ending sum.
3. Traverse the array using Kadane's Algorithm to calculate the maximum subarray sum and minimum subarray sum.
4. If all elements are negative, return the maximum subarray sum to avoid selecting an empty subarray.
5. Otherwise, calculate the circular maximum sum by subtracting the minimum subarray sum from the total sum. Print the maximum of the circular and non-circular sums.

## Program:
```java
/*
Program to find Maximum Circular Subarray Sum using Kadane's Algorithm
Developed by: Suryakumar M
Register Number: 212224040340
*/

import java.util.Scanner;

public class Main {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        System.out.print("Enter the number of buildings: ");
        int n = sc.nextInt();

        int[] arr = new int[n];

        System.out.println("Enter the net energy values:");

        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextInt();
        }

        long totalSum = 0;

        long maxEnding = arr[0];
        long maxSum = arr[0];

        long minEnding = arr[0];
        long minSum = arr[0];

        totalSum = arr[0];

        // Apply Kadane's Algorithm
        for (int i = 1; i < n; i++) {

            totalSum += arr[i];

            maxEnding = Math.max(arr[i], maxEnding + arr[i]);
            maxSum = Math.max(maxSum, maxEnding);

            minEnding = Math.min(arr[i], minEnding + arr[i]);
            minSum = Math.min(minSum, minEnding);
        }

        long result;

        // Handle the case where all elements are negative
        if (maxSum < 0) {
            result = maxSum;
        } else {
            long circularSum = totalSum - minSum;
            result = Math.max(maxSum, circularSum);
        }

        System.out.println("Maximum circular subarray sum: " + result);

        sc.close();
    }
}
```

## Output:
```text
Input:
Enter the number of buildings: 5
Enter the net energy values:
1 -2 3 -2 5

Output:
Maximum circular subarray sum: 7
```

Another Example:
```text
Input:
Enter the number of buildings: 4
Enter the net energy values:
-3 -2 -5 -1

Output:
Maximum circular subarray sum: -1
```

## Result:
The Java program was successfully executed using Kadane's Algorithm to find the maximum circular subarray sum, and the expected output was verified.
