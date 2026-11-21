# 71. Simplify Path

- Сложность: Medium
- Темы: стек, дек, строка
- Условие: [Simplify Path](https://leetcode.com/problems/simplify-path/)

## Условие

Упростить абсолютный Unix-путь: убрать повторные разделители, обработать . и .., вернуть канонический путь. Имена вроде ... — обычные имена.

## Пример

```text
/home/user/../docs//./ → /home/docs
/../../ → /
```

## Идея решения

Разбиваем по /. Пустые части и . игнорируем, .. снимает последнюю директорию, обычное имя кладём в стек. Для сборки читаем дек с противоположного конца.

## Реализация на Java

```java
import java.util.Deque;
import java.util.ArrayDeque;

class Solution {
    public String simplifyPath(String path) {
        Deque<String> stack = new ArrayDeque<>();
        for (String part : path.split("/")) {
            if (part.isEmpty() || part.equals(".")) continue;
            if (part.equals("..")) {
                if (!stack.isEmpty()) stack.pop();
            } else stack.push(part);
        }
        StringBuilder result = new StringBuilder();
        while (!stack.isEmpty()) result.append('/').append(stack.removeLast());
        return result.length() == 0 ? "/" : result.toString();
    }
}
```

## Пошаговое объяснение

После home/user/.. в стеке остаётся home; docs добавляется к нему. push помещает docs в начало дека, removeLast сначала выдаёт home, затем docs.

## Почему решение корректно

Стек содержит директории упрощённого пути обработанного префикса. .. отменяет последний переход, но не поднимается выше корня.

## Сложность

Время O(n), память O(n), где n — длина строки. Учитывается суммарная длина частей и результата.

## Пограничные случаи

Корень, много /, .. у корня, завершающий /, имена ... и ....

## Ошибки и выводы из практики

Первая сборка через `insert(0, ...)` сдвигала накопленный текст и давала O(n²) в худшем случае. Заменена на append с извлечением через removeLast.



## Навигация

[Список задач](README.md) · [Теория главы](../README.md)
