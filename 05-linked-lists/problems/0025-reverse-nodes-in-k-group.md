# 25. Reverse Nodes in k-Group

[Условие](https://leetcode.com/problems/reverse-nodes-in-k-group/) · Неполную последнюю группу сохранить.

```java
class Solution {
    public ListNode reverseKGroup(ListNode head, int k) {
        ListNode dummy = new ListNode(0, head);
        ListNode beforeGroup = dummy;
        while (true) {
            ListNode kth = beforeGroup;
            for (int i = 0; i < k && kth != null; i++) kth = kth.next;
            if (kth == null) break;
            ListNode afterGroup = kth.next;
            ListNode previous = afterGroup;
            ListNode current = beforeGroup.next;
            while (current != afterGroup) {
                ListNode next = current.next;
                current.next = previous;
                previous = current;
                current = next;
            }
            ListNode oldStart = beforeGroup.next;
            beforeGroup.next = kth;
            beforeGroup = oldStart;
        }
        return dummy.next;
    }
}
```

Перед изменением связей проверяется, что впереди есть `k` узлов. `previous = afterGroup` сразу соединяет будущий конец развёрнутой группы с продолжением списка. Мы также разобрали второй верный способ: `k-1` раз переносить узел после старого начала в начало группы, как в задаче 92. Время O(n), память O(1).

[К задачам](README.md)
