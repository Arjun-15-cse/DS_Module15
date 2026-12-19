# EX 13 Sort a String Array Alphabetically Using Arrays.sort().
## DATE: 24-11-2026
## Developed by: Arjun K
## RegisterNumber: 212224040028
## AIM:
To write a Java program to sort a String array alphabetically using `Arrays.sort()`.

## Algorithm
1. Start the program and import `java.util.*`.
2. Read integer `n`, the number of strings, using `Scanner`, and consume the trailing newline with `sc.nextLine()`.
3. Allocate a `String` array `arr` of size `n`.
4. Loop `i` from `0` to `n - 1` and store `sc.nextLine().trim()` in `arr[i]`.
5. Call `Arrays.sort(arr)` to sort the array in lexicographical (ASCII/alphabetical) order.
6. Print `"Sorted Strings:"` followed by each element of `arr` on a new line.
7. Close the `Scanner` and stop the program.

## Program:
```java
/*
Program to sort a String array alphabetically using Arrays.sort()
*/
import java.util.*;

public class SortStringArray {
    public static void sortAndPrintStrings(Scanner sc) {
        int n = sc.nextInt();
        sc.nextLine();
        String arr[] = new String[n];
        for (int i = 0; i < n; i++) {
            arr[i] = sc.nextLine().trim();
        }
        Arrays.sort(arr);
        System.out.println("Sorted Strings:");
        for (String s : arr) {
            System.out.println(s);
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        sortAndPrintStrings(sc);
        sc.close();
    }
}
```
## output:

<img width="954" height="373" alt="image" src="https://github.com/user-attachments/assets/30cbe8de-9bae-455e-8aef-0961faa5f928" />

## result:
Thus, the Java program to sort a String array alphabetically using Arrays.sort() is implemented successfully.
