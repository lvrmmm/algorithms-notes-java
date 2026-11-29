# 19. Remove Nth Node From End of List

- Сложность: Medium
- Темы: два указателя, фиктивная голова

## Условие и пример

Удалить `n`-й узел с конца и вернуть новую голову. Для `1 -> 2 -> 3 -> 4 -> 5`, `n=2` результат `1 -> 2 -> 3 -> 5`. По условию `n` допустимо: `1 <= n <= длина`.

## Идея и код Java

Создаём фиктивный узел перед головой, чтобы удаление самой головы стало обычным переподключением. `fast` отходит на `n+1` шагов, затем оба указателя двигаются до `fast == null`.

```java
class Solution {
    public ListNode removeNthFromEnd(ListNode head, int n) {
        ListNode dummy = new ListNode(0, head);
        ListNode slow = dummy, fast = dummy;
        for (int i = 0; i <= n; i++) fast = fast.next;
        while (fast != null) {
            slow = slow.next;
            fast = fast.next;
        }
        slow.next = slow.next.next;
        return dummy.next;
    }
}
```

## Почему корректно

После первоначального сдвига между указателями `n+1` переходов. Когда `fast` дошёл за конец, `slow` стоит ровно перед удаляемым узлом. Случай `n == длина` оставляет `slow == dummy`, поэтому новая голова получается через `dummy.next`. На каждом шаге расстояние сохраняется.

Время O(L), дополнительная память O(1). Проверьте один узел, удаление головы и хвоста. Если использовать класс `ListNode` без конструктора `(int, ListNode)`, создайте `new ListNode(0)` и присвойте `dummy.next = head`.

[Список задач](README.md) · [Односвязный список](../singly-linked-list.md)
