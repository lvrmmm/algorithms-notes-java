# 234. Palindrome Linked List

[Условие](https://leetcode.com/problems/palindrome-linked-list/) · Сравнить начало и развёрнутую вторую половину.

```java
class Solution {
    public boolean isPalindrome(ListNode head) {
        ListNode middle = head, fast = head;
        while (fast != null && fast.next != null) {
            middle = middle.next;
            fast = fast.next.next;
        }
        ListNode previous = null, current = middle;
        while (current != null) {
            ListNode next = current.next;
            current.next = previous;
            previous = current;
            current = next;
        }
        while (previous != null) {
            if (head.val != previous.val) return false;
            head = head.next;
            previous = previous.next;
        }
        return true;
    }
}
```

Это обсуждавшееся решение верно определяет палиндром, в том числе для нечётной длины. **Побочный эффект:** вторая половина остаётся развёрнутой; входной список не восстановлен. Если нужен неизменённый после вызова список, сохрани указатель на начало второй половины, сравни и разверни её обратно даже при несовпадении. Время O(n), память O(1).

[К задачам](README.md)
