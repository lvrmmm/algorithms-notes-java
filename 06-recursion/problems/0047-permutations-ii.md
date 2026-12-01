# 47. Permutations II

[Условие](https://leetcode.com/problems/permutations-ii/) · Все уникальные перестановки массива, в котором возможны повторы.

## Идея

`used[i]` не даёт взять одну позицию дважды в одном пути. Локальный `set` не даёт выбрать одно и то же **значение** дважды на текущей глубине. После ветви оба изменения состояния откатываются.

## Решение пользователя

```java
import java.util.ArrayList;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

class Solution {
    public List<List<Integer>> permuteUnique(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        List<Integer> current = new ArrayList<>();
        boolean[] used = new boolean[nums.length];
        backtrack(result, nums, current, used);
        return result;
    }

    private void backtrack(List<List<Integer>> result, int[] nums,
                           List<Integer> current, boolean[] used) {
        if (current.size() == nums.length) {
            result.add(new ArrayList<>(current));
            return;
        }
        Set<Integer> set = new HashSet<>();
        for (int i = 0; i < nums.length; i++) {
            if (used[i] || set.contains(nums[i])) continue;
            set.add(nums[i]);
            used[i] = true;
            current.add(nums[i]);
            backtrack(result, nums, current, used);
            current.remove(current.size() - 1);
            used[i] = false;
        }
    }
}
```

Для `[1,1,2]` остаются `[1,1,2]`, `[1,2,1]`, `[2,1,1]`. Набор значений должен создаваться в каждом вызове заново: глобальный набор ошибочно запретил бы брать `1` на разных позициях результата.

Пусть `P` — число различных перестановок. Сканирование всех `n` позиций на каждом состоянии и копирование готовых вариантов дают верхнюю оценку `O(n² · P)`; без повторов это `O(n · n!)`. Путь, `used` и стек занимают `O(n)`; локальные наборы вдоль одного пути — до `O(n²)` элементов. Результат занимает `O(n · P)`.

[К списку задач](README.md)
