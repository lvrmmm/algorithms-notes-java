# 1472. Design Browser History

[Условие](https://leetcode.com/problems/design-browser-history/) · Курсор в двусвязной истории.

```java
class BrowserHistory {
    private static class Node {
        String url;
        Node prev, next;
        Node(String url) { this.url = url; }
    }
    private Node current;

    public BrowserHistory(String homepage) {
        current = new Node(homepage);
    }

    public void visit(String url) {
        Node node = new Node(url);
        current.next = node; // старая история вперёд отсоединена
        node.prev = current;
        current = node;
    }

    public String back(int steps) {
        while (steps-- > 0 && current.prev != null) current = current.prev;
        return current.url;
    }

    public String forward(int steps) {
        while (steps-- > 0 && current.next != null) current = current.next;
        return current.url;
    }
}
```

Дважды встречающийся URL — всё равно две разные записи истории: поиск по строке здесь не нужен. `visit` обрезает будущее после текущей страницы. Твоё решение с двумя `ArrayDeque<String>` также корректно: `back` перекладывает страницы из прошлого в будущее, `forward` обратно, а `visit` очищает будущее. Мы также рассмотрели `LinkedList` с `ListIterator`; его курсор требует аккуратного позиционирования. У собственного списка `visit` O(1), `back`/`forward` O(steps), память O(числа сохранённых страниц).

## Вариант с двумя деками

```java
import java.util.ArrayDeque;
import java.util.Deque;

class BrowserHistoryWithStacks {
    private final Deque<String> back = new ArrayDeque<>();
    private final Deque<String> forward = new ArrayDeque<>();
    private String current;

    BrowserHistoryWithStacks(String homepage) { current = homepage; }

    void visit(String url) {
        back.push(current);
        current = url;
        forward.clear();
    }

    String back(int steps) {
        while (steps-- > 0 && !back.isEmpty()) {
            forward.push(current);
            current = back.pop();
        }
        return current;
    }

    String forward(int steps) {
        while (steps-- > 0 && !forward.isEmpty()) {
            back.push(current);
            current = forward.pop();
        }
        return current;
    }
}
```

Для отправки на LeetCode переименуй класс в `BrowserHistory`. Очистка будущего в `visit` занимает O(f), где `f` — число страниц в стеке `forward`; собственный двусвязный список отсоединяет его за O(1).

[К задачам](README.md)
