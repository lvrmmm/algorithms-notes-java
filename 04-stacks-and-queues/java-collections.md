# Коллекции Java для стека, очереди и дека

## Интерфейс и реализация

`Deque<Integer>` описывает двустороннюю очередь, `ArrayDeque<Integer>` реализует её расширяемым массивом. Для LIFO используем push/pop/peek, для FIFO — offer/poll/peek. Стандартная документация рекомендует Deque вместо устаревшего Stack: [Deque](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Deque.html).

| Роль | Добавление | Удаление | Просмотр |
|---|---|---|---|
| Стек на начале дека | push = addFirst | pop = removeFirst | peek = peekFirst |
| FIFO | offer = offerLast | poll = pollFirst | peek = peekFirst |
| Дек, начало | offerFirst / addFirst | pollFirst / removeFirst | peekFirst / getFirst |
| Дек, конец | offerLast / addLast | pollLast / removeLast | peekLast / getLast |

`poll`/`peek` возвращают null на пустой коллекции. `pop`/`removeFirst`/`getFirst` выбрасывают исключение. При автоматической распаковке null в int/char возникнет NullPointerException. Условия задач 155, 225 и 232 гарантируют непустоту перед соответствующими вызовами; вне задач контракт нужно определить явно.

## Порядок элементов

После push(1),push(2),push(3) вершина — 3; начало дека тоже 3. Извлечение pop даёт 3,2,1, а removeLast — 1,2,3. Поэтому для восстановления строки в 71 и 402 читали с конца дека. В 1047 использовалось извлечение pop с последующим reverse.

## Важные особенности

- ArrayDeque не допускает null. Это проявилось в ошибке первого push(Integer.MAX_VALUE) задачи 155.
- ArrayDeque расширяется: добавление на концах амортизированно O(1), отдельное расширение может быть линейным. Удаление/просмотр концов O(1); поиск contains и удаление по значению требуют линейного времени. [Документация ArrayDeque](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html).
- `new ArrayDeque<>(k)` задаёт начальную ёмкость, а не ограничение числа элементов. Для 622/641 нужен собственный массив.
- `Integer` и `Character` — объекты. `==` между двумя оболочками сравнивает ссылки. Кеш небольших значений может скрывать ошибку. Сравнивайте через equals либо распаковывайте в примитивы. `stack.peek() == popped[p]` безопасно сравнивает значения, потому что popped[p] имеет тип int.
- Учебный класс ArrayDeque не должен подменять java.util.ArrayDeque. При совпадении имён используйте полное имя библиотечного класса или разные пакеты.
- `StringBuilder.append` дописывает текст, а insert(0,...) сдвигает накопленное содержимое. Многократные вставки в начало могут дать квадратичное время.
- `toCharArray()` создаёт отдельный массив O(n); цикл с charAt() избегает этой копии.

## Библиотечная приоритетная очередь

```java
import java.util.PriorityQueue;
import java.util.Collections;

class PriorityQueueExample {
    public static void main(String[] args) {
        PriorityQueue<Integer> maxQueue = new PriorityQueue<>(Collections.reverseOrder());
        maxQueue.offer(4);
        maxQueue.offer(10);
        maxQueue.offer(7);
        System.out.println(maxQueue.peek()); // 10, без удаления
        System.out.println(maxQueue.poll()); // 10
        System.out.println(maxQueue.poll()); // 7
        System.out.println(maxQueue.poll()); // 4
    }
}
```

Без компаратора Integer-очередь выдаёт минимум. Не следует писать компаратор как b-a для произвольных int: вычитание может переполниться; reverseOrder или Integer.compare безопаснее.

PriorityQueue основана на куче, не на полностью отсортированном массиве. offer/poll имеют логарифмическую стоимость работы кучи, peek — O(1); расширение внутреннего массива может добавить стоимость копирования. Обход итератором не гарантирует сортированный порядок. Равные приоритеты не гарантируют FIFO. [Документация PriorityQueue](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/PriorityQueue.html).

[К обзору главы](README.md)
