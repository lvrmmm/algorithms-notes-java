# 77. Combinations

[Условие](https://leetcode.com/problems/combinations/) · Все сочетания из `k` чисел диапазона `1..n`.

## Идея

Новый кандидат берётся только после последнего выбранного. Поэтому `[1,2]` строится, а `[2,1]` — нет. Как только длина текущего набора равна `k`, его копия добавляется в ответ.

## Решение пользователя

```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public List<List<Integer>> combine(int n, int k) {
        List<List<Integer>> result = new ArrayList<>();
        List<Integer> current = new ArrayList<>();
        backtrack(result, n, k, current, 1);
        return result;
    }

    private void backtrack(List<List<Integer>> result, int n, int k,
                           List<Integer> current, int index) {
        if (current.size() == k) {
            result.add(new ArrayList<>(current));
            return;
        }
        for (int i = index; i <= n; i++) {
            current.add(i);
            backtrack(result, n, k, current, i + 1);
            current.remove(current.size() - 1);
        }
    }
}
```

Для `n=4, k=2` ответ содержит шесть пар. Каждый путь строго возрастает, а каждое сочетание имеет ровно один такой путь, поэтому пропусков и дублей нет. Время `O(k · C(n,k))` на запись ответов плюс обход промежуточных состояний; оценка `O(n · C(n,k))` покрывает и этот обход. Память пути и стека `O(k)`, память ответа `O(k · C(n,k))`.

Необязательное ускорение: прекратить цикл, когда оставшихся чисел уже меньше, чем нужно для набора `k` элементов.

[К списку задач](README.md)
