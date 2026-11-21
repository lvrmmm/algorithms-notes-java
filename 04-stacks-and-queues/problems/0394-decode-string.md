# 394. Decode String

- Сложность: Medium
- Темы: стек состояний, вложенность
- Условие: [Decode String](https://leetcode.com/problems/decode-string/)

## Условие

Раскрыть корректную строку с конструкциями k[фрагмент], в том числе вложенными. Число k может быть многозначным; обычный текст не содержит цифр.

## Пример

```text
3[a2[c]] → accaccacc
a2[c]d → accd
```

## Идея решения

Храним current и number отдельно. При [ сохраняем внешний фрагмент и число повторений, начинаем новый уровень. При ] дописываем повторённый внутренний фрагмент к сохранённому внешнему.

## Реализация на Java

```java
import java.util.Deque;
import java.util.ArrayDeque;

class Solution {
    public String decodeString(String s) {
        Deque<Integer> counts = new ArrayDeque<>();
        Deque<StringBuilder> fragments = new ArrayDeque<>();
        StringBuilder current = new StringBuilder();
        int number = 0;
        for (int i = 0; i < s.length(); i++) {
            char ch = s.charAt(i);
            if (ch >= '0' && ch <= '9') {
                number = number * 10 + ch - '0';
            } else if (ch == '[') {
                counts.push(number);
                fragments.push(current);
                current = new StringBuilder();
                number = 0;
            } else if (ch == ']') {
                int repetitions = counts.pop();
                StringBuilder previous = fragments.pop();
                for (int j = 0; j < repetitions; j++) previous.append(current);
                current = previous;
            } else {
                current.append(ch);
            }
        }
        return current.toString();
    }
}
```

## Пошаговое объяснение

Стек записан от дна к вершине.

| После символа | counts | fragments | current |
|---|---|---|---|
| 3[ | [3] | [""] | "" |
| a | [3] | [""] | a |
| 2[ | [3,2] | ["",a] | "" |
| c | [3,2] | ["",a] | c |
| первая ] | [3] | [""] | acc |
| вторая ] | [] | [] | accaccacc |

Для a2[c]d перед ] current=c, previous после извлечения=a. append меняет previous на acc, но current всё ещё указывает на отдельный объект c. `current = previous` переключает текущую ссылку на собранный внешний фрагмент. Без присваивания буква d добавилась бы к c, получилось бы cd.

Для 12[a] число накапливается как 0×10+1=1, затем 1×10+2=12. Сбрасывается после сохранения при [, а не после каждой цифры.

## Почему решение корректно

Каждая открытая скобка имеет в двух стеках пару состояния своего внешнего уровня. На ] вложенные конструкции уже раскрыты, поэтому достаточно повторить current и восстановить последнюю пару (LIFO). Отдельный рекурсивный метод не требуется.

## Сложность

Пусть n — входная длина, L — длина результата, d — глубина скобок. Время O(n + S), где S — суммарная длина дописанных фрагментов; верхняя оценка O(n + (d+1)L). Нельзя автоматически писать O(n+L): текст может копироваться на нескольких уровнях. Пиковая живая дополнительная память O(L+d), включая результат; стек уровней O(d).

## Пограничные случаи

Обычный текст до/после скобок; соседние конструкции; многозначный счётчик; глубокая вложенность; повторение 1.

## Ошибки и выводы из практики

- Решение со стеками потребовало подробного разбора: в стек кладётся внешний текст, а не число открывающих скобок.
- Новый StringBuilder на [ обязателен: очистка старого испортила бы объект, уже сохранённый в стеке.
- Главный вопрос практики — зачем current=previous: append изменяет previous, а не current, и присваивание возвращает обработку наружу.
- В первом предложенном коде текущий фрагмент тоже лежал на вершине стека; это корректная альтернативная схема, приведённая ниже.


## Альтернатива из практики: все фрагменты в стеке (Java 21+)

```java
import java.util.Deque;
import java.util.ArrayDeque;

class AllLevelsSolution {
    public String decodeString(String s) {
        Deque<StringBuilder> fragments = new ArrayDeque<>();
        Deque<Integer> counts = new ArrayDeque<>();
        fragments.push(new StringBuilder());
        for (int i = 0; i < s.length(); i++) {
            char ch = s.charAt(i);
            if (ch == ']') {
                StringBuilder current = fragments.pop();
                fragments.peek().repeat(current, counts.pop());
                continue;
            }
            boolean isDigit = false;
            int number = 0;
            while (ch >= '0' && ch <= '9') {
                isDigit = true;
                number = number * 10 + ch - '0';
                ch = s.charAt(++i);
            }
            if (isDigit) {
                counts.push(number);
                fragments.push(new StringBuilder());
                continue;
            }
            fragments.peek().append(ch);
        }
        return fragments.pop().toString();
    }
}
```

После чтения числа i уже указывает на [. continue и увеличение i внешним циклом пропускают её. Это опирается на гарантию корректного входа. [StringBuilder.repeat](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/StringBuilder.html#repeat(java.lang.CharSequence,int)) доступен с Java 21; основное решение с append не зависит от этого метода.


## Навигация

[Список задач](README.md) · [Теория главы](../README.md)
