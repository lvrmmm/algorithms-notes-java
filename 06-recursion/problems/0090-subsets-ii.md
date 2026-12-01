# 90. Subsets II

[Условие](https://leetcode.com/problems/subsets-ii/) · Все различные подмножества массива с повторами.

## Идея

Сначала отсортировать массив, чтобы равные значения стояли рядом. В одном вызове, где перебор начинается с `index`, второе такое же значение как **первый выбор на этой глубине** пропускается. Но в более глубоком вызове равное значение разрешено: так получается, например, `[2,2]`.

## Решение пользователя

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

class Solution {
    public List<List<Integer>> subsetsWithDup(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        List<Integer> current = new ArrayList<>();
        Arrays.sort(nums);
        backtrack(result, nums, current, 0);
        return result;
    }

    private void backtrack(List<List<Integer>> result, int[] nums,
                           List<Integer> current, int index) {
        result.add(new ArrayList<>(current));
        for (int i = index; i < nums.length; i++) {
            if (i > index && nums[i] == nums[i - 1]) continue;
            current.add(nums[i]);
            backtrack(result, nums, current, i + 1);
            current.remove(current.size() - 1);
        }
    }
}
```

Для `[1,2,2]` ответ содержит шесть подмножеств: `[]`, `[1]`, `[2]`, `[1,2]`, `[2,2]`, `[1,2,2]`. Условие `i > index` важно: одинаковые значения запрещены как альтернативный выбор на одном уровне, но разрешены последовательно на разных уровнях.

Время в худшем случае `O(n · 2^n)` плюс сортировка `O(n log n)`; рабочая память `O(n)` без учёта стека библиотечной сортировки и результата, выход до `O(n · 2^n)`. `Arrays.sort(nums)` меняет входной массив; для API, который должен сохранять вход, нужна копия.

[К списку задач](README.md)
