# Приоритетное включение: упорядоченный массив

Занятая часть массива отсортирована по неубыванию. Приоритет учитывается при добавлении. Максимум всегда в последней занятой ячейке.

## Реализация на Java

```java
import java.util.NoSuchElementException;

public class OrderedArrayPriorityQueue {
    private final int[] values;
    private int nElements;
    public OrderedArrayPriorityQueue(int capacity) {
        if (capacity <= 0) throw new IllegalArgumentException();
        values = new int[capacity];
    }
    public boolean isEmpty() { return nElements == 0; }
    public boolean isFull() { return nElements == values.length; }
    public int size() { return nElements; }
    public boolean insert(int value) {
        if (isFull()) return false;
        int i;
        for (i = nElements - 1; i >= 0; i--) {
            if (values[i] > value) values[i + 1] = values[i];
            else break;
        }
        values[i + 1] = value;
        nElements++;
        return true;
    }
    public int removeMax() {
        if (isEmpty()) throw new NoSuchElementException();
        return values[--nElements];
    }
    public int peekMax() {
        if (isEmpty()) throw new NoSuchElementException();
        return values[nElements - 1];
    }
}
```


## Вставка и корректность

Это один шаг сортировки вставками. Двигаемся справа налево, сдвигаем большие значения вправо. Встретив значение не больше нового, останавливаемся. Если дошли до i=-1, новое значение занимает индекс 0.

Инвариант: занятая часть отсортирована; во время вставки уже просмотренные большие элементы перенесены на одну позицию вправо без изменения их порядка, а свободная позиция находится в i+1. Движение справа налево не затирает ещё не перенесённые значения.

Вставка 30 в `[10,20,40,50]`: переносим 50, затем 40; на 20 останавливаемся, записываем 30 между 20 и 40.

## Ошибки

Условие `i > 0` пропускало первый элемент. При вставке 1 в `[4,10]` получалось `[4,1,10]`. Исправление — `i >= 0`.

Без break цикл продолжал двигаться после нахождения позиции: при вставке 12 в `[1,4,10]` мог затереть 4. Условие остановки необходимо.

## Сложность и границы

Вставка O(n) в худшем случае (новый минимум), O(1) в лучшем (новый максимум или равный ему). Удаление и просмотр максимума, методы состояния — O(1). Память O(capacity). Бинарный поиск позиции не устраняет линейные сдвиги.

Повторения допустимы. Для int не важна идентичность равных элементов; эта реализация не обеспечивает FIFO для разных объектов одинакового приоритета.


[К обзору главы](README.md)
