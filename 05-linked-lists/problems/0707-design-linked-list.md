# 707. Design Linked List

[Условие](https://leetcode.com/problems/design-linked-list/) · Односвязный список с операциями по индексу.

```java
class MyLinkedList {
    private class Node {
        int val;
        Node next;
        Node(int val) { this.val = val; }
    }
    private Node head;

    public MyLinkedList() { head = null; }

    public int get(int index) {
        if (index < 0) return -1;
        Node current = head;
        for (int i = 0; i < index && current != null; i++) current = current.next;
        return current == null ? -1 : current.val;
    }

    public void addAtHead(int val) {
        Node node = new Node(val);
        node.next = head;
        head = node;
    }

    public void addAtTail(int val) {
        if (head == null) { addAtHead(val); return; }
        Node current = head;
        while (current.next != null) current = current.next;
        current.next = new Node(val);
    }

    public void addAtIndex(int index, int val) {
        if (index <= 0) { addAtHead(val); return; }
        Node previous = head;
        for (int i = 0; i < index - 1 && previous != null; i++) previous = previous.next;
        if (previous == null) return;
        Node node = new Node(val);
        node.next = previous.next;
        previous.next = node;
    }

    public void deleteAtIndex(int index) {
        if (index < 0 || head == null) return;
        if (index == 0) { head = head.next; return; }
        Node previous = head;
        for (int i = 0; i < index - 1 && previous != null; i++) previous = previous.next;
        if (previous == null || previous.next == null) return;
        previous.next = previous.next.next;
    }
}
```

Это итоговая упрощённая версия после исправлений. В первой попытке вставка в голову теряла старую цепочку, а удаление при `index == size` могло обращаться к `null.next`. Вставка при `index <= 0` идёт в голову; `index == size` добавляет в конец; `index > size` ничего не делает. Поиск позиции O(n), изменение связей O(1). Память на вставку одного узла O(1).

[К задачам](README.md)
