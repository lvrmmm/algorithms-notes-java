# 912. Sort an Array

[Условие](https://leetcode.com/problems/sort-an-array/) · Отсортировать массив без библиотечной сортировки за `O(n log n)`.

## Идея

Рекурсивно сортировать две половины, затем слить их в один вспомогательный массив, общий для всех вызовов. На каждом уровне слияние обрабатывает суммарно `n` элементов.

## Решение пользователя

```java
class Solution {
    public int[] sortArray(int[] nums) {
        int[] workSpace = new int[nums.length];
        recMergeSort(workSpace, nums, 0, nums.length - 1);
        return nums;
    }

    private void recMergeSort(int[] workSpace, int[] nums, int low, int high) {
        if (low >= high) return;
        int mid = low + (high - low) / 2;
        recMergeSort(workSpace, nums, low, mid);
        recMergeSort(workSpace, nums, mid + 1, high);
        merge(workSpace, nums, low, mid, high);
    }

    private void merge(int[] workSpace, int[] nums,
                       int low, int mid, int high) {
        int i = low, j = mid + 1, k = low;
        while (i <= mid && j <= high) {
            if (nums[i] <= nums[j]) workSpace[k++] = nums[i++];
            else workSpace[k++] = nums[j++];
        }
        while (i <= mid) workSpace[k++] = nums[i++];
        while (j <= high) workSpace[k++] = nums[j++];
        for (int index = low; index <= high; index++) {
            nums[index] = workSpace[index];
        }
    }
}
```

До вызова `merge` обе половины отсортированы. Указатели берут минимальный следующий элемент; после одного исчерпанного диапазона остаток другого уже находится в правильном порядке. Копирование возвращает отсортированный диапазон в `nums`. Условие `<=` сохраняет устойчивость при равных ключах.

Время `O(n log n)` в худшем случае, вспомогательный массив `O(n)`, стек `O(log n)`. Ограничения задачи задают `n >= 1`; базовый случай также корректно обрабатывает пустой массив при локальной проверке.

[Теория сортировки](../merge-sort.md) · [К списку задач](README.md)
