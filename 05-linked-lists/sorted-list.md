# Сортированный односвязный список

## Инвариант

При движении от `head` значения не убывают: `a.value <= a.next.value`. Поиск места остановится перед первым значением, **не меньшим** вставляемого. Тогда новый дубликат появится перед старыми. Если нужна стабильная вставка после равных, условие обхода должно быть `current.value <= value`.

```java
import java.util.NoSuchElementException;

public class SortedIntList {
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
    public void insert(int value) {
        Node previous = null, current = head;
        while (current != null && current.value < value) {
            previous = current;
            current = current.next;
        }
        Node node = new Node(value, current);
        if (previous == null) head = node;
        else previous.next = node;
        size++;
    }

    public int removeMin() {
        if (head == null) throw new NoSuchElementException();
        int result = head.value;
        head = head.next;
        size--;
        return result;
    }
}
```

На каждой итерации все пройденные узлы имеют значение `< value`, а `current` — первый ещё не проверенный. В момент вставки `previous.value < value <= current.value`, если соответствующий сосед существует. Поэтому порядок сохраняется. Начало, конец и пустой список покрываются теми же двумя присваиваниями.

## Стоимость и приоритетная очередь

Вставка — O(n) в худшем случае, O(1) для нового минимума; удаление минимума — O(1); поиск — O(n). Фраза «вставка в список O(1)» относится только к переподключению связей, без поиска места. Это хорошая учебная реализация приоритетной очереди с дешёвым `removeMin`, если вставок мало. Куча даёт O(log n) вставку и удаление минимума и обычно лучше при большом числе операций.

Если вставить `n` произвольных значений по одному в сортированный список и затем снять все минимумы, суммарно получится O(n²) времени и O(n) памяти. Это не та же самая сортировка вставками в массиве: здесь каждый поиск позиции всё равно проходит цепочку.

## Практика

1. Трассируйте вставки `4, 1, 4, -2, 9, 0`. Отметьте, какой из равных `4` стоит первым.
2. Добавьте `contains` с ранней остановкой, когда `current.value > key`.
3. Сделайте `mergeSorted(a, b)` с переиспользованием узлов за O(n+m). После передачи оба исходных списка должны быть пусты. Продумайте стабильность равных ключей.
4. Реализуйте приоритетную очередь с `insert`, `peekMin`, `removeMin`. Проверьте поведение на пустой структуре.

[К обзору](README.md)
