# 2. Add Two Numbers

[Условие](https://leetcode.com/problems/add-two-numbers/) · Сложение цифр в обратном порядке.

```java
class Solution {
    public ListNode addTwoNumbers(ListNode l1, ListNode l2) {
        ListNode dummy = new ListNode(0);
        ListNode current = dummy;
        int carry = 0;
        while (l1 != null || l2 != null || carry > 0) {
            int sum = carry;
            if (l1 != null) {
                sum += l1.val;
                l1 = l1.next;
            }
            if (l2 != null) {
                sum += l2.val;
                l2 = l2.next;
            }
            current.next = new ListNode(sum % 10);
            current = current.next;
            carry = sum / 10;
        }
        return dummy.next;
    }
}
```

На каждом шаге `carry` — перенос из предыдущего разряда. Условие с `||` нужно для списков разной длины и заключительного переноса. Мы исправили сначала самоссылку `dummy.next = dummy`, затем условие второго цикла; общий цикл убрал дублирование. Проверка: `[9]+[9] -> [8,1]`. Время O(max(m,n)), память O(max(m,n)) на результат.

[К задачам](README.md)
