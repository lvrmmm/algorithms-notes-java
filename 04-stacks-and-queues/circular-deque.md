# Дек на кольцевом массиве

Двусторонняя очередь: добавляем, удаляем и просматриваем с обоих концов. `first` и `rear` указывают на крайние элементы непустого дека.

## Реализация на Java

```java
import java.util.NoSuchElementException;

public class ArrayDeque {
    private final int[] values;
    private int nElements;
    private int first;
    private int rear;

    public ArrayDeque(int capacity) {
        if (capacity <= 0) throw new IllegalArgumentException();
        values = new int[capacity];
        rear = capacity - 1;
    }
    public boolean isEmpty() { return nElements == 0; }
    public boolean isFull() { return nElements == values.length; }
    public int size() { return nElements; }
    public boolean addFirst(int value) {
        if (isFull()) return false;
        if (--first == -1) first = values.length - 1;
        values[first] = value;
        nElements++;
        return true;
    }
    public boolean addLast(int value) {
        if (isFull()) return false;
        if (++rear == values.length) rear = 0;
        values[rear] = value;
        nElements++;
        return true;
    }
    public int removeFirst() {
        if (isEmpty()) throw new NoSuchElementException();
        int value = values[first];
        if (++first == values.length) first = 0;
        nElements--;
        return value;
    }
    public int removeLast() {
        if (isEmpty()) throw new NoSuchElementException();
        int value = values[rear];
        if (--rear == -1) rear = values.length - 1;
        nElements--;
        return value;
    }
    public int peekFirst() {
        if (isEmpty()) throw new NoSuchElementException();
        return values[first];
    }
    public int peekLast() {
        if (isEmpty()) throw new NoSuchElementException();
        return values[rear];
    }
}
```


## Начальное состояние и инвариант

`first=0`, `rear=capacity-1`: в пустом деке конец непосредственно предшествует началу по кольцу. Первое добавление с любого конца приводит оба индекса к одной ячейке. При удалении последнего элемента такое взаимное расположение восстанавливается; отдельный сброс не нужен. После методов оба индекса находятся внутри массива, размер от 0 до capacity.

## Трассировка, ёмкость 3

| Действие | first | rear | Логическое содержимое |
|---|---:|---:|---|
| Создание | 0 | 2 | [] |
| addLast(10) | 0 | 0 | [10] |
| addFirst(20) | 2 | 0 | [20,10] |
| addLast(30) | 2 | 1 | [20,10,30] |
| removeFirst() | 0 | 1 | [10,30] |
| removeLast() | 0 | 0 | [10] |

После трёх добавлений физический массив `[10,30,20]`.

## Ошибки из практики

- `rear=-1` подходил для первого добавления с конца в очереди, но первое `addFirst` оставляло недопустимый rear. Использовано начальное `capacity-1`.
- `peekLast` читал `values[rear-1]`, хотя rear уже указывает на последний элемент.
- В удалениях отсутствовали переходы через границу.
- После уменьшения rear проверялось равенство 0 и присваивалась длина массива. Правильно проверять -1 и переходить на length-1.
- В Java `-1 % k` отрицателен: простая формула остатка для движения назад требует нормализации.

## Стек и очередь через дек

| Поведение | Добавление | Удаление | Просмотр |
|---|---|---|---|
| Стек | addLast | removeLast | peekLast |
| Стек | addFirst | removeFirst | peekFirst |
| FIFO | addLast | removeFirst | peekFirst |
| FIFO в обратном направлении | addFirst | removeLast | peekLast |

## Сложность

Все операции O(1), память O(capacity). Ёмкость 1 работает: индексы совпадают, состояние различает счётчик.


[К обзору главы](README.md)
