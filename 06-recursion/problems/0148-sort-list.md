# 148. Sort List

[Условие](https://leetcode.com/problems/sort-list/) · Отсортировать односвязный список.

## Идея

Быстрый и медленный указатели находят место разреза; `slow.next = null` делает две независимые цепочки. Каждая сортируется рекурсивно. Затем узлы переиспользуются при слиянии, без создания нового списка узлов.

## Решение пользователя

```java
class Solution {
    public ListNode sortList(ListNode head) {
        if (head == null || head.next == null) return head;

        ListNode slow = head;
        ListNode fast = head.next;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
        }

        ListNode right = slow.next;
        slow.next = null;
        ListNode leftSorted = sortList(head);
        ListNode rightSorted = sortList(right);
        return merge(leftSorted, rightSorted);
    }

    private ListNode merge(ListNode left, ListNode right) {
        if (left == null) return right;
        if (right == null) return left;

        ListNode head;
        if (left.val <= right.val) {
            head = left;
            left = left.next;
        } else {
            head = right;
            right = right.next;
        }
        ListNode result = head;
        while (left != null && right != null) {
            if (left.val <= right.val) {
                head.next = left;
                head = left;
                left = left.next;
            } else {
                head.next = right;
                head = right;
                right = right.next;
            }
        }
        if (left != null) head.next = left;
        if (right != null) head.next = right;
        return result;
    }
}
```

После разреза длины частей меньше исходной, так что рекурсия дойдёт до пустой или одноузловой цепочки. При слиянии голова результата всегда указывает на первый, уже минимальный узел; оставшийся хвост при исчерпании одной части присоединяется целиком.

Время `O(n log n)`, новых узлов не создаётся. Память рекурсивного стека `O(log n)`; дополнительное требование LeetCode о `O(1)` памяти требует итеративной версии и не выполняется этим кодом. Слияние берёт левый узел при равенстве, поэтому порядок равных узлов сохраняется.

[Глава 5: списки](../../05-linked-lists/README.md) · [К списку задач](README.md)
