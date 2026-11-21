# 155. Min Stack

- Сложность: Medium
- Темы: стек минимумов
- Условие: [Min Stack](https://leetcode.com/problems/min-stack/)

## Условие

Поддерживать push, pop, top и getMin без линейного поиска минимума. pop/top/getMin вызываются для непустого стека.

## Пример

```text
push(5),push(3),push(7),push(2): min=2; pop(): min=3
```

## Идея решения

Два стека одинакового размера. На каждом уровне второго стека хранится минимум префикса первого до этого уровня.

## Реализация на Java

```java
import java.util.Deque;
import java.util.ArrayDeque;

class MinStack {
    private final Deque<Integer> stack = new ArrayDeque<>();
    private final Deque<Integer> minimum = new ArrayDeque<>();
    public MinStack() {}
    public void push(int value) {
        stack.push(value);
        int min = minimum.isEmpty() ? Integer.MAX_VALUE : minimum.peek();
        if (value < min) minimum.push(value);
        else minimum.push(min);
    }
    public void pop() { stack.pop(); minimum.pop(); }
    public int top() { return stack.peek(); }
    public int getMin() { return minimum.peek(); }
}
```

## Пошаговое объяснение

От дна к вершине: основной `[5,3,7,2]`, минимумы `[5,3,3,2]`. При удалении 2 одновременно снимается минимум 2, и становится доступен прежний минимум 3.

## Почему решение корректно

Размеры стеков совпадают, каждый уровень хранит минимум своего префикса. Добавление записывает min(старый минимум, новое число); удаление восстанавливает сохранённое состояние.

## Сложность

Память O(n). pop/top/getMin O(1). С ArrayDeque push амортизированно O(1), отдельное расширение массива может быть O(n). Это отличие реализации коллекции от фиксированного числа логических операций важно: строгая гарантия O(1) на каждую операцию потребовала бы иной основы, например связных узлов с сохранённым минимумом.

## Пограничные случаи

Повторяющиеся минимумы, Integer.MAX_VALUE первым, Integer.MIN_VALUE, восстановление минимума после pop.

## Ошибки и выводы из практики

В else выполнялось minimum.push(minimum.peek()). При первом Integer.MAX_VALUE сравнение value < min ложно, peek пустого стека возвращает null, а ArrayDeque отвергает null. Исправлено на minimum.push(min).



## Навигация

[Список задач](README.md) · [Теория главы](../README.md)
