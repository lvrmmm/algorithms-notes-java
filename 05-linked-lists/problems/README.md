# Задачи главы 5

Здесь собраны задачи, которые мы разбирали вместе. Код в файлах — исправленный вариант обсуждавшегося решения; история ошибок вынесена в [каталог](../mistakes.md). Это не утверждение о статусе отправки на LeetCode. Каждый фрагмент с `class Solution` предназначен для отдельной отправки с определением `ListNode` платформы.

## Базовые операции и обход

| Задача | Приём |
|---|---|
| [707. Design Linked List](0707-design-linked-list.md) | индексы, вставка и удаление |
| [206. Reverse Linked List](0206-reverse-linked-list.md) | три ссылки |
| [203. Remove Linked List Elements](0203-remove-linked-list-elements.md) | фиктивная голова |
| [1290. Convert Binary Number in a Linked List to Integer](1290-convert-binary-number-in-a-linked-list-to-integer.md) | накопление числа |
| [876. Middle of the Linked List](0876-middle-of-the-linked-list.md) | быстрый и медленный указатели |
| [141. Linked List Cycle](0141-linked-list-cycle.md) | встреча указателей |
| [19. Remove Nth Node From End of List](0019-remove-nth-node-from-end.md) | зазор между указателями |
| [160. Intersection of Two Linked Lists](0160-intersection-of-two-linked-lists.md) | выравнивание длин |

## Изменение связей и сборка списков

| Задача | Приём |
|---|---|
| [21. Merge Two Sorted Lists](0021-merge-two-sorted-lists.md) | слияние отсортированных цепочек |
| [83. Remove Duplicates from Sorted List](0083-remove-duplicates-from-sorted-list.md) | удаление соседних повторов |
| [82. Remove Duplicates from Sorted List II](0082-remove-duplicates-from-sorted-list-ii.md) | удаление целой группы |
| [2. Add Two Numbers](0002-add-two-numbers.md) | перенос между разрядами |
| [24. Swap Nodes in Pairs](0024-swap-nodes-in-pairs.md) | перестановка пар |
| [92. Reverse Linked List II](0092-reverse-linked-list-ii.md) | разворот участка |
| [143. Reorder List](0143-reorder-list.md) | середина, разворот, чередование |
| [25. Reverse Nodes in k-Group](0025-reverse-nodes-in-k-group.md) | полные группы |

## Циклы, копирование и структуры

| Задача | Приём |
|---|---|
| [142. Linked List Cycle II](0142-linked-list-cycle-ii.md) | вход в цикл |
| [234. Palindrome Linked List](0234-palindrome-linked-list.md) | сравнение половин |
| [138. Copy List with Random Pointer](0138-copy-list-with-random-pointer.md) | отображение старых узлов в новые |
| [146. LRU Cache](0146-lru-cache.md) | хеш-таблица + двусвязная цепочка |
| [1472. Design Browser History](1472-design-browser-history.md) | курсор между прошлым и будущим |
| [2073. Time Needed to Buy Tickets](2073-time-needed-to-buy-tickets.md) | очередь и прямой подсчёт |

## После разбора

Повтори без подсказки случаи «пустой список», «один узел», «операция на голове или хвосте», «несколько одинаковых подряд» и «перенос/остаток после последней итерации». Для дополнительного закрепления: 61 Rotate List и 237 Delete Node in a Linked List. Они упоминались как возможная практика, но собственного решения этих задач в нашем разборе пока нет.

[К обзору главы](../README.md)
