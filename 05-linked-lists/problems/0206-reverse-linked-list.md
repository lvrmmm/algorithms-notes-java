# 206. Reverse Linked List

- Сложность: Easy
- Темы: переподключение ссылок, инвариант цикла

## Условие и пример

Развернуть односвязную цепочку: `1 -> 2 -> 3 -> null` превращается в `3 -> 2 -> 1 -> null`. Меняются связи узлов, новые узлы не создаются.

## Идея и код Java

До изменения `current.next` сохранить старое продолжение в `next`. `previous` — уже развёрнутый префикс, `current` — начало ещё не обработанного суффикса.

```java
class Solution {
    public ListNode reverseList(ListNode head) {
        ListNode previous = null;
        ListNode current = head;
        while (current != null) {
            ListNode next = current.next;
            current.next = previous;
            previous = current;
            current = next;
        }
        return previous;
    }
}
```

## Трасса и корректность

Для `1 -> 2 -> 3`: после первого шага `previous: 1 -> null`, `current: 2 -> 3`; после второго `previous: 2 -> 1`, `current: 3`; после третьего `previous: 3 -> 2 -> 1`, `current: null`. Инвариант сохраняется, потому что `next` удерживает весь оставшийся суффикс до переподключения. Каждый исходный узел обрабатывается ровно один раз.

Время O(n), дополнительная память O(1). Проверьте пустую цепочку, один и два узла. Типичная ошибка — не сохранить `next`, потеряв остаток.

[Список задач](README.md) · [Теория](../singly-linked-list.md)
