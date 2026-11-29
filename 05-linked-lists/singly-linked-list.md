# Односвязный список

## Модель и инвариант

У каждого узла есть `value` и `next`. `head == null` ровно тогда, когда `size == 0`. От `head` достижимы ровно `size` узлов; последний указывает на `null`. Циклов нет. Внутренние узлы закрыты от клиента: иначе он мог бы изменить `next` и разрушить инвариант.

```
head
  |       next       next
  v         ->         ->
 [3] -----> [7] -----> [9] -----> null
```

`Node p = head` копирует **ссылку**, не узел. `p = p.next` передвигает локальный курсор; `p.next = ...` меняет саму цепочку.

## Эталонная реализация

```java
import java.util.NoSuchElementException;

public class SinglyIntList {
    private static final class Node {
        final int value;
        Node next;
        Node(int value, Node next) {
            this.value = value;
            this.next = next;
        }
    }

    private Node head;
    private int size;

    public int size() { return size; }
    public boolean isEmpty() { return head == null; }

    public void addFirst(int value) {
        head = new Node(value, head);
        size++;
    }

    public int peekFirst() {
        if (isEmpty()) throw new NoSuchElementException();
        return head.value;
    }

    public int removeFirst() {
        if (isEmpty()) throw new NoSuchElementException();
        Node old = head;
        head = old.next;
        old.next = null;
        size--;
        return old.value;
    }

    public boolean contains(int key) {
        for (Node p = head; p != null; p = p.next) {
            if (p.value == key) return true;
        }
        return false;
    }

    public boolean removeFirstOccurrence(int key) {
        Node previous = null;
        Node current = head;
        while (current != null && current.value != key) {
            previous = current;
            current = current.next;
        }
        if (current == null) return false;
        if (previous == null) head = current.next;
        else previous.next = current.next;
        current.next = null;
        size--;
        return true;
    }
}
```

Разрыв `old.next = null` или `current.next = null` здесь не нужен для корректности списка, но помогает отделить удалённый узел от цепочки при отладке. Примитив `int` не может быть `null`; для обобщённого `Node<T>` следует дополнительно решить, допускается ли `null` как элемент.

## Трассировка связей

Вставка `5` перед `head -> 8 -> 11`: сначала `new.next = head`, затем `head = new`. Если сначала заменить `head`, а потом взять `head.next`, старое начало потеряется. Удаление `8`: `previous` указывает на `5`, `current` — на `8`; присваивание `previous.next = current.next` делает `5 -> 11`. Для удаления головы отдельный случай: `previous == null`.

## Корректность и сложность

При обходе `current` — следующий ещё не проверенный узел, `previous` — его непосредственный предшественник либо `null` для головы. Каждый шаг продвигается по одной ссылке, значит цикл завершается на `null` или совпадении. После удаления ровно одна ссылка входа в удаляемый узел заменяется ссылкой на его преемника; порядок остальных узлов сохраняется.

`addFirst`, `removeFirst`, `peekFirst`, `size` — O(1). `contains`, `removeFirstOccurrence` — O(n) времени, O(1) дополнительной памяти. Каждый `addFirst` создаёт один узел.

## Практика до просмотра ответов

1. На бумаге трассируйте `addFirst(3), addFirst(3), removeFirstOccurrence(3), removeFirst()`; после каждого шага запишите `head`, `size`, ссылки.
2. Реализуйте `addLast` без поля `tail`; отдельно объясните стоимость на пустом и непустом списке.
3. Реализуйте `removeAll(int key)` одним проходом. Проверьте три одинаковых значения подряд в начале и в конце.
4. Реализуйте `reverse()` итеративно с `previous/current/next`; до переподключения сохраняйте следующий узел.
5. Реализуйте `get(int index)` с `IndexOutOfBoundsException`; докажите, почему это O(n).

[Практикум](problems/README.md) · [К обзору](README.md)
