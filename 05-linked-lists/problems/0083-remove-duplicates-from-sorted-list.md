# 83. Remove Duplicates from Sorted List

[Условие](https://leetcode.com/problems/remove-duplicates-from-sorted-list/) · Оставить по одному узлу для каждого значения.

```java
class Solution {
    public ListNode deleteDuplicates(ListNode head) {
        ListNode current = head;
        while (current != null) {
            while (current.next != null && current.val == current.next.val) {
                current.next = current.next.next;
            }
            current = current.next;
        }
        return head;
    }
}
```

После удаления повтора `current` остаётся на месте: следующий узел тоже может иметь то же значение. В задаче 82, напротив, удаляется вся группа. O(n) времени, O(1) памяти.

[К задачам](README.md)
