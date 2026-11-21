# Задачи главы 4

28 задач в порядке учебного маршрута. У каждой — условие своими словами, пример, исправленный Java-код, инвариант, сложность, пограничные случаи и замечания из практики. Для 844 и 1700 сохранены оба разобранных способа; для 394 — обе обсуждавшиеся схемы стеков.

Статус относится к учебному разбору, а не к автоматически проверенной истории отправок LeetCode. 1438 разобрана с предоставленным рабочим решением; дополнительные варианты 225 с одной очередью и 227 без стека обсуждались как идеи.

## Базовое применение стека

| Задача | Уровень | Приём |
|---|---|---|
| [20. Valid Parentheses](0020-valid-parentheses.md) | Easy | стек, вложенность |
| [682. Baseball Game](0682-baseball-game.md) | Easy | стек, моделирование |
| [1047. Remove All Adjacent Duplicates In String](1047-remove-all-adjacent-duplicates-in-string.md) | Easy | стек, строка |
| [844. Backspace String Compare](0844-backspace-string-compare.md) | Easy | стек, два указателя |
| [71. Simplify Path](0071-simplify-path.md) | Medium | стек, дек, строка |

## Проектирование структур

| Задача | Уровень | Приём |
|---|---|---|
| [622. Design Circular Queue](0622-design-circular-queue.md) | Medium | кольцевая очередь, массив |
| [641. Design Circular Deque](0641-design-circular-deque.md) | Medium | кольцевой дек, массив |
| [232. Implement Queue using Stacks](0232-implement-queue-using-stacks.md) | Easy | два стека, амортизация |
| [225. Implement Stack using Queues](0225-implement-stack-using-queues.md) | Easy | две очереди, моделирование LIFO |
| [155. Min Stack](0155-min-stack.md) | Medium | стек минимумов |

## Выражения и моделирование

| Задача | Уровень | Приём |
|---|---|---|
| [150. Evaluate Reverse Polish Notation](0150-evaluate-reverse-polish-notation.md) | Medium | стек, постфиксная запись |
| [394. Decode String](0394-decode-string.md) | Medium | стек состояний, вложенность |
| [227. Basic Calculator II](0227-basic-calculator-ii.md) | Medium | стек слагаемых, приоритет операций |
| [735. Asteroid Collision](0735-asteroid-collision.md) | Medium | стек, цепные столкновения |
| [946. Validate Stack Sequences](0946-validate-stack-sequences.md) | Medium | стек, жадное моделирование |

## Очередь и приоритетная очередь

| Задача | Уровень | Приём |
|---|---|---|
| [933. Number of Recent Calls](0933-number-of-recent-calls.md) | Easy | очередь, временное окно |
| [1700. Number of Students Unable to Eat Lunch](1700-number-of-students-unable-to-eat-lunch.md) | Easy | очередь, счётчики |
| [950. Reveal Cards In Increasing Order](0950-reveal-cards-in-increasing-order.md) | Medium | очередь индексов, сортировка |
| [1046. Last Stone Weight](1046-last-stone-weight.md) | Easy | приоритетная очередь, моделирование |

## Монотонные структуры

| Задача | Уровень | Приём |
|---|---|---|
| [496. Next Greater Element I](0496-next-greater-element-i.md) | Easy | монотонный стек, HashMap |
| [739. Daily Temperatures](0739-daily-temperatures.md) | Medium | монотонный стек индексов |
| [503. Next Greater Element II](0503-next-greater-element-ii.md) | Medium | монотонный стек, циклический массив |
| [901. Online Stock Span](0901-online-stock-span.md) | Medium | монотонный стек пар, поток данных |
| [239. Sliding Window Maximum](0239-sliding-window-maximum.md) | Hard | монотонный дек, фиксированное окно |
| [84. Largest Rectangle in Histogram](0084-largest-rectangle-in-histogram.md) | Hard | монотонный стек, границы прямоугольника |

## Дополнительное углубление

| Задача | Уровень | Приём |
|---|---|---|
| [402. Remove K Digits](0402-remove-k-digits.md) | Medium | монотонный стек, жадный выбор |
| [1438. Longest Continuous Subarray With Absolute Diff Less Than or Equal to Limit](1438-longest-continuous-subarray-with-absolute-diff-less-than-or-equal-to-limit.md) | Medium | два монотонных дека, переменное окно |
| [224. Basic Calculator](0224-basic-calculator.md) | Hard | стек контекстов, скобки, знаки |

## Общие пояснения

- [Контракты коллекций и направления операций](../java-collections.md)
- [Нотации и вычисление выражений](../expressions.md)
- [Монотонные структуры](../monotonic-structures.md)
- [Скользящее окно](../sliding-window.md)
- [Почему вложенные циклы могут работать за O(n)](../amortized-analysis.md)
- [Ошибки из практики](../mistakes.md)

[К обзору главы](../README.md)
