# 232. Implement Queue using Stacks

- Сложность: Easy
- Темы: два стека, амортизация
- Условие: [Implement Queue using Stacks](https://leetcode.com/problems/implement-queue-using-stacks/)

## Условие

Реализовать FIFO-очередь только стандартными операциями двух стеков. Вызовы pop и peek корректны по условию.

## Пример

```text
push(1), push(2), peek(), push(3), pop() → peek=1, pop=1
```

## Идея решения

Входной стек принимает новые элементы. Выходной отдаёт старые. Переносим все элементы только при пустом выходном стеке, разворачивая их порядок.

## Реализация на Java

```java
import java.util.Deque;
import java.util.ArrayDeque;

class MyQueue {
    private final Deque<Integer> stackIn = new ArrayDeque<>();
    private final Deque<Integer> stackOut = new ArrayDeque<>();
    public MyQueue() {}
    public void push(int x) { stackIn.push(x); }
    private void prepareOutput() {
        if (stackOut.isEmpty()) {
            while (!stackIn.isEmpty()) stackOut.push(stackIn.pop());
        }
    }
    public int pop() { prepareOutput(); return stackOut.pop(); }
    public int peek() { prepareOutput(); return stackOut.peek(); }
    public boolean empty() { return stackIn.isEmpty() && stackOut.isEmpty(); }
}
```

## Пошаговое объяснение

Стеки от дна к вершине: после push(1),push(2) вход `[1,2]`. peek переносит в выход `[2,1]` и возвращает 1 без удаления. push(3) оставляет выход прежним и создаёт вход `[3]`. Извлекаем 1, затем 2 и только затем переносим 3.

## Почему решение корректно

В выходном стеке сверху самый старый элемент. Все элементы входного новее элементов выходного. Пока выход непуст, перенос нарушил бы FIFO, поэтому он запрещён.

## Сложность

push амортизированно O(1) с ArrayDeque; pop/peek O(n) в худшем случае переноса и амортизированно O(1). m операций суммарно O(m). Память O(n).

## Пограничные случаи

Чередование добавлений и просмотров, новые элементы при непустом stackOut, перенос после исчерпания выхода.

## Ошибки и выводы из практики

Логика исходного решения корректна. Дублирование переноса в pop и peek вынесено в private-метод. Проверять пустоту нужно у обоих стеков.



## Навигация

[Список задач](README.md) · [Теория главы](../README.md)
