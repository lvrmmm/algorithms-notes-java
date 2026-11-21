# 682. Baseball Game

- Сложность: Easy
- Темы: стек, моделирование
- Условие: [Baseball Game](https://leetcode.com/problems/baseball-game/)

## Условие

Обработать записи очков: число добавляет результат, C отменяет последний, D добавляет удвоенный последний, + добавляет сумму двух последних. Вернуть сумму действующих результатов.

## Пример

```text
["5", "2", "C", "D", "+"] → 30
```

## Идея решения

Храним действующие записи в стеке и обновляем общую сумму одновременно с каждой командой.

## Реализация на Java

```java
import java.util.Deque;
import java.util.ArrayDeque;

class Solution {
    public int calPoints(String[] operations) {
        Deque<Integer> stack = new ArrayDeque<>();
        int result = 0;
        for (String op : operations) {
            switch (op) {
                case "+":
                    int last = stack.pop();
                    int before = stack.peek();
                    stack.push(last);
                    stack.push(last + before);
                    result += last + before;
                    break;
                case "D":
                    int doubled = 2 * stack.peek();
                    stack.push(doubled);
                    result += doubled;
                    break;
                case "C":
                    result -= stack.pop();
                    break;
                default:
                    int value = Integer.parseInt(op);
                    stack.push(value);
                    result += value;
            }
        }
        return result;
    }
}
```

## Пошаговое объяснение

Стек: `[5] → [5,2] → [5] → [5,10] → [5,10,15]`. Сумма 30. Для команды + временно снимаем последний результат, чтобы увидеть предпоследний, затем обязательно восстанавливаем снятый.

## Почему решение корректно

После команды стек содержит ровно действующие записи, result равен их сумме. Каждая ветка одинаково меняет оба представления.

## Сложность

Время O(n) при ограниченной длине числовых токенов; память O(n). Добавления в ArrayDeque амортизированно O(1).

## Пограничные случаи

Отрицательные записи, отмена всех записей, последовательные команды. Наличие нужного количества результатов гарантировано.

## Ошибки и выводы из практики

Исходная логика была правильной. Integer.parseInt вызывался дважды для одного токена — преобразование сохранено в переменной. Отмена отрицательного результата увеличивает сумму: 3 - (-2) = 5.



## Навигация

[Список задач](README.md) · [Теория главы](../README.md)
