# 82. Remove Duplicates from Sorted List II

[Условие](https://leetcode.com/problems/remove-duplicates-from-sorted-list-ii/) · Удалить **все** узлы со значениями, встречающимися более одного раза.

```java
class Solution {
    public ListNode deleteDuplicates(ListNode head) {
        ListNode dummy = new ListNode(0, head);
        ListNode previous = dummy;
        ListNode current = head;
        while (current != null) {
            while (current.next != null && current.next.val == current.val) {
                current = current.next;
            }
            if (previous.next == current) {
                previous = current;
            } else {
                previous.next = current.next;
            }
            current = current.next;
        }
        return dummy.next;
    }
}
```

Если `previous.next == current`, группа состояла из одного узла. Иначе `current` — её последний узел, а связь от `previous` перескакивает через всю группу. `previous` не двигается после удаления. Проверка: `1→2→2→3` даёт `1→3`; `1→1→2` даёт `2`. O(n) времени, O(1) памяти.

[К задачам](README.md)
