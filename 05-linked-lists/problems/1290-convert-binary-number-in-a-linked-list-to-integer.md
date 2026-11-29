# 1290. Convert Binary Number in a Linked List to Integer

[Условие](https://leetcode.com/problems/convert-binary-number-in-a-linked-list-to-integer/) · Биты идут от старшего к младшему.

```java
class Solution {
    public int getDecimalValue(ListNode head) {
        int number = 0;
        while (head != null) {
            number = number * 2 + head.val;
            head = head.next;
        }
        return number;
    }
}
```

При чтении очередного бита старое число сдвигается на разряд влево (`* 2`), затем прибавляется бит. Для `1→0→1`: 1, 2, 5. Старший бит — левый разряд записи. Время O(n), память O(1); ограничение задачи гарантирует допустимый результат `int`.

[К задачам](README.md)
