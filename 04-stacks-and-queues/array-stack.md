# Стек на массиве

Фиксированная ёмкость, порядок LIFO. `nElements` — размер; действующие элементы занимают `[0, nElements)`, вершина находится в `nElements - 1`.

## Реализация на Java

```java
import java.util.NoSuchElementException;

public class ArrayStack {
    private final int[] values;
    private int nElements;

    public ArrayStack(int capacity) {
        if (capacity <= 0) throw new IllegalArgumentException();
        values = new int[capacity];
    }
    public boolean push(int value) {
        if (isFull()) return false;
        values[nElements++] = value;
        return true;
    }
    public int pop() {
        if (isEmpty()) throw new NoSuchElementException();
        return values[--nElements];
    }
    public int peek() {
        if (isEmpty()) throw new NoSuchElementException();
        return values[nElements - 1];
    }
    public int size() { return nElements; }
    public boolean isEmpty() { return nElements == 0; }
    public boolean isFull() { return nElements == values.length; }
}
```


## Порядок изменения индекса

`values[nElements++] = value` сначала записывает в первую свободную ячейку, затем увеличивает размер. `values[--nElements]` сначала уменьшает размер, затем читает прежнюю вершину. `peek` ничего не меняет.

## Инвариант и корректность

`0 <= nElements <= values.length`. Занятые ячейки образуют непрерывный префикс; удаление последней из них реализует LIFO. Проверки до доступа к массиву сохраняют состояние при неудачной операции.

## Ошибки и выводы

Изначально отсутствовала проверка ёмкости: ноль создавал бесполезный стек, отрицательная ёмкость давала другое исключение. Ранее одновременно хранились `top` и `nElements`, связанные равенством `top == nElements - 1`; лишнее поле убрано.

Обнулять `int` после удаления необязательно. Для массива ссылок очистка помогает не удерживать ненужные объекты.

## Пример и границы

`push(10), push(20), peek(), pop(), pop()` возвращают при просмотре/удалении 20, 20, 10. Важны ёмкость 1, переполнение, повторное заполнение, нули, отрицательные числа, одинаковые элементы и исключения на пустом стеке.

## Сложность

Все методы после создания — O(1); память — O(capacity).


[К обзору главы](README.md)
