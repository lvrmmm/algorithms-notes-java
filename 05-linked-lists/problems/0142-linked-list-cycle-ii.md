# 142. Linked List Cycle II

[Условие](https://leetcode.com/problems/linked-list-cycle-ii/) · Вернуть узел входа в цикл.

```java
public class Solution {
    public ListNode detectCycle(ListNode head) {
        ListNode slow = head, fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            if (slow == fast) {
                ListNode pointer = head;
                while (pointer != slow) {
                    pointer = pointer.next;
                    slow = slow.next;
                }
                return pointer;
            }
        }
        return null;
    }
}
```

После встречи бегунов указатель из головы и указатель из точки встречи идут с одинаковой скоростью до входа в цикл. Сравниваются сами узлы через `==`, а не значения. Без цикла `fast` достигает `null`. O(n) времени, O(1) памяти.

[К задачам](README.md)
