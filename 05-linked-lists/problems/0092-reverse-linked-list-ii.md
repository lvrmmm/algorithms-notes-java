# 92. Reverse Linked List II

[Условие](https://leetcode.com/problems/reverse-linked-list-ii/) · Развернуть участок от `left` до `right`.

```java
class Solution {
    public ListNode reverseBetween(ListNode head, int left, int right) {
        ListNode dummy = new ListNode(0, head);
        ListNode beforeLeft = dummy;
        for (int i = 0; i < left - 1; i++) beforeLeft = beforeLeft.next;
        ListNode current = beforeLeft.next;
        for (int i = 0; i < right - left; i++) {
            ListNode moved = current.next;
            current.next = moved.next;
            moved.next = beforeLeft.next;
            beforeLeft.next = moved;
        }
        return dummy.next;
    }
}
```

`current` остаётся прежним первым узлом участка и постепенно становится его концом. Каждый `moved` вставляется сразу после `beforeLeft`. Фиктивная голова покрывает `left == 1`. При `left == right` второй цикл не выполняется. O(n) времени, O(1) памяти.

[К задачам](README.md)
