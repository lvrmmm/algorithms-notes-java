# 641. Design Circular Deque

- Сложность: Medium
- Темы: кольцевой дек, массив
- Условие: [Design Circular Deque](https://leetcode.com/problems/design-circular-deque/)

## Условие

Дек фиксированной ёмкости: вставки и удаления с двух концов возвращают boolean, просмотры пустого дека возвращают -1.

## Пример

```text
k=3: insertLast(10), insertFront(20), insertLast(30) → [20,10,30]
```

## Идея решения

first/rear указывают на крайние элементы; пустое начальное состояние first=0, rear=k-1 согласовано с добавлением с любого конца.

## Реализация на Java

```java
class MyCircularDeque {
    private final int[] values;
    private int nElements;
    private int first;
    private int rear;
    public MyCircularDeque(int k) {
        values = new int[k];
        rear = k - 1;
    }
    public boolean insertFront(int value) {
        if (isFull()) return false;
        if (--first == -1) first = values.length - 1;
        values[first] = value;
        nElements++;
        return true;
    }
    public boolean insertLast(int value) {
        if (isFull()) return false;
        if (++rear == values.length) rear = 0;
        values[rear] = value;
        nElements++;
        return true;
    }
    public boolean deleteFront() {
        if (isEmpty()) return false;
        if (++first == values.length) first = 0;
        nElements--;
        return true;
    }
    public boolean deleteLast() {
        if (isEmpty()) return false;
        if (--rear == -1) rear = values.length - 1;
        nElements--;
        return true;
    }
    public int getFront() { return isEmpty() ? -1 : values[first]; }
    public int getRear() { return isEmpty() ? -1 : values[rear]; }
    public boolean isEmpty() { return nElements == 0; }
    public boolean isFull() { return nElements == values.length; }
}
```

## Пошаговое объяснение

После добавлений примера first=2, rear=1, массив `[10,30,20]`. deleteFront переводит first в 0; deleteLast переводит rear в 0. Остаётся 10.

## Почему решение корректно

Операции затрагивают только выбранный край и размер. В пустом деке rear непосредственно предшествует first по кольцу; при одном элементе они совпадают. Это свойство сохраняется после опустошения.

## Сложность

Методы O(1), память O(k).

## Пограничные случаи

Ёмкость 1, обе первые вставки, удаление единственного элемента с любого конца, отказ полной/пустой структуры.

## Ошибки и выводы из практики

Адаптация к LeetCode была корректной. Ранее ошибки самостоятельного дека касались rear=-1, чтения rear-1 и движения назад; подробности в [реализации дека](../circular-deque.md). Просмотры не должны менять индексы.



## Навигация

[Список задач](README.md) · [Теория главы](../README.md)
