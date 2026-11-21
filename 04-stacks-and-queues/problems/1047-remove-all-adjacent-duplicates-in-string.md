# 1047. Remove All Adjacent Duplicates In String

- Сложность: Easy
- Темы: стек, строка
- Условие: [Remove All Adjacent Duplicates In String](https://leetcode.com/problems/remove-all-adjacent-duplicates-in-string/)

## Условие

Повторно удалять пары соседних одинаковых букв до исчезновения таких пар. Вернуть оставшуюся строку.

## Пример

```text
abbaca → ca
```

## Идея решения

Вершина — последняя сохранившаяся буква. Совпадение с текущей удаляет пару, иначе текущая буква добавляется.

## Реализация на Java

```java
import java.util.Deque;
import java.util.ArrayDeque;

class Solution {
    public String removeDuplicates(String s) {
        Deque<Character> stack = new ArrayDeque<>();
        for (char ch : s.toCharArray()) {
            if (!stack.isEmpty() && stack.peek() == ch) stack.pop();
            else stack.push(ch);
        }
        StringBuilder result = new StringBuilder();
        while (!stack.isEmpty()) result.append(stack.pop());
        return result.reverse().toString();
    }
}
```

## Пошаговое объяснение

От дна к вершине: `[a] → [a,b] → [a] → [] → [c] → [c,a]`. Извлечение даёт ac, разворот — ca.

## Почему решение корректно

Стек — сокращённый результат обработанного префикса без одинаковых соседей. Новая пара возможна только между вершиной и текущей буквой. После удаления текущая буква тоже исчезла, сравнивать её повторно нельзя.

## Сложность

Время O(n), память O(n), включая toCharArray и сборку результата.

## Пограничные случаи

Одна буква; все буквы одинаковы; цепочка новых пар после удаления; пустой результат.

## Ошибки и выводы из практики

Изначально были вложенные if и две одинаковые ветки push. Объединены проверки непустоты и равенства; && защищает peek. Логических ошибок не было. reverse нужен при извлечении через pop, иначе строка перевёрнута.



## Навигация

[Список задач](README.md) · [Теория главы](../README.md)
