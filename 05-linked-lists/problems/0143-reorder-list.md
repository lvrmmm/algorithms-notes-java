# 143. Reorder List

[Условие](https://leetcode.com/problems/reorder-list/) · Из `L0→L1→…→Ln` получить `L0→Ln→L1→Ln-1→…`.

```java
class Solution {
    public void reorderList(ListNode head) {
        if (head == null || head.next == null) return;
        ListNode slow = head, fast = head;
        while (fast.next != null && fast.next.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }
        ListNode second = slow.next;
        slow.next = null;
        ListNode previous = null;
        while (second != null) {
            ListNode next = second.next;
            second.next = previous;
            previous = second;
            second = next;
        }
        ListNode first = head;
        second = previous;
        while (second != null) {
            ListNode firstNext = first.next;
            ListNode secondNext = second.next;
            first.next = second;
            second.next = firstNext;
            first = firstNext;
            second = secondNext;
        }
    }
}
```

Три этапа: найти середину, **разорвать** цепочку и развернуть вторую половину, затем чередовать узлы. Разрыв `slow.next = null` предотвращает цикл при сборке. Проверить 1–5 узлов. O(n) времени, O(1) памяти.

[К задачам](README.md)
