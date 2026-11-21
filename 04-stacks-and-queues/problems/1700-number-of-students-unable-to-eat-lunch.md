# 1700. Number of Students Unable to Eat Lunch

- Сложность: Easy
- Темы: очередь, счётчики
- Условие: [Number of Students Unable to Eat Lunch](https://leetcode.com/problems/number-of-students-unable-to-eat-lunch/)

## Условие

Студенты хотят сэндвич типа 0 или 1. Подходящий первый студент берёт верхний сэндвич, неподходящий идёт в конец. Если никто не хочет верхний сэндвич, процесс прекращается. Вернуть число оставшихся.

## Пример

```text
students=[1,1,0,0], sandwiches=[0,1,0,1] → 0
```

## Идея решения

Сначала было моделирование очереди, затем замечено: если хотя бы один студент хочет текущий тип, он доберётся до начала. Достаточно количества студентов каждого типа.

## Реализация на Java

```java
class Solution {
    public int countStudents(int[] students, int[] sandwiches) {
        int circular = 0;
        int square = 0;
        for (int student : students) {
            if (student == 0) circular++;
            else square++;
        }
        for (int sandwich : sandwiches) {
            if (sandwich == 0) {
                if (circular == 0) return circular + square;
                circular--;
            } else {
                if (square == 0) return circular + square;
                square--;
            }
        }
        return circular + square;
    }
}
```

## Пошаговое объяснение

Для примера счётчики (0:2,1:2). Сэндвичи по очереди меняют их на (1,2),(1,1),(0,1),(0,0). Порядок студентов не влияет на возможность забрать текущий сэндвич.

## Почему решение корректно

Счётчики равны числу ещё не обслуженных студентов каждого типа. При положительном счётчике нужный студент достигнет начала за конечное число перемещений. При нулевом счётчике никакая перестановка не поможет.

## Сложность

Со счётчиками O(n) времени и O(1) памяти. Моделирование очереди — O(n²) времени в худшем случае и O(n) памяти.

## Пограничные случаи

Все одного типа; первый сэндвич никому не подходит; все обслужены; остановка после нескольких успешных выдач.

## Ошибки и выводы из практики

Оба решения были корректны. В моделировании attempts фиксирует размер до полного круга, чтобы избежать бесконечного вращения. Оптимизация убрала ненужный порядок студентов.


## Первое решение: моделирование

```java
import java.util.Queue;
import java.util.ArrayDeque;

class QueueSolution {
    public int countStudents(int[] students, int[] sandwiches) {
        Queue<Integer> queue = new ArrayDeque<>();
        for (int student : students) queue.offer(student);
        for (int sandwich : sandwiches) {
            boolean served = false;
            int attempts = queue.size();
            while (attempts > 0) {
                int student = queue.poll();
                if (student == sandwich) {
                    served = true;
                    break;
                }
                queue.offer(student);
                attempts--;
            }
            if (!served) return queue.size();
        }
        return queue.size();
    }
}
```


## Навигация

[Список задач](README.md) · [Теория главы](../README.md)
