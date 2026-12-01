# 78. Subsets

[Условие](https://leetcode.com/problems/subsets/) · Все подмножества массива различных чисел.

## Идея

Вызов с `index` добавляет в ответ копию текущего набора, затем по очереди выбирает каждый ещё не рассмотренный элемент. Следующий вызов начинает с `i + 1`, поэтому один набор индексов не возникает в ином порядке. После возврата последний элемент удаляется.

## Решение пользователя

```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public List<List<Integer>> subsets(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        List<Integer> current = new ArrayList<>();
        backtrack(result, nums, current, 0);
        return result;
    }

    private void backtrack(List<List<Integer>> result, int[] nums,
                           List<Integer> current, int index) {
        result.add(new ArrayList<>(current));
        for (int i = index; i < nums.length; i++) {
            current.add(nums[i]);
            backtrack(result, nums, current, i + 1);
            current.remove(current.size() - 1);
        }
    }
}
```

Для `[1,2,3]` получится `2^3 = 8` подмножеств, в том числе пустое. Копия `current` обязательна: сохранение самой изменяемой коллекции дало бы ссылки на один и тот же объект. Каждый набор индексов строится в возрастающем порядке, значит повторов нет.

Время `O(n · 2^n)` с учётом копирования результатов. Рабочая память `O(n)` для пути и рекурсии; выход занимает `O(n · 2^n)`.

[К списку задач](README.md)
