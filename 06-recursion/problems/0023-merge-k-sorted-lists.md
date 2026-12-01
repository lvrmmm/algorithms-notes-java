# 23. Merge k Sorted Lists

[Условие](https://leetcode.com/problems/merge-k-sorted-lists/) · Объединить `k` отсортированных списков в один.

## Идея

Разделить диапазон списков пополам, получить отсортированный результат для каждой половины и слить две цепочки. Деление уменьшает число списков, а слияние переиспользует существующие узлы.

## Решение пользователя

В присланном `merge` была строка `if (left == right) return left;`. При обычном входе с независимыми списками она не требуется; ниже приведён тот же алгоритм без этой проверки.

```java
class Solution {
    public ListNode mergeKLists(ListNode[] lists) {
        if (lists.length == 0) return null;
        return recMerge(lists, 0, lists.length - 1);
    }

    private ListNode recMerge(ListNode[] lists, int low, int high) {
        if (low == high) return lists[low];
        int mid = low + (high - low) / 2;
        ListNode left = recMerge(lists, low, mid);
        ListNode right = recMerge(lists, mid + 1, high);
        return merge(left, right);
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

Для `[[1,4,5],[1,3,4],[2,6]]` результат `[1,1,2,3,4,4,5,6]`. На каждом уровне один узел выбирается как минимальный из двух голов; после исчерпания одной цепочки другая уже отсортирована и присоединяется целиком.

Если всего `N` узлов, каждый проходит не более `O(log k)` уровней слияния: время `O(N log k)`. Новые узлы не создаются; стек деления занимает `O(log k)` памяти. При `k=0` возвращается `null`, при одном списке он возвращается как есть.

[Глава 5: слияние списков](../../05-linked-lists/problems/0021-merge-two-sorted-lists.md) · [К списку задач](README.md)
