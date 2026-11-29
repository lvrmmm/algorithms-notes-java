# 2073. Time Needed to Buy Tickets

[Условие](https://leetcode.com/problems/time-needed-to-buy-tickets/) · Время до покупки последнего билета человеком `k`.

## Прямой подсчёт

```java
class Solution {
    public int timeRequiredToBuy(int[] tickets, int k) {
        int time = 0;
        int target = tickets[k];
        for (int i = 0; i < tickets.length; i++) {
            time += Math.min(tickets[i], i <= k ? target : target - 1);
        }
        return time;
    }
}
```

Люди до `k` включительно успевают купить не более `target` билетов; после `k` — не более `target-1`, потому что процесс заканчивается на ходе `k`. Время O(n), память O(1).

Мы также разобрали две симуляции: круговой индекс по массиву и `Queue<Integer> queue = new ArrayDeque<>()` с повторным добавлением индекса, если билеты ещё нужны. Они полезны для понимания FIFO, но выполняют по одному действию на каждый купленный билет: O(суммы обработанных билетов) времени и O(n) памяти для явной очереди. Обе симуляции меняют массив `tickets`; прямой подсчёт его не меняет.

## Симуляция через очередь

```java
import java.util.ArrayDeque;
import java.util.Queue;

class QueueSolution {
    public int timeRequiredToBuy(int[] tickets, int k) {
        Queue<Integer> queue = new ArrayDeque<>();
        for (int i = 0; i < tickets.length; i++) queue.offer(i);
        int time = 0;
        while (tickets[k] > 0) {
            int index = queue.poll();
            tickets[index]--;
            time++;
            if (tickets[index] > 0) queue.offer(index);
        }
        return time;
    }
}
```

Для LeetCode переименуй `QueueSolution` в `Solution` и отправляй альтернативу отдельно.

[К задачам](README.md)
