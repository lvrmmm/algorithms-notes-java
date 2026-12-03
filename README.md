# Структуры данных и алгоритмы на Java

Личный конспект по структурам данных, алгоритмам и подготовке к алгоритмическим собеседованиям.

В конспекте собраны теория, реализации на Java, задачи LeetCode, разбор решений, оценки сложности, пограничные случаи и ошибки, обнаруженные во время практики.

## Содержание

### 1. Массивы и два указателя

- [Теория и основные идеи](01-arrays/README.md)
- [Неупорядоченный массив](01-arrays/simple-array.md)
- [Отсортированный массив](01-arrays/sorted-array.md)
- [Практические задачи](01-arrays/problems/README.md)

### 2. Простые сортировки

- [Обзор](02-elementary-sorting/README.md)
- [Пузырьковая сортировка](02-elementary-sorting/bubble-sort.md)
- [Сортировка выбором](02-elementary-sorting/selection-sort.md)
- [Сортировка вставками](02-elementary-sorting/insertion-sort.md)
- [1051. Height Checker](02-elementary-sorting/problems/1051-height-checker.md)

### 3. Бинарный поиск

- [Основы бинарного поиска](03-binary-search/README.md)
- [Поиск границ](03-binary-search/binary-search-boundaries.md)
- [Практические задачи](03-binary-search/problems/README.md)

### 4. Стеки и очереди

- [Теория и навигация по главе](04-stacks-and-queues/README.md)
- [Стек на массиве](04-stacks-and-queues/array-stack.md)
- [Кольцевая очередь](04-stacks-and-queues/circular-queue.md) и [вариант без счётчика](04-stacks-and-queues/circular-queue-spare-slot.md)
- [Дек на кольцевом массиве](04-stacks-and-queues/circular-deque.md)
- [Приоритетное включение](04-stacks-and-queues/ordered-priority-queue.md) и [приоритетное исключение](04-stacks-and-queues/unordered-priority-queue.md)
- [Нотации выражений](04-stacks-and-queues/expressions.md)
- [Монотонные структуры](04-stacks-and-queues/monotonic-structures.md) и [скользящее окно](04-stacks-and-queues/sliding-window.md)
- [28 практических задач](04-stacks-and-queues/problems/README.md)
- [Ошибки и выводы](04-stacks-and-queues/mistakes.md)

### 5. Связанные списки

- [Теория и маршрут главы](05-linked-lists/README.md)
- [Односвязный список](05-linked-lists/singly-linked-list.md)
- [Список с хвостом, очередь и стек](05-linked-lists/first-last-and-queue.md)
- [Сортированный список и приоритетная очередь](05-linked-lists/sorted-list.md)
- [Двусвязный список и дек](05-linked-lists/doubly-linked-list.md)
- [Итераторы и Java LinkedList](05-linked-lists/iterators-and-java.md)
- [Циклические списки и задача Иосифа Флавия](05-linked-lists/circular-list.md)
- [Задачи LeetCode](05-linked-lists/problems/README.md)
- [Ошибки и выводы](05-linked-lists/mistakes.md)

### 6. Рекурсия

- [Теория и маршрут главы](06-recursion/README.md)
- [Базовый случай и стек вызовов](06-recursion/recursion-basics.md)
- [Анаграммы](06-recursion/anagrams.md), [бинарный поиск](06-recursion/recursive-binary-search.md), [Ханойские башни](06-recursion/hanoi.md)
- [Сортировка слиянием](06-recursion/merge-sort.md) и [явный стек](06-recursion/explicit-stack.md)
- [10 разобранных задач](06-recursion/problems/README.md)

### 7. Нетривиальные сортировки

- [Теория и маршрут главы](07-advanced-sorting/README.md)
- [Сортировка Шелла](07-advanced-sorting/shell-sort.md)
- [Разбиение массива](07-advanced-sorting/partition.md)
- [Быстрая сортировка](07-advanced-sorting/quick-sort.md)
- [Quickselect и задачи на выбор](07-advanced-sorting/quickselect.md)
- [5 разобранных задач](07-advanced-sorting/problems/README.md)
- [Ошибки и выводы](07-advanced-sorting/mistakes.md)

### Дополнительные задачи

- [Максимальная серия одинаковых элементов](additional-problems/max-consecutive-number.md)
- [Увеличение максимальных цифр с переносом](additional-problems/increment-max-digits.md)

## Как устроен разбор задачи

Каждая задача содержит:

1. ссылку на оригинальное условие;
2. краткое описание и пример;
3. идею решения;
4. реализацию на Java;
5. объяснение корректности;
6. оценку времени и памяти;
7. пограничные случаи и личные заметки;
8. альтернативные решения, если они разбирались.

Шаблоны находятся в папке [`templates`](templates/).

## Дополнительные материалы

Подборка источников и способ работы с ними находятся в файле [resources.md](resources.md).
