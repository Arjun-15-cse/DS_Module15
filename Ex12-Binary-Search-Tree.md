# EX 12 Merge Two TreeSets: One Case-Sensitive, One Case-Insensitive, Normalize Before Union.
## DATE: 23-11-2026
## Developed by: Arjun K
## RegisterNumber: 212224040028
## AIM:
To write a Java program to merge two `TreeSet`s after normalizing strings (trimming and converting to lowercase), display the union in sorted order, or print `"No elements found."` if empty.

## Algorithm
1. Start the program and import `java.util.*`.
2. In `readNormalizedSet(Scanner sc)`, read integer `n` and consume the trailing newline with `sc.nextLine()`.
3. Create a `TreeSet<String>`, loop `n` times, read each line trimmed, and add `str.toLowerCase()`.
4. In `mergeAndDisplay(TreeSet<String> set1, TreeSet<String> set2)`, add all elements of `set2` into `set1` using `set1.addAll(set2)`.
5. If `set1` is not empty, print `"Merged normalized TreeSet:"` followed by each element; otherwise, print `"No elements found."`.
6. Close the `Scanner` and stop the program.

## Program:
```java
/*
Program to merge two TreeSets after normalizing strings to lowercase
*/
import java.util.*;

public class MergeTreeSetsNormalize {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        TreeSet<String> set1 = readNormalizedSet(sc);
        TreeSet<String> set2 = readNormalizedSet(sc);
        mergeAndDisplay(set1, set2);
        sc.close();
    }

    public static TreeSet<String> readNormalizedSet(Scanner sc) {
        int n = sc.nextInt();
        sc.nextLine();
        TreeSet<String> set = new TreeSet<>();
        for (int i = 0; i < n; i++) {
            String str = sc.nextLine().trim();
            set.add(str.toLowerCase());
        }
        return set;
    }

    public static void mergeAndDisplay(TreeSet<String> set1, TreeSet<String> set2) {
        // Type your Code Here.
        set1.addAll(set2);
        if (!set1.isEmpty()) {
            System.out.println("Merged normalized TreeSet:");
            for (String x : set1) {
                System.out.println(x);
            }
        } else {
            System.out.println("No elements found.");
        }
    }
}
```
## output:

<img width="953" height="487" alt="image" src="https://github.com/user-attachments/assets/68a2a33e-4f2b-414e-afaf-7623bc71432f" />

## result:
Thus, the Java program to merge and normalize two TreeSets before union is implemented successfully.
