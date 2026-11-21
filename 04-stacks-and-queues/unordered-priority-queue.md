# Приоритетное исключение: неупорядоченный массив

При добавлении порядок не поддерживается. При просмотре/извлечении максимум ищется линейно. После поиска удаление выполняется без сдвигов.

## Реализация на Java

```java
import java.util.NoSuchElementException;

public class UnorderedArrayPriorityQueue {
    private final int[] values;
    private int nElements;
    public UnorderedArrayPriorityQueue(int capacity) {
        if (capacity <= 0) throw new IllegalArgumentException();
        values = new int[capacity];
    }
    public boolean isEmpty() { return nElements == 0; }
    public boolean isFull() { return nElements == values.length; }
    public int size() { return nElements; }
    public boolean insert(int value) {
        if (isFull()) return false;
        values[nElements++] = value;
        return true;
    }
    private int findMaxIndex() {
        int maxIndex = 0;
        for (int i = 1; i < nElements; i++) {
            if (values[i] > values[maxIndex]) maxIndex = i;
        }
        return maxIndex;
    }
    public int peekMax() {
        if (isEmpty()) throw new NoSuchElementException();
        return values[findMaxIndex()];
    }
    public int removeMax() {
        if (isEmpty()) throw new NoSuchElementException();
        int maxIndex = findMaxIndex();
        int value = values[maxIndex];
        values[maxIndex] = values[nElements - 1];
        nElements--;
        return value;
    }
}
```


## Идея удаления

Максимум заменяется последним действующим элементом, размер уменьшается. Порядок остальных элементов не важен, поэтому дыры и сдвиги не нужны. В исходном решении использовался эквивалентный обмен максимума с последним элементом и `return values[--nElements]`. Здесь сохранённый максимум возвращается прямо; поиск вынесен в общий private-метод.

Пример: `[20,50,10,30]` → вернуть 50, занятая часть `[20,30,10]`.

## Инварианты

Занятый префикс `[0,nElements)` содержит все действующие значения. При поиске `maxIndex` указывает на максимум уже просмотренной части. Начальный кандидат — реальный элемент с индексом 0, а не число 0; это важно для отрицательных данных и Integer.MIN_VALUE.

## Ошибка из практики

В конструкторе было `IllegalStateException`; контракт требует `IllegalArgumentException`, потому что недопустим переданный аргумент. Логика поиска и удаления была корректной. Переменная max хранила индекс, поэтому maxIndex точнее описывает её смысл.

## Сложность

Добавление O(1), просмотр/извлечение максимума O(n); после поиска само удаление O(1). Память O(capacity). Если вставок много, а извлечений мало, такой вариант может быть выгоднее упорядоченного массива.


[К обзору главы](README.md)
