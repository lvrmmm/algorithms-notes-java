# Циклический список

У непустого циклического односвязного списка последний узел ведёт к первому. `null` больше не служит признаком конца обхода, поэтому нужен счётчик, известный начальный узел или условие возвращения к нему. При единственном узле `node.next == node`.

## Инвариант с указателем `tail`

`tail == null` означает пустоту. Для непустого списка `head == tail.next`; переходы `next` от `head` возвращаются к нему ровно через `size` шагов. Хранение `tail` удобно: вставка в голову и в хвост обе O(1).

```java
public class CircularIntList {
    private static final class Node {
        final int value;
        Node next;
        Node(int value) { this.value = value; }
    }
    private Node tail;
    private int size;
    public int size() { return size; }

    public void addLast(int value) {
        Node node = new Node(value);
        if (tail == null) {
            node.next = node;
        } else {
            node.next = tail.next;
            tail.next = node;
        }
        tail = node;
        size++;
    }

    public int removeFirst() {
        if (tail == null) throw new java.util.NoSuchElementException();
        Node head = tail.next;
        if (head == tail) tail = null;
        else tail.next = head.next;
        head.next = null;
        size--;
        return head.value;
    }
}
```

При удалении единственного узла ссылка на себя должна исчезнуть. Для ручного обхода безопасен цикл `for (int i=0; i<size; i++)`, начиная с `tail.next`; `while (p != null)` здесь бесконечен.

## Задача Иосифа Флавия

Из `n` участников по кругу выбывает каждый `k`-й. Для моделирования удобно держать ссылку `previous` на узел перед следующим считаемым. После `k-1` шагов удаляем `previous.next`, затем продолжаем с его преемника. Список уменьшается, а счёт продолжается. Моделирование при `n` удалениях и `k-1` переходах занимает O(nk) времени и O(n) памяти. Математическое решение для номера выжившего при старте с 1 вычисляется за O(n) времени и O(1) памяти: `winner = 0; for (int size=1; size<=n; size++) winner=(winner+k)%size;` — ответ `winner+1`. Формула не выдаёт порядок выбывания, поэтому модель нужна для проверки и для варианта с произвольным началом отсчёта.

## Практика

1. Трассируйте `addLast(1), addLast(2), removeFirst(), removeFirst(), addLast(3)` и проверьте самоссылку у `3`.
2. Реализуйте `step`, `insertAfterCurrent`, `deleteAfterCurrent` с одним указателем `current`, как в проекте книги. Определите поведение пустого и одноэлементного круга.
3. Выведите весь порядок выбывания для `n=7, k=3`, начиная с 1. Затем сравните последнего с формулой.
4. Измените начало счёта: `n=5, k=2, start=3`. Запишите участников по номерам и проверьте первые два удаления вручную.

[К обзору](README.md)
