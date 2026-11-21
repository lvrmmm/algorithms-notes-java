# 622. Design Circular Queue

- Сложность: Medium
- Темы: кольцевая очередь, массив
- Условие: [Design Circular Queue](https://leetcode.com/problems/design-circular-queue/)

## Условие

Реализовать очередь ёмкости k. enQueue/deQueue возвращают успех; Front/Rear на пустой очереди возвращают -1. k положительно по условию.

## Пример

```text
k=3: добавить 10,20,30; удалить 10; добавить 40 → очередь [20,30,40]
```

## Идея решения

Храним первый и последний индексы и размер. Индексы переходят через границу массива, физического сдвига нет.

## Реализация на Java

```java
class MyCircularQueue {
    private final int[] values;
    private int nElements;
    private int first;
    private int rear = -1;
    public MyCircularQueue(int k) { values = new int[k]; }
    public boolean enQueue(int value) {
        if (isFull()) return false;
        if (rear == values.length - 1) rear = -1;
        values[++rear] = value;
        nElements++;
        return true;
    }
    public boolean deQueue() {
        if (isEmpty()) return false;
        first++;
        if (first == values.length) first = 0;
        nElements--;
        return true;
    }
    public int Front() { return isEmpty() ? -1 : values[first]; }
    public int Rear() { return isEmpty() ? -1 : values[rear]; }
    public boolean isEmpty() { return nElements == 0; }
    public boolean isFull() { return nElements == values.length; }
}
```

## Пошаговое объяснение

После примера физический массив `[40,20,30]`, first=1, rear=0. Читаем с first по кольцу. После полного опустошения расположение индексов готово к повторному использованию.

## Почему решение корректно

Действующие элементы идут от first в порядке добавления по кольцу. Удаление сдвигает только начало, поэтому FIFO сохраняется. Счётчик однозначно различает полную и пустую очередь.

## Сложность

Каждый метод O(1); память O(k), создание массива O(k).

## Пограничные случаи

k=1; несколько оборотов; просмотр пустоты; повторное добавление после удаления последнего.

## Ошибки и выводы из практики

Нормализация first сначала была отложена до следующего deQueue/Front. Перенесена сразу после first++. В повторной версии ошибочно присваивалось rear=0 вместо first=0. Из Front/Rear убраны ненужные изменения границ; проверка пустоты сохранена.



## Навигация

[Список задач](README.md) · [Теория главы](../README.md)
