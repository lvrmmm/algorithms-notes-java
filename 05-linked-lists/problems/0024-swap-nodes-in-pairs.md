# 24. Swap Nodes in Pairs

[Условие](https://leetcode.com/problems/swap-nodes-in-pairs/) · Менять связи узлов попарно.

```java
class Solution {
    public ListNode swapPairs(ListNode head) {
        ListNode dummy = new ListNode(0, head);
        ListNode previous = dummy;
        while (previous.next != null && previous.next.next != null) {
            ListNode first = previous.next;
            ListNode second = first.next;
            ListNode nextPair = second.next;
            previous.next = second;
            second.next = first;
            first.next = nextPair;
            previous = first;
        }
        return dummy.next;
    }
}
```

`previous` всегда стоит перед необработанной парой. После перестановки `first` стал концом пары, поэтому именно он новый `previous`. Один непарный узел остаётся на месте. O(n) времени, O(1) памяти.

[К задачам](README.md)
