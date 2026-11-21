# Кольцевая очередь без nElements

Альтернатива, показанная при обсуждении. Один слот всегда свободен: для логической ёмкости k выделяем k + 1 ячеек. Здесь `rear` имеет другой смысл — индекс следующей записи.

## Реализация на Java

```java
import java.util.NoSuchElementException;

public class SpareSlotQueue {
    private final int[] values;
    private int first;
    private int rear;

    public SpareSlotQueue(int capacity) {
        if (capacity <= 0 || capacity == Integer.MAX_VALUE)
            throw new IllegalArgumentException();
        values = new int[capacity + 1];
    }
    private int next(int index) { return (index + 1) % values.length; }
    public boolean isEmpty() { return first == rear; }
    public boolean isFull() { return next(rear) == first; }
    public int size() {
        return rear >= first ? rear - first : values.length - first + rear;
    }
    public boolean enqueue(int value) {
        if (isFull()) return false;
        values[rear] = value;
        rear = next(rear);
        return true;
    }
    public int dequeue() {
        if (isEmpty()) throw new NoSuchElementException();
        int value = values[first];
        first = next(first);
        return value;
    }
    public int peek() {
        if (isEmpty()) throw new NoSuchElementException();
        return values[first];
    }
}
```


## Зачем свободный слот

Если дать записи полностью догнать начало, совпадение индексов станет обозначать и пустоту, и заполненность. Свободная ячейка снимает неоднозначность: `first == rear` означает пустоту, а `next(rear) == first` — заполненность. Свободный слот не закреплён за одним индексом.

Для ёмкости 3 после добавления 10,20,30 массив `[10,20,30,_]`, `first=0`, `rear=3`. После удаления 10 и добавления 40: `[_,20,30,40]`, `first=1`, `rear=0`.

Размер — расстояние от начала до следующего места записи по кольцу. Все операции O(1), память O(capacity). Вместо свободного слота можно хранить флаг полноты, но просто убрать счётчик из прежней реализации нельзя. Переписывать корректную очередь со счётчиком ради этого варианта не требовалось.


[К обзору главы](README.md)
