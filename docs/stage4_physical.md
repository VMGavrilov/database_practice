# Этап 4: Физическое проектирование базы данных «Управление автосервисом»

## 1. Физическая схема БД (PostgreSQL)

**Таблица `clients` — клиенты**

| Колонка | Тип PostgreSQL | Ограничения |
| :--- | :--- | :--- |
| client_id | INTEGER GENERATED ALWAYS AS IDENTITY | PK |
| full_name | VARCHAR(150) | NOT NULL |
| phone | VARCHAR(20) | NOT NULL, UNIQUE |
| email | VARCHAR(100) | UNIQUE |

Индексы:

* `PK (client_id)` — B-tree UNIQUE. Поиск по ключу, ссылочная целостность.
* `UNIQUE (phone)` — B-tree UNIQUE. Проверка уникальности телефона (процесс 1), быстрый поиск клиента по телефону.

**Таблица `cars` — автомобили**

| Колонка | Тип PostgreSQL | Ограничения |
| :--- | :--- | :--- |
| car_id | INTEGER GENERATED ALWAYS AS IDENTITY | PK |
| vin | VARCHAR(17) | NOT NULL, UNIQUE, CHECK (char_length(vin) = 17) |
| plate_number | VARCHAR(15) | NOT NULL, UNIQUE |
| brand | VARCHAR(50) | NOT NULL |
| model | VARCHAR(50) | NOT NULL |
| year | SMALLINT | CHECK (year BETWEEN 1900 AND 2100) |
| client_id | INTEGER | NOT NULL, FK → clients ON UPDATE CASCADE ON DELETE RESTRICT |

Индексы:

* `PK (car_id)` — B-tree UNIQUE.
* `UNIQUE (vin)` — B-tree UNIQUE. Поиск авто по VIN (Б11), высокая частота запросов.
* `UNIQUE (plate_number)` — B-tree UNIQUE. Поиск авто по госномеру (процесс 2).
* `client_id` — B-tree. Поиск всех авто конкретного клиента.

**Таблица `employees` — сотрудники**

| Колонка | Тип PostgreSQL | Ограничения |
| :--- | :--- | :--- |
| employee_id | INTEGER GENERATED ALWAYS AS IDENTITY | PK |
| full_name | VARCHAR(150) | NOT NULL |
| position | VARCHAR(50) | NOT NULL |

Индексы:

* `PK (employee_id)` — B-tree UNIQUE.

**Таблица `services` — справочник услуг**

| Колонка | Тип PostgreSQL | Ограничения |
| :--- | :--- | :--- |
| service_id | INTEGER GENERATED ALWAYS AS IDENTITY | PK |
| name | VARCHAR(150) | NOT NULL |
| base_price | NUMERIC(10, 2) | NOT NULL, CHECK (base_price >= 0) |

Индексы:

* `PK (service_id)` — B-tree UNIQUE. Справочник, дополнительных индексов не требует.

**Таблица `parts` — справочник запчастей**

| Колонка | Тип PostgreSQL | Ограничения |
| :--- | :--- | :--- |
| part_id | INTEGER GENERATED ALWAYS AS IDENTITY | PK |
| name | VARCHAR(150) | NOT NULL |
| article | VARCHAR(50) | NOT NULL |
| price | NUMERIC(10, 2) | NOT NULL, CHECK (price >= 0) |

Индексы:

* `PK (part_id)` — B-tree UNIQUE.

**Таблица `order_statuses` — справочник статусов**

| Колонка | Тип PostgreSQL | Ограничения |
| :--- | :--- | :--- |
| status_id | SMALLINT GENERATED ALWAYS AS IDENTITY | PK |
| name | VARCHAR(30) | NOT NULL, UNIQUE |

Индексы:

* `PK (status_id)` — B-tree UNIQUE. Справочник из 3 строк — Seq Scan дешевле.

**Таблица `orders` — заказ-наряды**

| Колонка | Тип PostgreSQL | Ограничения |
| :--- | :--- | :--- |
| order_id | INTEGER GENERATED ALWAYS AS IDENTITY | PK |
| car_id | INTEGER | NOT NULL, FK → cars ON UPDATE CASCADE ON DELETE RESTRICT |
| employee_id | INTEGER | NOT NULL, FK → employees ON UPDATE CASCADE ON DELETE RESTRICT |
| opened_at | TIMESTAMP WITH TIME ZONE | NOT NULL |
| closed_at | TIMESTAMP WITH TIME ZONE | CHECK (closed_at >= opened_at) |
| issued_at | TIMESTAMP WITH TIME ZONE | CHECK (issued_at >= opened_at) |
| status_id | SMALLINT | NOT NULL, DEFAULT 1, FK → order_statuses ON UPDATE CASCADE ON DELETE RESTRICT |

Индексы:

