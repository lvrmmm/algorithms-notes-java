# 22. Generate Parentheses

[Условие](https://leetcode.com/problems/generate-parentheses/) · Построить все правильные последовательности из `n` пар скобок.

## Идея

Открывающую скобку можно добавить, пока их меньше `n`; закрывающую — только если она закроет уже открытую. Поэтому неверный префикс никогда не строится. Один `StringBuilder` используется для всех ветвей, а после каждой ветви последний символ удаляется.

## Решение пользователя

```java
import java.util.ArrayList;
import java.util.List;

class Solution {
    public List<String> generateParenthesis(int n) {
        List<String> result = new ArrayList<>();
        StringBuilder current = new StringBuilder();
        backtrack(result, n, current, 0, 0);
        return result;
    }

    private void backtrack(List<String> result, int n, StringBuilder current,
                           int open, int close) {
        if (current.length() == n * 2) {
            result.add(current.toString());
            return;
        }
        if (open < n) {
            current.append('(');
            backtrack(result, n, current, open + 1, close);
            current.deleteCharAt(current.length() - 1);
        }
        if (close < open) {
            current.append(')');
            backtrack(result, n, current, open, close + 1);
            current.deleteCharAt(current.length() - 1);
        }
    }
}
```

Всегда выполняется `0 <= close <= open <= n`; длина равна `open + close`. При длине `2n` обе величины равны `n`, значит запись правильна. Для `n=3` получается пять строк.

Если `C_n` — число правильных последовательностей, время на построение и запись ответов `O(n · C_n)`, выход занимает столько же; рабочее состояние и стек `O(n)`. Здесь `n` по условию положительно.

[К списку задач](README.md)
