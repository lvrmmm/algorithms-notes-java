# 138. Copy List with Random Pointer

[Условие](https://leetcode.com/problems/copy-list-with-random-pointer/) · `random` может указывать на любой узел или `null`.

```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public Node copyRandomList(Node head) {
        Map<Node, Node> map = new HashMap<>();
        Node current = head;
        while (current != null) {
            map.put(current, new Node(current.val));
            current = current.next;
        }
        current = head;
        while (current != null) {
            Node copy = map.get(current);
            copy.next = map.get(current.next);
            copy.random = map.get(current.random);
            current = current.next;
        }
        return map.get(head);
    }
}
```

Первый проход создаёт копию каждого исходного узла. Второй восстанавливает обе ссылки через отображение «старый узел → новый узел». `map.get(null)` возвращает `null`, поэтому отдельно проверять пустые ссылки не нужно. В своей первой версии ты собрала `next` уже в первом проходе и повторила это во втором — корректно, но избыточно. Время O(n), память O(n).

[К задачам](README.md)
