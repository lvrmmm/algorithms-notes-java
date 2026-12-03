# 973. K Closest Points to Origin

[Условие](https://leetcode.com/problems/k-closest-points-to-origin/) · Вернуть любые `k` ближайших к началу координат точек.

## Идея

Сравнивать точки по квадрату расстояния `x²+y²`: корень не меняет порядок. Quickselect ставит границу на индекс `k-1`, после чего первые `k` точек подходят. Переставляются целые строки `int[]`.

## Исправленное решение пользователя

```java
import java.util.Arrays;

class Solution {
    public int[][] kClosest(int[][] points, int k) {
        int idx = quickSelect(points, 0, points.length - 1, k - 1);
        return Arrays.copyOfRange(points, 0, idx + 1);
    }

    private int quickSelect(int[][] points, int low, int high, int target) {
        if (low >= high) return low;

        long pivot = dist2(points[low]);
        int left = low;
        int right = high + 1;
        while (true) {
            while (left + 1 <= high && dist2(points[++left]) < pivot);
            while (right - 1 >= low && dist2(points[--right]) > pivot);
            if (left >= right) break;
            swap(points, left, right);
        }
        swap(points, low, right);

        if (right == target) return right;
        if (right > target) return quickSelect(points, low, right - 1, target);
        return quickSelect(points, right + 1, high, target);
    }

    private long dist2(int[] p) {
        return (long) p[0] * p[0] + (long) p[1] * p[1];
    }

    private void swap(int[][] a, int i, int j) {
        int[] t = a[i]; a[i] = a[j]; a[j] = t;
    }
}
```

Время Quickselect в среднем `O(n)`, в худшем `O(n²)`; стек до `O(n)`, ответ — `O(k)` ссылок на точки. `copyOfRange` копирует внешний массив, сами точки остаются теми же объектами. Код предполагает допустимый `k` и непустой массив из условий задачи. Равные расстояния допустимы: нужен любой набор из `k` ближайших точек.

Первая версия ошибалась в индексах и границах сканирования; здесь квадрат расстояния вычисляется в `long`, а левый и правый поиски ограничены текущим диапазоном. Альтернатива: куча размера `k` за `O(n log k)`.

[Quickselect](../quickselect.md) · [К списку задач](README.md)