* `PK (order_id)` — B-tree UNIQUE.
* `car_id` — B-tree. История ремонтов конкретного авто (частый запрос).
* `employee_id` — B-tree. Заказы конкретного мастера.
* `status_id` — B-tree. Экран «Текущие работы» (список заказов со статусом 'в работе').
* Частичный UNIQUE индекс `(car_id) WHERE status_id IN (1, 2)` — B-tree UNIQUE. Реализует бизнес-правило Б8: не более одного активного заказа (в работе/готов) на автомобиль.

**Таблица `order_services` — услуги в заказ-наряде**

| Колонка | Тип PostgreSQL | Ограничения |
| :--- | :--- | :--- |
| order_id | INTEGER | NOT NULL, FK → orders ON UPDATE CASCADE ON DELETE CASCADE |
| service_id | INTEGER | NOT NULL, FK → services ON UPDATE CASCADE ON DELETE RESTRICT |
| qty | SMALLINT | NOT NULL, CHECK (qty > 0) |
| price_at_moment | NUMERIC(10, 2) | NOT NULL, CHECK (price_at_moment >= 0) |

Индексы:

* `PRIMARY KEY (order_id, service_id)` — B-tree UNIQUE. Реализует Б9 (услуга не дублируется), ускоряет выборку услуг конкретного заказа.
* `service_id` — B-tree. Статистика по услугам за период (обратный поиск).

**Таблица `order_parts` — запчасти в заказ-наряде**

| Колонка | Тип PostgreSQL | Ограничения |
| :--- | :--- | :--- |
| order_id | INTEGER | NOT NULL, FK → orders ON UPDATE CASCADE ON DELETE CASCADE |
| part_id | INTEGER | NOT NULL, FK → parts ON UPDATE CASCADE ON DELETE RESTRICT |
| qty | SMALLINT | NOT NULL, CHECK (qty > 0) |
| price_at_moment | NUMERIC(10, 2) | NOT NULL, CHECK (price_at_moment >= 0) |

Индексы:
* `PRIMARY KEY (order_id, part_id)` — B-tree UNIQUE. Реализует Б10 (запчасть не дублируется), ускоряет выборку запчастей конкретного заказа.
* `part_id` — B-tree. Аналитика использования запчастей.

## 2. Обоснование выбора типов данных

* **Идентификаторы (`*_id`)** — `INTEGER GENERATED ALWAYS AS IDENTITY`. Стандарт SQL вместо устаревшего `SERIAL`. INTEGER (4 байта) достаточен для предполагаемых объёмов (тысячи/миллионы строк).
* **Деньги (`base_price`, `price`, `price_at_moment`)** — `NUMERIC(10, 2)`. Точная десятичная арифметика. `FLOAT/REAL` для денег запрещён из-за накопления двоичной погрешности при суммировании.
* **Количество (`qty`)** — `SMALLINT`. Значения в диапазоне 1–100, экономия 2 байта по сравнению с INTEGER.
* **Строки (`full_name`, `name`, `brand`)** — `VARCHAR(n)` с обоснованным пределом. `TEXT` без ограничения не даёт преимуществ в PostgreSQL, но VARCHAR с CHECK-пределом повышает корректность данных.
* **VIN** — `VARCHAR(17)`. Строго фиксированная длина 17 символов. Хранение числом невозможно (содержит латинские буквы).
* **Госномер** — `VARCHAR(15)`. Ведущие нули и буквы, хранение числом потеряло бы форматирование.
* **Телефон** — `VARCHAR(20)`. Знак `+` в начале, пробелы, скобки — число не подходит.
* **Год выпуска (`year`)** — `SMALLINT`. Диапазон 1900–2100 укладывается в 2 байта.
* **Даты/время (`opened_at`, `closed_at`, `issued_at`)** — `TIMESTAMP WITH TIME ZONE`. Моменты операций с привязкой к UTC и конвертацией в таймзону сервера/клиента. `DATE` не подходит — нужна точность до минуты.
* **Статусы (`order_statuses.name`)** — `VARCHAR(30)` + ограничение внешнего ключа. Вместо `ENUM` — проще менять набор статусов без миграции типа.
* **NULL vs 0:** `closed_at` и `issued_at` могут быть NULL (заказ ещё не закрыт/не выдан). `price_at_moment = 0` означает «услуга оказана бесплатно», это допустимое значение, а не неизвестное.

## 3. План индексации

