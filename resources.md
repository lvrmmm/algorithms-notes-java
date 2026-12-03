# Дополнительные материалы

## Простые сортировки

### Princeton Algorithms — Elementary Sorts

https://algs4.cs.princeton.edu/21elementary/

Раздел содержит объяснения сортировки выбором и вставками, реализации на Java, анализ числа сравнений и обменов, а также упражнения.

Полезный порядок работы:

1. реализовать алгоритм самостоятельно;
2. пошагово проверить его на небольшом массиве;
3. сравнить реализацию с материалом Princeton;
4. объяснить лучший и худший случаи;
5. повторить реализацию без подсказки.

### VisuAlgo — Sorting

https://visualgo.net/en/sorting

Интерактивная визуализация пузырьковой сортировки, выбора и вставок. Перед следующим шагом анимации полезно самостоятельно предсказывать сравнение и изменение массива.

## Анализ сложности

### Princeton Algorithms — Analysis of Algorithms

https://algs4.cs.princeton.edu/14analysis/

Материал связывает структуру циклов, количество операций и порядок роста времени выполнения.

## Бинарный поиск

### CP-Algorithms — Binary Search

https://cp-algorithms.com/num_methods/binary_search.html

Подробный материал об инвариантах, вариантах границ, поиске первой подходящей позиции и бинарном поиске по монотонному условию. Примеры написаны на C++, но идеи напрямую переносятся на Java.

## Java

### Документация `java.util.Arrays`

https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Arrays.html

Полезно изучить `copyOf`, `equals`, `sort` и `binarySearch`, а также сравнивать собственные реализации с библиотечным результатом.

## Как сочетать теорию и задачи

1. Кратко повторить материал главы.
2. Попробовать решить задачу самостоятельно.
3. Зафиксировать первую идею и её сложность.
4. При затруднении изучить конкретный недостающий приём.
5. После решения сформулировать инвариант и оценить сложность.
6. Повторить задачу через несколько дней без просмотра решения.

## Глава 4. Стеки и очереди

- [Princeton — Stacks and Queues](https://introcs.cs.princeton.edu/java/43stack/) — операции, примеры Java и применение.
- [Princeton — Priority Queues](https://algs4.cs.princeton.edu/24pq/) — для нашей главы раздел Elementary implementations: упорядоченный и неупорядоченный массивы; кучи — следующий отдельный этап.
- [VisuAlgo — Stack, Queue, Deque](https://visualgo.net/en/list) — визуальное выполнение операций; представления на связных структурах не заменяют практику кольцевых индексов.
- [Runestone — Infix, Prefix and Postfix](https://runestone.academy/ns/books/published/pythonds/BasicDS/InfixPrefixandPostfixExpressions.html) — преобразования выражений; примеры на Python, идеи применимы к Java.
- [Java Deque](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/Deque.html), [ArrayDeque](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/ArrayDeque.html), [PriorityQueue](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/util/PriorityQueue.html) — контракты и свойства библиотечных реализаций.
- [StringBuilder.repeat, Java 21](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/StringBuilder.html#repeat(java.lang.CharSequence,int)) — метод, использованный в альтернативном решении 394; основной вариант использует append.
- [Учебный материал ЮУрГУ](https://lib.susu.ru/ftd?base=SUSU_METHOD&dtype=F&etype=.pdf&key=000304283) — терминология приоритетного включения и исключения.

[Итоговый конспект главы 4](04-stacks-and-queues/README.md) · [Задачи со ссылками на оригинальные условия](04-stacks-and-queues/problems/README.md).

## Глава 6. Рекурсия

- [Pearson — оглавление книги Лафоре](https://www.pearson.com/en-us/subject-catalog/p/Lafore-Data-Structures-and-Algorithms-in-Java-2nd-Edition/P200000000389/9780134847993) и [подробное оглавление](https://openlibrary.org/books/OL3573553M/Data_structures_algorithms_in_Java) — порядок тем шестой главы.
- [Princeton — Recursion](https://introcs.cs.princeton.edu/java/23recursion/) — примеры рекурсивных методов на Java, включая Ханойские башни.
- [Princeton — Mergesort](https://algs4.cs.princeton.edu/22mergesort/) и [Merge.java](https://algs4.cs.princeton.edu/22mergesort/Merge.java.html) — слияние, анализ сложности, устойчивость и Java-код.
- [VisuAlgo — Sorting](https://visualgo.net/en/sorting) — пошаговая визуализация деления и слияния.
- [Oracle — StackOverflowError](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/lang/StackOverflowError.html) — справка об ошибке при слишком глубокой рекурсии.

[Теория и задачи главы 6](06-recursion/README.md).

## Глава 7. Нетривиальные сортировки

- [Princeton — Elementary Sorts](https://algs4.cs.princeton.edu/21elementary/) и [Shell.java](https://algs4.cs.princeton.edu/code/edu/princeton/cs/algs4/Shell.java.html) — h-отсортированность, промежутки Кнута, реализация на Java и анализ сортировки Шелла.
- [Princeton — Quicksort](https://algs4.cs.princeton.edu/23quicksort/) и [Quick.java](https://algs4.cs.princeton.edu/code/edu/princeton/cs/algs4/Quick.java.html) — инвариант разбиения, быстрые сортировка и выбор, трёхсторонний вариант для повторов. В библиотечном коде опора перемешивается; в личной реализации главы используется первый элемент без перемешивания.
- [VisuAlgo — Sorting](https://visualgo.net/en/sorting) — пошаговая визуализация перестановок и движения границ.

[Теория и задачи главы 7](07-advanced-sorting/README.md).
