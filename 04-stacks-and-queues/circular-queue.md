# Кольцевая очередь со счётчиком

FIFO: добавляем с конца, удаляем с начала. `first` указывает на первый элемент, `rear` — на последний; `nElements` различает пустоту и заполненность.

## Реализация на Java

```java
import java.util.NoSuchElementException;

public class ArrayQueue {
    private final int[] values;
    private int nElements;
    private int first;
    private int rear = -1;

    public ArrayQueue(int capacity) {
        if (capacity <= 0) throw new IllegalArgumentException();
        values = new int[capacity];
    }
    public boolean enqueue(int value) {
        if (isFull()) return false;
        if (rear == values.length - 1) rear = -1;
        values[++rear] = value;
        nElements++;
        return true;
    }
    public int dequeue() {
        if (isEmpty()) throw new NoSuchElementException();
        int value = values[first++];
        if (first == values.length) first = 0;
        nElements--;
        return value;
    }
    public int peek() {
        if (isEmpty()) throw new NoSuchElementException();
        return values[first];
    }
    public int size() { return nElements; }
    public boolean isEmpty() { return nElements == 0; }
    public boolean isFull() { return nElements == values.length; }
}
```


## Кольцо и логический порядок

После последней ячейки индекс переходит в ноль. Порядок элементов начинается с `first` и продолжается по кольцу; физическое расположение от нуля может отличаться.

При ёмкости 3 после добавлений 10, 20, 30, удаления 10 и добавления 40: массив `[40,20,30]`, `first=1`, `rear=0`, логическая очередь `[20,30,40]`. Сдвиги не нужны.

## Инварианты

Размер от 0 до ёмкости. `first` после каждой операции находится внутри массива. `rear=-1` допустим только до первого добавления; затем индекс нормализован. Для непустой очереди последний элемент находится через `nElements - 1` шагов по кольцу от `first`. После опустошения индексы сбрасывать не требуется.

## Ошибки и выводы

- В первой адаптации к 622 переход `first` выполнялся только при следующем обращении, в том числе в `Front`. Это давало правильные результаты благодаря компенсации, но усложняло состояние. Исправленный вариант нормализует индекс сразу после увеличения, просмотр ничего не меняет.
- При повторной реализации вместо `first = 0` было `rear = 0`: менялась не та граница.
- Проверка `rear == values.length` в просмотре лишняя: корректное добавление уже не оставляет такое значение.

## Сложность и границы

Методы — O(1), память — O(capacity). Особенно полезны ручные проходы через границу несколько раз, ёмкость 1 и добавление после полного опустошения.


[К обзору главы](README.md)
