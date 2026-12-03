# 215. Kth Largest Element in an Array

[Условие](https://leetcode.com/problems/kth-largest-element-in-an-array/) · Найти `k`-й наибольший элемент, учитывая повторы как отдельные позиции.

## Идея

При порядке по возрастанию целевой индекс равен `n-k`. После разбиения первая опора уже на окончательном индексе; продолжать нужно только в части с целевым индексом.

## Исправленное решение пользователя

```java
class Solution {
    public int findKthLargest(int[] nums, int k) {
        return partition(nums, 0, nums.length - 1, nums.length - k);
    }

    public int partition(int[] array, int low, int high, int target) {
        if (high - low <= 0) return array[low];

        int pivot = array[low];
        int left = low;
        int right = high + 1;
        while (true) {
            while (left < high && array[++left] < pivot);
            while (right > low && array[--right] > pivot);
            if (left >= right) break;
            swap(array, left, right);
        }
        swap(array, low, right);

        if (right == target) return array[right];
        if (right > target) return partition(array, low, right - 1, target);
        return partition(array, right + 1, high, target);
    }

    private void swap(int[] array, int i, int j) {
        int temp = array[i];
        array[i] = array[j];
        array[j] = temp;
    }
}
```

Среднее время `O(n)`, худшее `O(n²)` из-за фиксированной первой опоры; память стека в худшем случае `O(n)`. Массив изменяется. Код предполагает непустой массив и `1 <= k <= n`. В ранней версии базовый случай возвращал `low` вместо `array[low]`; ещё раньше поиск продолжался только справа.

Альтернативы: сортировка за `O(n log n)`; куча размера `k` за `O(n log k)` времени и `O(k)` памяти.

[Quickselect](../quickselect.md) · [К списку задач](README.md)
