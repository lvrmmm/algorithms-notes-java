# 146. LRU Cache

[Условие](https://leetcode.com/problems/lru-cache/) · Последний использованный ключ помещается у хвоста.

```java
import java.util.HashMap;
import java.util.Map;

class LRUCache {
    private final Map<Integer, Node> map = new HashMap<>();
    private final Node head = new Node(-1, -1);
    private final Node tail = new Node(-1, -1);
    private final int capacity;

    private static class Node {
        int key, value;
        Node prev, next;
        Node(int key, int value) { this.key = key; this.value = value; }
    }

    public LRUCache(int capacity) {
        this.capacity = capacity;
        head.next = tail;
        tail.prev = head;
    }

    public int get(int key) {
        Node node = map.get(key);
        if (node == null) return -1;
        remove(node);
        addBeforeTail(node);
        return node.value;
    }

    public void put(int key, int value) {
        Node node = map.get(key);
        if (node != null) {
            node.value = value;
            remove(node);
            addBeforeTail(node);
            return;
        }
        if (map.size() == capacity) {
            Node oldest = head.next;
            remove(oldest);
            map.remove(oldest.key);
        }
        node = new Node(key, value);
        map.put(key, node);
        addBeforeTail(node);
    }

    private void remove(Node node) {
        node.prev.next = node.next;
        node.next.prev = node.prev;
    }

    private void addBeforeTail(Node node) {
        Node last = tail.prev;
        last.next = node;
        node.prev = last;
        node.next = tail;
        tail.prev = node;
    }
}
```

Это твоя схема с двумя фиктивными концами; здесь `map.size()` заменяет отдельное поле `size`. При `get` и обновлении `put` узел становится последним использованным. При переполнении удаляется `head.next`. Ограничение задачи: `capacity >= 1`. Среднее время `get`/`put` — O(1), память O(capacity).

[К задачам](README.md)
