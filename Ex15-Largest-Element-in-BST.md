# EX 15 Leaderboard Problem Using TreeMap.
## DATE: 23-11-2026
## Developed by: Arjun K
## RegisterNumber: 212224040028
## AIM:
To write a Java program to design a leaderboard where score updates happen frequently, using a `TreeMap` to maintain and display top scores in descending order.

## Algorithm
1. Start the program and import `java.util.*`.
2. Define `LeaderboardSystem` with a `TreeMap<Integer, List<String>> scoreMap` mapping scores to lists of users.
3. Implement `addScore(String user, int score)` using `computeIfAbsent` / `putIfAbsent` to append the user under their score.
4. Implement `displayLeaderboard()` to print `"Leaderboard:"` and iterate over `scoreMap.descendingMap()`, printing each user as `user -> score`.
5. In `main`, read `n` and `n` `(user, score)` pairs using `Scanner`, add them to `LeaderboardSystem`, display the leaderboard, and close the `Scanner`.

## Program:
```java
/*
Program to design a leaderboard using TreeMap to maintain top scores
*/
import java.util.*;

public class Leaderboard {
    static class LeaderboardSystem {
        private TreeMap<Integer, List<String>> scoreMap;

        public LeaderboardSystem() {
            scoreMap = new TreeMap<>();
        }

        public void addScore(String user, int score) {
            scoreMap.putIfAbsent(score, new ArrayList<>());
            scoreMap.get(score).add(user);
        }

        public void displayLeaderboard() {
            System.out.println("Leaderboard:");
            scoreMap.descendingMap().forEach((score, users) -> {
                for (String user : users) {
                    System.out.println(user + " -> " + score);
                }
            });
        }
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        LeaderboardSystem leaderboard = new LeaderboardSystem();
        int n = sc.nextInt();
        sc.nextLine();
        for (int i = 0; i < n; i++) {
            String user = sc.next();
            int score = sc.nextInt();
            leaderboard.addScore(user, score);
        }
        leaderboard.displayLeaderboard();
        sc.close();
    }
}
```
## output:

<img width="947" height="407" alt="image" src="https://github.com/user-attachments/assets/7f27eb03-e0a2-4758-8493-6f20e447a47b" />

## result:
Thus, the Java program to implement a leaderboard using TreeMap is implemented successfully.
