# QA Portfolio: Manual + API/SQL Testing

**Junior QA Engineer Portfolio Project**

Тестирование двух открытых стендов:
- **Web UI**: [SauceDemo](https://www.saucedemo.com/)
- **REST API**: [FakeStoreAPI](https://fakestoreapi.com/)

---

## Описание проекта

Проект демонстрирует полный цикл ручного тестирования веб-приложения и REST API:
- Smoke / Critical Path тестирование
- Детальные тест-кейсы (позитивные, негативные, граничные значения)
- Баг-репорты по стандарту Jira
- API-тестирование с Postman + автопроверки статус-кодов
- SQL-проверки (с JOIN) для валидации данных

Цель — показать навыки Junior QA: умение проектировать тесты, находить и документировать дефекты, работать с API и базами данных.

---

## Стек инструментов

| Инструмент       | Назначение                          |
|------------------|-------------------------------------|
| Chrome DevTools  | Инспекция UI, Network, Console      |
| Postman          | REST API тестирование + автотесты   |
| PostgreSQL       | SQL-запросы, проверка данных (JOIN) |
| Git + GitHub     | Версионирование артефактов          |
| Google Sheets / Excel | Чек-листы и тест-кейсы         |

---

## Применённые техники тест-дизайна

- **Эквивалентное разделение (Equivalence Partitioning)**  
  Группировка входных данных (валидные/невалидные логины, корректные/некорректные ID товаров).

- **Граничные значения (Boundary Value Analysis)**  
  Проверка минимальных/максимальных значений (пустая корзина, 1 товар, длина полей формы, несуществующие ID API).

- **Позитивное / Негативное тестирование**

- **Critical Path** — полный пользовательский сценарий: Login → Add to Cart → Checkout → Complete

---

## Структура репозитория

```text
qa-junior-portfolio/
├── README.md
├── checklist/
│   └── smoke-critical-path.csv
├── test-cases/
│   └── detailed-test-cases.md
├── bug-reports/
│   └── bugs.md
├── postman/
│   └── FakeStoreAPI_Collection.json
└── resume/
    └── experience-block.txt
```



---

## Найденные дефекты (кратко)

- Оформление заказа с пустой корзиной (Critical)
- Некорректные изображения товаров у `problem_user`
- Невозможность удалить товар из корзины у `problem_user`
- API возвращает 200 вместо 404 на несуществующий ID

---

**Автор**: Junior QA Engineer  
**Дата**: Декабрь 2026
