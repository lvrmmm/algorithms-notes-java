# 39. Combination Sum

[Условие](https://leetcode.com/problems/combination-sum/) · Найти уникальные сочетания положительных кандидатов с заданной суммой; кандидат можно брать многократно.

## Идея

После выбора `candidates[i]` следующий вызов снова получает индекс `i`, разрешая повтор. Индексы никогда не уменьшаются, поэтому перестановки одного сочетания не дублируют ответ. Массив отсортирован: если текущий кандидат уже превышает остаток, все следующие тоже превышают его.

## Решение пользователя

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

class Solution {
    public List<List<Integer>> combinationSum(int[] candidates, int target) {
        Arrays.sort(candidates);
        List<List<Integer>> result = new ArrayList<>();
        List<Integer> current = new ArrayList<>();
        backtrack(result, candidates, current, 0, target, 0);
        return result;
    }

    private void backtrack(List<List<Integer>> result, int[] candidates,
                           List<Integer> current, int sum, int target, int index) {
        if (sum == target) {
            result.add(new ArrayList<>(current));
            return;
        }
        for (int i = index; i < candidates.length; i++) {
            if (sum + candidates[i] > target) break;
            current.add(candidates[i]);
            backtrack(result, candidates, current,
                      sum + candidates[i], target, i);
            current.remove(current.size() - 1);
        }
    }
}
```

Для `[2,3,6,7]`, `target=7` получаются `[2,2,3]` и `[7]`. Положительность кандидатов гарантирует, что сумма строго растёт, а глубина не превышает `target / min(candidates)`. Без этого ограничения повторный выбор одного числа мог бы не приближать к базе.

Время зависит от числа допустимых частичных сочетаний и может расти экспоненциально; точную полезную оценку дают размер дерева поиска и стоимость копирования найденных ответов. Рабочая память — `O(target / min(candidates))` по глубине и пути, плюс память результата. `Arrays.sort` меняет входной массив.

[К списку задач](README.md)
