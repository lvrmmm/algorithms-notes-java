# 225. Implement Stack using Queues

- Сложность: Easy
- Темы: две очереди, моделирование LIFO
- Условие: [Implement Stack using Queues](https://leetcode.com/problems/implement-stack-using-queues/)

## Условие

Реализовать стек с помощью FIFO-операций очередей. pop и top вызываются для непустого стека.

## Пример

```text
push(1), push(2), push(3) → извлекаем 3,2,1
```

## Идея решения

При push переносим старые элементы во временную очередь, добавляем новый в основную, затем возвращаем старые за него. В начале основной очереди всегда вершина стека.

## Реализация на Java

```java
import java.util.Queue;
import java.util.ArrayDeque;

class MyStack {
    private final Queue<Integer> queueIn = new ArrayDeque<>();
    private final Queue<Integer> queueOut = new ArrayDeque<>();
    public MyStack() {}
    public void push(int x) {
        while (!queueIn.isEmpty()) queueOut.offer(queueIn.poll());
        queueIn.offer(x);
        while (!queueOut.isEmpty()) queueIn.offer(queueOut.poll());
    }
    public int pop() { return queueIn.poll(); }
    public int top() { return queueIn.peek(); }
    public boolean empty() { return queueIn.isEmpty(); }
}
```

## Пошаговое объяснение

Очереди от начала к концу: перед push(3) основная `[2,1]`. Перенос даёт временную `[2,1]`; основная получает `[3]`, затем `[3,2,1]`.

## Почему решение корректно

После каждого публичного метода queueOut пуста, queueIn содержит все элементы от последнего добавленного к первому. Поэтому FIFO-удаление основной очереди реализует LIFO стека.

## Сложность

push O(n), pop/top/empty O(1), память O(n).

## Пограничные случаи

Один элемент; добавление после нескольких удалений; пустой стек проверяется empty.

## Ошибки и выводы из практики

В top была лишняя ветка чтения queueOut, а empty проверял обе очереди. Временная очередь пуста после операции, поэтому достаточно queueIn.

## Дополнение, обсуждённое как идея

Можно использовать одну очередь: добавить новый элемент в конец и перенести прежнее количество элементов из начала в конец. Это оставит новый элемент первым; сложность push также O(n). Отдельная реализация в переписке не выполнялась.

## Навигация

[Список задач](README.md) · [Теория главы](../README.md)