| Индекс | Тип | Цель |
| :--- | :--- | :--- |
| PK всех таблиц | B-tree UNIQUE | Ссылочная целостность + поиск по ключу |
| `clients.phone` UNIQUE | B-tree UNIQUE | Проверка уникальности (процесс 1), поиск клиента по телефону |
| `cars.vin` UNIQUE | B-tree UNIQUE | Поиск авто по VIN (Б11), частый запрос |
| `cars.plate_number` UNIQUE | B-tree UNIQUE | Поиск авто по госномеру (процесс 2) |
| `cars.client_id` | B-tree | Список авто конкретного клиента |
| `orders.car_id` | B-tree | История ремонтов конкретного авто |
| `orders.employee_id` | B-tree | Заказы, оформленные конкретным мастером |
| `orders.status_id` | B-tree | Экран «Текущие работы» (список заказов по статусу) |
| `orders(car_id) WHERE status_id IN (1, 2)` | B-tree UNIQUE частичный | Реализует Б8: один активный заказ на авто. Индекс маленький (только активные строки) |
| `order_services(order_id, service_id)` | B-tree UNIQUE (PK) | Реализует Б9, быстрая выборка услуг заказа |
| `order_services.service_id` | B-tree | Обратный поиск: в каких заказах использовалась услуга (статистика) |
| `order_parts(order_id, part_id)` | B-tree UNIQUE (PK) | Реализует Б10, быстрая выборка запчастей заказа |
| `order_parts.part_id` | B-tree | Обратный поиск: где использовалась запчасть |

## 4. Стратегии хранения

* **Партиционирование:** на текущих объёмах (до 100 тыс. заказов) не применяется. Стратегия предусмотрена: при росте `orders` > ~100 млн строк — range-партиционирование по месяцам `opened_at`. Ключ партиционирования обязан входить в PK/UNIQUE, что потребует добавления `opened_at` в составной PK при переходе к партиционированию.
* **Табличные пространства:** не применяются в учебном проекте. Стратегия: справочники (`services`, `parts`, `order_statuses`) — на быстром SSD (`fastspace`); исторические заказы (`orders`, `order_services`, `order_parts`) — на HDD (`coldspace`).
* **fillfactor:** для `orders` (активные UPDATE статуса) — `fillfactor = 80`. Оставляет место на странице для HOT-обновлений, снижает перестройку индексов при смене статуса.
* **Сжатие:** TOAST сжимает длинные значения автоматически. Для текстовых полей (`full_name`, `name`) длины < 2 КБ, TOAST не срабатывает. Дополнительное сжатие на уровне файловой системы — инфраструктурная опция, в проекте не настраивается.

## 5. Использование особенностей СУБД

**Применено:**

* `GENERATED ALWAYS AS IDENTITY` вместо `SERIAL` — современный стандарт SQL.
* `NUMERIC(10, 2)` для денег — точная арифметика.
* Частичный UNIQUE индекс для Б8 — декларативная реализация бизнес-правила на уровне СУБД.
* `TIMESTAMP WITH TIME ZONE` для моментов операций — корректная работа с таймзонами.

**Сознательно отклонено:**

* **Массивы (TEXT[]):** нарушают 1NF. Списки услуг/запчастей вынесены в отдельные таблицы (`order_services`, `order_parts`).
* **JSONB:** не нужен для ядра схемы. Все атрибуты по ТЗ чётко определены и реляционны.
* **ENUM:** жёстко фиксирует значения, `ALTER TYPE` громоздок. Вместо него — справочник `order_statuses` + FK. Проще менять набор значений.
* **DATERANGE/EXCLUDE:** могли бы реализовать Б8 через диапазоны активности, но частичный UNIQUE проще, нагляднее и быстрее.
* **BRIN-индексы:** оправданы только при партиционировании и миллионах строк. На текущих объёмах — оверинжиниринг.
* **GIN/GiST:** не используются — нет массивов, JSONB или полнотекстового поиска в ТЗ.

## 6. Связь с этапом 3

| Логическое решение (этап 3) | Физическая реализация (этап 4) |
| :--- | :--- |
| абстрактный тип «строка» | VARCHAR(n) с обоснованным пределом |
| «число» | INTEGER (id, год), SMALLINT (кол-во), NUMERIC(10,2) (деньги) |
| «дата/время» | TIMESTAMP WITH TIME ZONE |
| «перечисление» | VARCHAR + FK на справочник `order_statuses` |
| «ссылка» | INTEGER + FK с правилами ON UPDATE / ON DELETE |
| «составной PK» | PRIMARY KEY (order_id, service_id) / (order_id, part_id) |
| «частичный UNIQUE (Б8)» | Частичный UNIQUE-индекс WHERE status_id IN (1, 2) |

### Итог по этапу 4

| № | Раздел | Что включает | Примеры / детали |
| :--- | :--- | :--- | :--- |
| 1 | Таблицы | 9 таблиц, конкретные типы PostgreSQL | VARCHAR, INTEGER, NUMERIC(10,2), TIMESTAMP WITH TIME ZONE, BOOLEAN |
| 2 | Индексы | 14 индексов | 9 PK, 4 UNIQUE, 1 частичный UNIQUE |
| 3 | Частичный индекс | Реализация Б8 | UNIQUE (car_id) WHERE status_id IN (1, 2) |
| 4 | Партиционирование | Не применяется | Порог: > 100 млн строк — range по датам |
| 5 | Хранение | Tablespace, fillfactor | Справочники на SSD, история на HDD; fillfactor 80 для orders |
| 6 | Особенности СУБД | Применено и отклонено | IDENTITY, NUMERIC, частичный индекс; отклонены JSONB, массивы, ENUM |