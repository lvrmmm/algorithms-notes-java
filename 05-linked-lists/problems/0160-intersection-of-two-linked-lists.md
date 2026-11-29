# 160. Intersection of Two Linked Lists

[Условие](https://leetcode.com/problems/intersection-of-two-linked-lists/) · Найти первый **общий узел** двух ациклических цепочек.

```java
public class Solution {
    public ListNode getIntersectionNode(ListNode headA, ListNode headB) {
        int lengthA = 0, lengthB = 0;
        for (ListNode p = headA; p != null; p = p.next) lengthA++;
        for (ListNode p = headB; p != null; p = p.next) lengthB++;
        while (lengthA > lengthB) { headA = headA.next; lengthA--; }
        while (lengthB > lengthA) { headB = headB.next; lengthB--; }
        while (headA != null) {
            if (headA == headB) return headA;
            headA = headA.next;
            headB = headB.next;
        }
        return null;
    }
}
```

После выравнивания до концов обоих списков остаётся одинаковое число шагов. Совпадение проверяется по ссылке `==`; одинаковые `val` у разных узлов пересечением не являются. Время O(A+B), память O(1). В исходной записи длины увеличивались у противоположного списка при сдвиге — это работало, но затрудняло чтение.

[К задачам](README.md)
