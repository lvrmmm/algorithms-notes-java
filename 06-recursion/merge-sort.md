# Сортировка слиянием

Сортировка слиянием делит массив на две части, рекурсивно сортирует каждую и объединяет два отсортированных диапазона. Диапазон из нуля или одного элемента уже отсортирован.

## Слияние

Для `[1, 4, 4]` и `[2, 4, 7]` указатели `i` и `j` начинают у первых элементов. Меньший следующий элемент переносится во вспомогательный массив, затем его указатель сдвигается. Когда одна часть закончилась, переносится остаток другой.

Инвариант: перед каждой записью `workSpace[k]` диапазон `workSpace[low..k)` уже содержит наименьшие взятые элементы в правильном порядке, а `i` и `j` указывают на первые ещё не взятые элементы своих половин.

## Реализация на Java

Это оформленная версия алгоритма, который пользователь написал для массива и затем применил в задаче 912.

```java
public class MergeSort {
    public static void sort(int[] array) {
        if (array == null) throw new IllegalArgumentException("null array");
        int[] workSpace = new int[array.length];
        sort(array, workSpace, 0, array.length - 1);
    }

    private static void sort(int[] array, int[] workSpace, int low, int high) {
        if (low >= high) return;
        int mid = low + (high - low) / 2;
        sort(array, workSpace, low, mid);
        sort(array, workSpace, mid + 1, high);
        merge(array, workSpace, low, mid, high);
    }

    private static void merge(int[] array, int[] workSpace,
                              int low, int mid, int high) {
        int i = low, j = mid + 1, k = low;
        while (i <= mid && j <= high) {
            if (array[i] <= array[j]) workSpace[k++] = array[i++];
            else workSpace[k++] = array[j++];
        }
        while (i <= mid) workSpace[k++] = array[i++];
        while (j <= high) workSpace[k++] = array[j++];
        for (int p = low; p <= high; p++) array[p] = workSpace[p];
    }
}
```

База покрывает также пустой массив: начальные границы `0` и `-1`. Вспомогательный массив создаётся один раз; его повторно используют все вызовы. Условие `<=` при равенстве берёт элемент из левой части, поэтому при сортировке записей с одинаковыми ключами сохраняется их исходный взаимный порядок — сортировка **устойчива**. При одном лишь `int` это свойство не видно, но оно важно для объектов.

Каждый уровень рекурсии обрабатывает суммарно `n` элементов, уровней `O(log n)`: время `O(n log n)` для любого порядка входа. Массив требует `O(n)` дополнительной памяти; стек вызовов — `O(log n)`. Сортировка не является «на месте» в смысле `O(1)` дополнительной памяти.

[Princeton — Mergesort](https://algs4.cs.princeton.edu/22mergesort/) · [К маршруту](README.md)
