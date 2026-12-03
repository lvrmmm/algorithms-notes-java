# 347. Top K Frequent Elements

[Условие](https://leetcode.com/problems/top-k-frequent-elements/) · Вернуть `k` наиболее частых значений в любом порядке.

## Идея

Посчитать частоты, собрать уникальные ключи и применить Quickselect к ключам по их частоте. После разбиения суффикс начиная с индекса `m-k` содержит `k` подходящих ключей, где `m` — число уникальных значений.

## Решение пользователя

Повторная отправка того же решения в чате не считается отдельной задачей.

```java
import java.util.Arrays;
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int[] topKFrequent(int[] nums, int k) {
        Map<Integer, Integer> counts = new HashMap<>();
        for (int x : nums) counts.merge(x, 1, Integer::sum);

        int[] keys = new int[counts.size()];
        int i = 0;
        for (int key : counts.keySet()) keys[i++] = key;

        int target = keys.length - k;
        quickSelect(keys, 0, keys.length - 1, counts, target);
        return Arrays.copyOfRange(keys, target, keys.length);
    }

    private void quickSelect(int[] keys, int low, int high,
                             Map<Integer, Integer> counts, int target) {
        if (low >= high) return;

        int pivot = counts.get(keys[low]);
        int left = low;
        int right = high + 1;
        while (true) {
            while (left + 1 <= high && counts.get(keys[++left]) < pivot);
            while (right - 1 >= low && counts.get(keys[--right]) > pivot);
            if (left >= right) break;
            swap(keys, left, right);
        }
        swap(keys, low, right);

        if (right == target) return;
        if (right > target) quickSelect(keys, low, right - 1, counts, target);
        else quickSelect(keys, right + 1, high, counts, target);
    }

    private void swap(int[] a, int i, int j) {
        int t = a[i]; a[i] = a[j]; a[j] = t;
    }
}
```

Подсчёт занимает `O(n)` ожидаемого времени и `O(m)` памяти. Quickselect — `O(m)` в среднем и `O(m²)` в худшем случае; рекурсивный стек до `O(m)`. Массив ответа занимает `O(k)`. Порядок `HashMap` не важен; при равных частотах любой подходящий набор допустим. Предполагаются ограничения задачи: `1 <= k <= m`.

Альтернативы: куча размера `k` — `O(n + m log k)` ожидаемого времени; корзины по частоте — `O(n)` времени и памяти, если хранить группы частот.

[Quickselect](../quickselect.md) · [К списку задач](README.md)
