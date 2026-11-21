# 496. Next Greater Element I

- Сложность: Easy
- Темы: монотонный стек, HashMap
- Условие: [Next Greater Element I](https://leetcode.com/problems/next-greater-element-i/)

## Условие

Для каждого значения из nums1 найти первое строго большее справа в nums2, либо -1. nums1 — подмножество nums2, значения уникальны.

## Пример

```text
nums1=[2,4], nums2=[2,1,3,4] → [3,-1]
```

## Идея решения

Стек содержит значения, ожидающие ответа. При встрече большего значения снимаем все меньшие вершины и записываем ответ в таблицу. Вариант из практики сохраняет индекс найденного большего.

## Реализация на Java

```java
import java.util.Map;
import java.util.HashMap;
import java.util.Deque;
import java.util.ArrayDeque;

class Solution {
    public int[] nextGreaterElement(int[] nums1, int[] nums2) {
        Map<Integer, Integer> nextIndex = new HashMap<>();
        Deque<Integer> stack = new ArrayDeque<>();
        for (int i = 0; i < nums2.length; i++) {
            while (!stack.isEmpty() && stack.peek() < nums2[i]) {
                nextIndex.put(stack.pop(), i);
            }
            stack.push(nums2[i]);
        }
        int[] result = new int[nums1.length];
        for (int i = 0; i < nums1.length; i++) {
            Integer index = nextIndex.get(nums1[i]);
            result[i] = index == null ? -1 : nums2[index];
        }
        return result;
    }
}
```

## Пошаговое объяснение

В nums2=[2,1,3,4] стек `[2] → [2,1]`. При 3 снимаются 1 и 2, для обоих записывается индекс 2. Стек [3]. При 4 снимается 3; для 4 ответа нет.

## Почему решение корректно

Значения в стеке строго убывают от дна к вершине. Для них раньше не встретилось большего, иначе они уже были бы удалены. Поэтому текущее большее — первое подходящее справа.

## Сложность

Ожидаемое время O(n+m) с HashMap, где n=nums2.length, m=nums1.length. Память без ответа O(n), ответ O(m).

## Пограничные случаи

Последний элемент; убывающий массив; ближайшее большее не равно глобальному максимуму.

## Ошибки и выводы из практики

Решение было корректным. В таблице хранился индекс, поэтому в ответе нужен nums2[index]. Можно хранить сразу значение, но это другой согласованный вариант. Уникальность значений существенна для ключей таблицы.



## Навигация

[Список задач](README.md) · [Теория главы](../README.md)
