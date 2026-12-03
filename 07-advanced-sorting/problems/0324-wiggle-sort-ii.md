# 324. Wiggle Sort II

[Условие](https://leetcode.com/problems/wiggle-sort-ii/) · Переставить значения так, чтобы `nums[0] < nums[1] > nums[2] < …`. Условие гарантирует существование ответа.

## Идея

Quickselect находит медиану. Затем трёхстороннее разбиение распределяет значения больше, равные и меньше медианы по **виртуальному порядку** индексов. Формула `(1 + 2*i) % (n | 1)` сначала посещает нечётные позиции, затем чётные. Для `n=6` порядок: `1,3,5,0,2,4`. Значения больше медианы попадают в будущие пики, меньшие — во впадины; равные остаются посередине виртуального порядка.

## Решение пользователя

```java
class Solution {
    public void wiggleSort(int[] nums) {
        int n = nums.length;
        int median = findKthLargest(nums, (n + 1) / 2);

        int left = 0, i = 0, right = n - 1;
        while (i <= right) {
            if (nums[vi(i, n)] > median) {
                swap(nums, vi(left++, n), vi(i++, n));
            } else if (nums[vi(i, n)] < median) {
                swap(nums, vi(right--, n), vi(i, n));
            } else {
                i++;
            }
        }
    }

    private int vi(int i, int n) {
        return (1 + 2 * i) % (n | 1);
    }

    private void swap(int[] a, int i, int j) {
        int t = a[i]; a[i] = a[j]; a[j] = t;
    }

    private int findKthLargest(int[] nums, int k) {
        int lo = 0, hi = nums.length - 1;
        while (true) {
            if (lo >= hi) return nums[lo];
            int p = partition(nums, lo, hi);
            if (p == k - 1) return nums[p];
            if (p < k - 1) lo = p + 1;
            else hi = p - 1;
        }
    }

    private int partition(int[] a, int lo, int hi) {
        int pivot = a[hi];
        int i = lo;
        for (int j = lo; j < hi; j++) {
            if (a[j] > pivot) swap(a, i++, j);
        }
        swap(a, i, hi);
        return i;
    }
}
```

При обмене с `right` индекс `i` остаётся: пришедший элемент ещё неизвестен. Для `[1,5,1,1,6,4]` возможен результат `[1,6,1,4,1,5]`; строгие сравнения выполняются. Для `n=1` метод безопасен. Массив из одинаковых значений не имеет допустимого строгого wiggle-порядка и не входит в обещанные входы.

Quickselect с последней опорой: `O(n)` в среднем, `O(n²)` в худшем случае. Разбиение по виртуальным индексам: `O(n)`. Дополнительная память `O(1)`, рекурсии нет. Альтернатива после сортировки: разделить отсортированные значения на половины и заполнять чётные и нечётные позиции с концов половин; `O(n log n)` времени и `O(n)` памяти.

[Разбиение](../partition.md) · [К списку задач](README.md)
