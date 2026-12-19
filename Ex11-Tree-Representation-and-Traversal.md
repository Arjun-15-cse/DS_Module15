# EX 11 Store Unique IP Addresses in Access Order Using LinkedHashSet.
## DATE: 23-11-2026
## Developed by: Arjun K
## RegisterNumber: 212224040028
## AIM:
To write a Java program to store unique IP addresses of users accessing a web app in access order using `LinkedHashSet` and display them.

## Algorithm
1. Start the program and import `java.util.*`.
2. Read integer `n` (number of IP entries) and consume the trailing newline using `sc.nextLine()`.
3. Create a `LinkedHashSet<String>` named `uniqueIPs`.
4. Loop `n` times, read each IP address trimmed, and add it to `uniqueIPs`.
5. Call `printUniqueIPs(uniqueIPs)` to print `"Unique IP addresses in access order:"` followed by each IP in insertion order.
6. Close the `Scanner` and stop the program.

## Program:
```java
/*
Program to store unique IP addresses in access order using LinkedHashSet
*/
import java.util.*;

public class UniqueIPTracker {
    public static void printUniqueIPs(LinkedHashSet<String> ipSet) {
        System.out.println("Unique IP addresses in access order:");
        for (String ip : ipSet) {
            System.out.println(ip);
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        sc.nextLine();
        LinkedHashSet<String> uniqueIPs = new LinkedHashSet<>();
        for (int i = 0; i < n; i++) {
            String ip = sc.nextLine().trim();
            uniqueIPs.add(ip);
        }
        printUniqueIPs(uniqueIPs);
        sc.close();
    }
}
```
## output:

<img width="951" height="378" alt="image" src="https://github.com/user-attachments/assets/8e193166-840e-4310-9a7e-15613fd19099" />

## result:
Thus, the Java program to store unique IP addresses in access order using LinkedHashSet is implemented successfully.
