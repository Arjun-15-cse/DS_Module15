# EX 14 Top 'k' Frequent Elements.
## DATE: 24-11-2026
## Developed by: Arjun K
## RegisterNumber: 212224040028
## AIM:
To write a Java program to find the `k` most frequent elements in an integer array using a `HashMap` and a min-heap (`PriorityQueue`).

## Algorithm
1. Start the program and import `java.util.*`.
2. In `topKFrequent(int[] nums, int k)`, count the frequency of each element in `nums` using a `HashMap<Integer, Integer>`.
3. Create a min-heap `PriorityQueue>` ordered by entry value ascending.
4. For each entry in the map, add it to the min-heap; if the heap size exceeds `k`, poll the smallest-frequency entry.
5. Pop all remaining entries from the min-heap into a result list, reverse the list so highest frequencies come first, and return it.
6. In `main`, read `n`, the `n` elements of `nums`, and `k`, invoke `topKFrequent(nums, k)`, print the elements space-separated, and close the `Scanner`.

## Program:
```java
/*
Program to find the k most frequent elements in an array
*/
import java.util.*;

public class TopKFrequentElements {
    public static List<Integer> topKFrequent(int[] nums, int k) {
        Map<Integer, Integer> map = new HashMap<>();
        for (int num : nums) {
            map.put(num, map.getOrDefault(num, 0) + 1);
        }
        PriorityQueue> min = new PriorityQueue<>((a, b) -> a.getValue() - b.getValue());
        for (Map.Entry<Integer, Integer> entry : map.entrySet()) {
            min.add(entry);
            if (min.size() > k) {
                min.poll();
            }
        }
        List<Integer> res = new ArrayList<>();
        while (!min.isEmpty()) {
            res.add(min.poll().getKey());
        }
        Collections.reverse(res);
        return res;
    }

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int[] nums = new int[n];
        for (int i = 0; i < n; i++) {
            nums[i] = sc.nextInt();
        }
        int k = sc.nextInt();
        List<Integer> result = topKFrequent(nums, k);
        for (int num : result) {
            System.out.print(num + " ");
        }
        sc.close();
    }
}
```
## output:

<img width="947" height="272" alt="image" src="https://github.com/user-attachments/assets/4a78870b-59e6-47a7-8e9f-39c0d46e306f" />

## result:
Thus, the Java program to find the k most frequent elements in an array is implemented successfully.
