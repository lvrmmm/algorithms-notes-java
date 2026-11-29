# Двусвязный список и дек

## Инвариант

У узла есть `prev` и `next`. Для соседей `a` и `b`: `a.next == b` тогда и только тогда, когда `b.prev == a`. `head.prev == null`, `tail.next == null`; пустота означает `head == tail == null`. При единственном узле `head == tail`, обе его ссылки `null`.

## Дек на двусвязной цепочке

```java
import java.util.NoSuchElementException;

public class LinkedIntDeque {
    private static final class Node {
        final int value;
        Node prev, next;
        Node(int value) { this.value = value; }
    }

    private Node head, tail;
    private int size;
    public int size() { return size; }
    public boolean isEmpty() { return size == 0; }

    public void addFirst(int value) {
        Node node = new Node(value);
        node.next = head;
        if (head == null) tail = node;
        else head.prev = node;
        head = node;
        size++;
    }

    public void addLast(int value) {
        Node node = new Node(value);
        node.prev = tail;
        if (tail == null) head = node;
        else tail.next = node;
        tail = node;
        size++;
    }

    public int peekFirst() {
        if (isEmpty()) throw new NoSuchElementException();
        return head.value;
    }
    public int peekLast() {
        if (isEmpty()) throw new NoSuchElementException();
        return tail.value;
    }

    public int removeFirst() {
        if (isEmpty()) throw new NoSuchElementException();
        Node old = head;
        head = old.next;
        if (head == null) tail = null;
        else head.prev = null;
        old.next = null;
        size--;
        return old.value;
    }

    public int removeLast() {
        if (isEmpty()) throw new NoSuchElementException();
        Node old = tail;
        tail = old.prev;
        if (tail == null) head = null;
        else tail.next = null;
        old.prev = null;
        size--;
        return old.value;
    }
}
```

С публичными только операциями дека все четыре изменения концов занимают O(1). Если клиенту нужно удаление произвольного **известного узла**, API должен безопасно передать ему дескриптор этого узла. При открытом `Node` клиент может сломать инвариант или передать узел чужого списка. Безопаснее прятать узлы и давать итератор с `remove`, либо проверяемый дескриптор.

## Почему четыре связи важны

Чтобы вставить `x` между `a` и `b`, нужно получить `a.next = x`, `x.prev = a`, `x.next = b`, `b.prev = x`. Для отсутствующего `a` меняется `head`, для отсутствующего `b` — `tail`. При удалении `x` соседи связываются напрямую, а крайние ссылки списка обновляются. Трассируйте каждый край отдельно; универсальный метод `unlink(x)` можно использовать только если `x` точно принадлежит списку.

## Практика

1. Запишите все ссылки после `addFirst(2), addLast(5), removeFirst(), addFirst(7), removeLast()`.
2. Допишите `insertAfter(int key, int value)` и `removeFirstOccurrence(int key)`; поиск O(n), переподключение O(1).
3. Сделайте обратный обход и проверьте, что он даёт прямой обход в обратном порядке.
4. Сравните свой дек с кольцевым деком главы 4 по времени, памяти и локальности данных.

[К обзору](README.md)
