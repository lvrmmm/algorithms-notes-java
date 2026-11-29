# Односвязный список с хвостом: очередь и стек

## Зачем хранить `tail`

В обычном односвязном списке для добавления в конец нужно пройти всю цепочку. Ссылка `tail` делает эту операцию O(1). Инвариант: пустота означает `head == tail == null`; у непустого списка `tail.next == null`, а `tail` достижим из `head`. Единственный узел одновременно является головой и хвостом.

## Очередь FIFO на узлах

```java
import java.util.NoSuchElementException;

public class LinkedIntQueue {
    private static final class Node {
        final int value;
        Node next;
        Node(int value) { this.value = value; }
    }

    private Node head, tail;
    private int size;

    public int size() { return size; }
    public boolean isEmpty() { return head == null; }

    public void enqueue(int value) {
        Node node = new Node(value);
        if (tail == null) head = node;
        else tail.next = node;
        tail = node;
        size++;
    }

    public int peek() {
        if (isEmpty()) throw new NoSuchElementException();
        return head.value;
    }

    public int dequeue() {
        if (isEmpty()) throw new NoSuchElementException();
        int value = head.value;
        head = head.next;
        size--;
        if (head == null) tail = null;
        return value;
    }
}
```

Трасса: `enqueue(2), enqueue(5), dequeue(), dequeue(), enqueue(8)` должна дать `head == tail` на узле `8`. Если после удаления последнего узла не обнулить `tail`, следующая вставка может привязаться к узлу вне списка.

## Стек и ADT

Стек задаётся поведением LIFO (`push`, `pop`, `peek`), очередь — FIFO. Узлы и массивы — разные реализации одного контракта. Для стека на односвязном списке достаточно операций у `head`: `push = addFirst`, `pop = removeFirst`, обе O(1). Для очереди нужны `head` и `tail`: `enqueue` в конец, `dequeue` из начала, обе O(1). У реализации на массиве обычно есть ёмкость либо периодическое расширение; у списка каждый элемент требует отдельного узла и выделения памяти.

В книге «двусторонний» означает список с доступом к первому и последнему узлу; это ещё **не** двусвязный список. `tail` не позволяет удалить последний узел за O(1), потому что неизвестен его предшественник.

## Практика

1. Добавьте в очередь `clear()`, `toArray()` и проверку инварианта для отладки. После `clear` оба конца должны быть `null`.
2. Напишите `LinkedIntStack` через отдельные узлы, не используя `java.util.LinkedList`; сравните трассу с `ArrayStack` главы 4.
3. Реализуйте `append(LinkedIntQueue other)` за O(1), передав все узлы из `other` в текущую очередь. Продумайте `this == other`, пустые очереди и изменение размеров. После передачи `other` должна стать пустой.
4. Сравните 1000 чередующихся `enqueue/dequeue` с многократным `get(i)` у `LinkedList`: у этих сценариев разная стоимость.

[К обзору](README.md)
