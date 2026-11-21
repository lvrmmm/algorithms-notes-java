# 1438. Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit

- Сложность: Medium
- Темы: два монотонных дека, переменное окно
- Условие: [Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit](https://leetcode.com/problems/longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit/)

## Условие

Найти длину максимального непрерывного подмассива, где абсолютная разница любой пары не превышает limit. Это равносильно max-min <= limit; сравнения только соседей недостаточно.

## Пример

```text
[8,2,4,7], limit=4 → 2
[1,3,2,5], limit=2 → 3
```

## Идея решения

Расширяем окно справа. Два дека индексов поддерживают минимум и максимум. Пока окно недопустимо, двигаем left и удаляем устаревшие индексы. После восстановления условия обновляем длину.

## Реализация на Java

```java
import java.util.Deque;
import java.util.ArrayDeque;

class Solution {
    public int longestSubarray(int[] nums, int limit) {
        int left = 0;
        int result = 0;
        Deque<Integer> minDeque = new ArrayDeque<>();
        Deque<Integer> maxDeque = new ArrayDeque<>();
        for (int right = 0; right < nums.length; right++) {
            while (!maxDeque.isEmpty() && nums[maxDeque.peekLast()] <= nums[right])
                maxDeque.pollLast();
            maxDeque.offerLast(right);
            while (!minDeque.isEmpty() && nums[minDeque.peekLast()] >= nums[right])
                minDeque.pollLast();
            minDeque.offerLast(right);
            while (nums[maxDeque.peekFirst()] - nums[minDeque.peekFirst()] > limit) {
                left++;
                while (!maxDeque.isEmpty() && maxDeque.peekFirst() < left) maxDeque.pollFirst();
                while (!minDeque.isEmpty() && minDeque.peekFirst() < left) minDeque.pollFirst();
            }
            result = Math.max(result, right - left + 1);
        }
        return result;
    }
}
```

## Пошаговое объяснение

В [1,3,2,5], limit=2 до 5 окно [1,3,2] длины 3 допустимо. После 5:

| left | Окно | max-min |
|---:|---|---:|
| 0 | [1,3,2,5] | 4 |
| 1 | [3,2,5] | 3 |
| 2 | [2,5] | 3 |
| 3 | [5] | 0 |

Удаление 3 не меняет разницу: это не экстремум. Поэтому сокращение — while, а не if. Ответ остаётся 3, хотя последнее окно короче.

Новый индекс всегда добавляется в оба дека. При сокращении окна повторно добавлять его не нужно. Новый максимум 6 удаляет с конца кандидатов 3 и 5 в [8,5,3], оставляя [8,6].

## Почему решение корректно

В начале деков находятся экстремумы текущего окна. Расширение не уменьшает max-min, сокращение не увеличивает. Отброшенная левая граница уже дала недопустимое окно и не станет допустимой при дальнейшем расширении. После сокращения окно максимально длинное допустимое для данного right; максимум этих длин — ответ.

## Сложность

Время O(n), память O(n): left/right идут только вперёд, каждый индекс добавляется/удаляется один раз в каждом деке. Разность int безопасна при ограничениях задачи (положительные nums до 10^9); для произвольных int следует приводить к long до вычитания.

## Пограничные случаи

limit=0; все одинаковы; несколько сокращений за шаг; один элемент. limit неотрицателен, поэтому окно из одного элемента допустимо и деки при проверке разницы не опустеют.

## Ошибки и выводы из практики

В попытке смешивались стеки и деки: push/pop/peek работали с началом, а требовалось удалять кандидатов с конца. Использовалась необъявленная i вместо right; right не увеличивался; были лишняя скобка и пропущенный &&. В исправленном варианте внешний for двигает right, offerLast/pollLast работают с кандидатами, pollFirst — с устаревшими индексами. Рабочий код был показан по просьбе; последующего самостоятельного решения в переписке не было.



## Навигация

[Список задач](README.md) · [Теория главы](../README.md)
