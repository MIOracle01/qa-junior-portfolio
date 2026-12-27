# Детальные тест-кейсы

## TC-01: Успешное оформление заказа (позитивный)

**Приоритет**: Critical  
**Тип**: Positive / Critical Path  
**Техника**: Happy Path  

**Предусловия**:  
- Браузер Chrome  
- Пользователь `standard_user` / `secret_sauce`  

**Шаги**:  
1. Открыть https://www.saucedemo.com/  
2. Ввести `standard_user` и `secret_sauce`, нажать Login  
3. Нажать Add to cart у «Sauce Labs Backpack»  
4. Кликнуть на иконку корзины  
5. Нажать Checkout  
6. Заполнить: First Name = Ivan, Last Name = Petrov, Zip = 123456  
7. Нажать Continue  
8. Нажать Finish  

**Ожидаемый результат**:  
Страница «Checkout: Complete!» с текстом «Thank you for your order!»

---

## TC-02: Оформление заказа с пустой корзиной (негативный)

**Приоритет**: Critical  
**Тип**: Negative  

**Предусловия**: Авторизован `standard_user`, корзина пустая  

**Шаги**:  
1. Перейти в корзину (иконка)  
2. Нажать Checkout  
3. Заполнить форму (любые валидные данные)  
4. Нажать Continue → Finish  

**Ожидаемый результат**:  
Система блокирует оформление. Сообщение «Cart is empty» или кнопка Checkout неактивна.  

**Фактический результат**: Заказ оформляется с суммой $0.00 (баг).

---

## TC-03: Граничные значения полей формы Checkout

**Приоритет**: High  
**Тип**: Boundary Value Analysis  

**Предусловия**: Товар добавлен в корзину  

**Тестовые данные**:  

| Поле        | Значение          | Ожидание                          |
|-------------|-------------------|-----------------------------------|
| First Name  | (пусто)           | Ошибка "First Name is required"   |
| First Name  | 1 символ ("A")    | Принимается                       |
| First Name  | 50+ символов      | Принимается или ограничение       |
| Zip Code    | 1 цифра           | Принимается                       |
| Zip Code    | 10 цифр           | Принимается                       |
| Zip Code    | буквы ("abc")     | Принимается (нет валидации)       |

**Шаги**: Для каждого значения заполнить только это поле и нажать Continue.

---

## TC-04: REST API — получение товара по ID

**Приоритет**: High  
**Тип**: API / Positive + Negative  

**Шаги**:  
1. GET `https://fakestoreapi.com/products/1`  
2. Проверить статус-код и тело ответа  
3. GET `https://fakestoreapi.com/products/99999`  

**Ожидаемый результат**:  
- ID=1 → 200 + валидный JSON  
- ID=99999 → 404 Not Found  

**Фактический**: Оба возвращают 200 (баг на несуществующем ID).

---

## TC-05: SQL-запрос с JOIN для проверки заказа

**Приоритет**: Medium  
**Тип**: Database  

**Цель**: Проверить, что заказ корректно связан с пользователем и товарами.

```sql
SELECT 
    o.id AS order_id,
    u.username,
    u.email,
    p.title AS product_name,
    oi.quantity,
    o.total_amount
FROM orders o
JOIN users u ON o.user_id = u.id
JOIN order_items oi ON o.id = oi.order_id
JOIN products p ON oi.product_id = p.id
WHERE o.id = 123;
