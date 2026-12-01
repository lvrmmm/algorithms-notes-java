# Рекурсивный бинарный поиск

Рекурсия заменяет цикл из [главы 3](../03-binary-search/README.md). Инвариант остаётся тем же: если цель есть, её индекс лежит в текущем закрытом интервале `[left, right]`.

```java
public class RecursiveBinarySearch {
    public static int search(int[] array, int target) {
        if (array == null) throw new IllegalArgumentException("null array");
        return search(array, target, 0, array.length - 1);
    }

    private static int search(int[] array, int target, int left, int right) {
        if (left > right) return -1;
        int mid = left + (right - left) / 2;
        if (array[mid] == target) return mid;
        if (array[mid] > target) return search(array, target, left, mid - 1);
        return search(array, target, mid + 1, right);
    }
}
```

Требуется массив, отсортированный по неубыванию. Если `array[mid] > target`, середина и всё правее исключаются; иначе исключаются середина и всё левее. Интервал строго сокращается. При `left > right` кандидатов больше нет. На пустом массиве база срабатывает сразу.

Время `O(log n)`, глубина и память стека `O(log n)`; [итеративная версия](../03-binary-search/problems/0704-binary-search.md) использует `O(1)` дополнительной памяти. Если есть дубликаты, метод возвращает какое-либо совпадение, не обязательно первое.

Пользователь проверил поиск на существующем числе, двух отсутствующих числах по разные стороны диапазона и повторяющемся значении. Границы и базовый случай в присланной версии были корректны.

[К маршруту](README.md)
