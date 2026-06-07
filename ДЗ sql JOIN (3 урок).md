```sql
--1. Найти заказчиков (customers) и обслуживающих их заказы сотрудников (employees) таких, где и заказчики и сотрудники из города London, 
--а доставка идёт компанией Speedy Express. Вывести компанию заказчика (company_name) и ФИО сотрудника (конкатенация first_name и last_name через пробел между ними).
select customers.company_name, employees.first_name || ' ' || employees.last_name as name
from orders
join employees using (employee_id)
join customers using (customer_id)
join shippers on orders.ship_via = shippers.shipper_id
where customers.city = 'London' and employees.city = 'London' and shippers.company_name = 'Speedy Express';

--2. Найти активные (см. поле discontinued) продукты (products) из категории (category_name) Beverages и Seafood, 
--которых в продаже менее 20 единиц. Вывести наименование продуктов, кол-во единиц в продаже, имя контакта поставщика 
--и его телефонный номер (product_name, units_in_stock, contact_name, phone).
select product_name, units_in_stock, contact_name, phone, category_name
from products
join categories using(category_id)
join suppliers using(supplier_id)
where category_name in ('Beverages', 'Seafood') and products.units_in_stock < 20 and discontinued = 0
order by units_in_stock;


--3. Найти заказчиков (customers), не сделавших ни одного заказа. Вывести имя заказчика (contact_name) и идентификатор заказа (order_id). 
--Отсортировать по contact_name.
select contact_name, order_id
from customers
left join orders using(customer_id)
where order_id is NULL
order by contact_name;

--4. Переписать предыдущий запрос, использовав симметричный вид джойна (подсказа: речь о LEFT и RIGHT)
select contact_name, order_id
from orders
right join customers using(customer_id)
where order_id is NULL
order by contact_name
```

---

```sql
create db_3

-- 1. Категории
CREATE TABLE categories (
    category_id SERIAL PRIMARY KEY,
    category_name VARCHAR(50) NOT NULL,
    description TEXT
);

-- 2. Поставщики (один поставщик без товаров для LEFT/RIGHT JOIN)
CREATE TABLE suppliers (
    supplier_id SERIAL PRIMARY KEY,
    supplier_name VARCHAR(100) NOT NULL,
    contact_name VARCHAR(100),
    phone VARCHAR(20),
    country VARCHAR(50)
);

-- 3. Продукты
CREATE TABLE products (
    product_id SERIAL PRIMARY KEY,
    product_name VARCHAR(100) NOT NULL,
    supplier_id INT REFERENCES suppliers(supplier_id),
    category_id INT REFERENCES categories(category_id),
    unit_price DECIMAL(10,2) CHECK (unit_price >= 0),
    stock_quantity INT DEFAULT 0,
    is_active BOOLEAN DEFAULT TRUE
);

-- 4. Клиенты (один клиент без заказов)
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    customer_name VARCHAR(100) NOT NULL,
    city VARCHAR(50),
    country VARCHAR(50)
);

-- 5. Сотрудники (связь с самим собой для SELF JOIN)
CREATE TABLE employees (
    employee_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    title VARCHAR(50),
    salary DECIMAL(10,2),
    manager_id INT REFERENCES employees(employee_id)
);

-- 6. Заказы
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INT REFERENCES customers(customer_id),
    employee_id INT REFERENCES employees(employee_id),
    order_date DATE NOT NULL,
    ship_country VARCHAR(50)
);

-- ================== ЗАПОЛНЕНИЕ ==================
INSERT INTO categories (category_id, category_name, description) VALUES
(1, 'Electronics', 'Gadgets and devices'),
(2, 'Groceries', 'Food and beverages'),
(3, 'Clothing', 'Apparel and accessories'),
(4, 'Office', 'Supplies and furniture');

INSERT INTO suppliers (supplier_id, supplier_name, contact_name, phone, country) VALUES
(1, 'Acme Corp', 'John Doe', '+1-555-0101', 'USA'),
(2, 'Global Tech', 'Jane Smith', '+44-20-7946', 'UK'),
(3, 'Euro Foods', 'Pierre Dupont', '+33-1-4567', 'France'),
(4, 'Asia Supplies', 'Wei Zhang', '+86-10-1234', 'China'),
(5, 'Empty Co', 'Alice Brown', '+1-555-9999', 'Canada'); -- ⚠️ Без товаров

INSERT INTO products (product_id, product_name, supplier_id, category_id, unit_price, stock_quantity, is_active) VALUES
(1, 'Laptop Pro', 2, 1, 1200.00, 50, TRUE),
(2, 'Smart Watch', 2, 1, 350.00, 200, TRUE),
(3, 'Organic Coffee', 3, 2, 25.00, 500, TRUE),
(4, 'Green Tea', 3, 2, 15.00, 800, TRUE),
(5, 'Winter Jacket', 4, 3, 150.00, 100, FALSE), -- ⚠️ Неактивный
(6, 'Office Chair', 1, 4, 450.00, 30, TRUE),
(7, 'Desk Lamp', 1, 4, 80.00, 0, TRUE), -- ⚠️ Нет в наличии
(8, 'USB Cable', 5, 1, 10.00, 1000, TRUE),
(9, 'Printer Paper', 5, 4, 40.00, 20, TRUE),
(10, 'Running Shoes', 4, 3, 90.00, 150, TRUE);

INSERT INTO customers (customer_id, customer_name, city, country) VALUES
(1, 'TechStart Inc', 'New York', 'USA'),
(2, 'GreenGrocers Ltd', 'London', 'UK'),
(3, 'Fashion Forward', 'Paris', 'France'),
(4, 'Office Max', 'Berlin', 'Germany'),
(5, 'Quiet Corp', 'Moscow', 'Russia'), -- ⚠️ Без заказов
(6, 'Alpha Solutions', 'Toronto', 'Canada');

INSERT INTO employees (employee_id, first_name, last_name, title, salary, manager_id, country) VALUES
(1, 'Alice', 'Root', 'CEO', 12000.00, NULL, 'USA'), -- ⚠️ Нет менеджера
(2, 'Bob', 'Sales', 'Sales Lead', 8000.00, 1, 'UK'),
(3, 'Carol', 'Rep', 'Sales Rep', 6000.00, 2, 'USA'),
(4, 'David', 'Rep', 'Sales Rep', 6000.00, 2, 'USA'),
(5, 'Eve', 'Tech', 'Tech Lead', 9000.00, 1, 'Canada'),
(6, 'Frank', 'Dev', 'Developer', 7000.00, 5, 'UK'),
(7, 'Grace', 'Dev', 'Developer', 7500.00, 5, 'France');

INSERT INTO orders (order_id, customer_id, employee_id, order_date, ship_country) VALUES
(1, 1, 3, '2024-01-15', 'USA'),
(2, 2, 4, '2024-01-20', 'UK'),
(3, 3, 3, '2024-02-01', 'France'),
(4, 1, 4, '2024-02-10', 'USA'),
(5, 4, 6, '2024-02-15', 'Germany'),
(6, 2, 6, '2024-03-01', 'UK'),
(7, 6, 3, '2024-03-10', 'Canada'),
(8, 4, 4, '2024-03-20', 'Germany');
```

```sql
--1) Выведи всех поставщиков (supplier_name) и количество привязанных к ним товаров. Если товаров нет, должно отображаться 0.
select supplier_name, count(products.supplier_id)
from suppliers
join products using(supplier_id)
group by supplier_name;

--2) Выведи имя сотрудника (first_name || ' ' || last_name), количество заказов, которые он оформил, и среднюю дату заказа 
--(AVG(order_date)::DATE). Сгруппируй по сотруднику.
SELECT e.first_name || ' ' || e.last_name AS name, COUNT(o.order_id) AS count_orders, AVG(o.order_date)::DATE AS avg_order_date
FROM employees e
LEFT JOIN orders o USING(employee_id)
GROUP BY e.employee_id, e.first_name, e.last_name;

-- Перепиши запрос SELECT * FROM customers LEFT JOIN orders ON customers.customer_id = orders.customer_id в эквивалентный вариант, 
--изменив порядок таблиц и применив другой тип соединения.
SELECT * 
FROM orders 
RIGHT JOIN customers ON orders.customer_id = customers.customer_id;

-- Найди сотрудников, которые получают зарплату ниже, чем их непосредственный руководитель. Выведи их имена, свою зарплату 
--и зарплату руководителя.
select empl.first_name || ' ' || empl.last_name as name_emp, manag.first_name || ' ' || manag.last_name as name_man,
empl.salary as selery_emp, manag.salary as selery_man
from employees empl
left join employees manag on manag.employee_id = empl.manager_id
where empl.salary < manag.salary;

-- Выведи все заказы и имена клиентов. Если заказ оформлен гостем (клиента нет в таблице), выведи 'Гость' вместо имени. 
--Отсортируй по дате заказа.
select orders.*, coalesce(customers.customer_name, 'Гость') --как вывести всю таблицу orders и только один столбец имени клиента? Просто перечислить все столбцы orders и один столбец с именем?
from orders
left join customers using(customer_id)
order by order_date DESC;

-- Соедини products, suppliers и categories в один запрос, используя синтаксис, который автоматически объединяет одноимённые колонки. 
--Выведи только уникальные названия стран поставщиков (DISTINCT country).
select DISTINCT country
from products
left join suppliers using(supplier_id)
left join categories using(category_id);

-- Почему NATURAL JOIN считается опасным в реальной разработке? Объясни риск и покажи, как переписать orders NATURAL JOIN employees безопасно.
-- он подвержен забагованности и его трудно фиксить. Лучше использовать using с явным соединением по ключу. Более правильный вариант кода:
select *
from orders
JOIN employees using(employee_id);

-- Выведи пару Сотрудник | Менеджер в формате ФИО сотрудника | ФИО менеджера. Если у сотрудника нет менеджера, выведи 'Без менеджера'.
select emp.first_name || ' ' || emp.last_name as employees, coalesce(man.first_name || ' ' || man.last_name, 'Без менеджера') as managers
from employees emp
left join employees man on man.employee_id = emp.manager_id;

-- Найди клиентов, которые ни разу не оформляли заказ. Выведи customer_name и city.
select * --customer_name, city
from customers
left join orders using(customer_id)
where order_id is NULL;



-- Выведи product_name, category_name и supplier_name для всех активных товаров (is_active = TRUE), у которых остаток на складе больше 100. 
--Отсортируй по product_name.
select product_name, category_name, supplier_name
from products
join categories using(category_id)
join suppliers using(supplier_id)
where is_active = TRUE and stock_quantity > 100
order by product_name;




-- Выведи всех сотрудников и количество заказов, оформленных ими в 2024 году. Отсортируй по количеству заказов по убыванию.
select first_name || ' ' || last_name, count(orders.employee_id)
from employees	
left join orders ON employees.employee_id = orders.employee_id AND order_date >= '2024-01-01' AND order_date <= '2024-12-31'
group by first_name, last_name
order by count(orders.employee_id);
--писать условие в where будет ошибкой
--1. `NULL >= '2024-01-01'` возвращает **NULL** (не TRUE!)
--2. WHERE оставляет только строки, где условие = TRUE
--Что происходит с `NULL` из правой таблицы при условии в on: `NULL` остаются. Условие фильтрует только правую таблицу _перед_ присоединением. Если заказ не подошёл под дату или его нет вообще → подставляется `NULL`, но строка клиента сохраняется.

--Когда что использовать?
--Условие в ON (для LEFT/RIGHT JOIN):
--Когда нужно **отфильтровать правую таблицу**, но **сохранить все строки левой**
--Когда нужно показать "кто есть, но ничего не сделал"

--Условие в WHERE:
--Когда нужно отфильтровать **итоговый результат**
--Когда условия относятся к обеим таблицам после соединения
--Для INNER JOIN разницы нет (можно и так, и так)

SELECT first_name || ' ' || last_name, COUNT(order_id)--COUNT(order_id) более правильный вариант
FROM employees
LEFT JOIN orders ON employees.employee_id = orders.employee_id AND order_date >= '2024-01-01' AND order_date <= '2024-12-31'
GROUP BY employees.employee_id, first_name, last_name--employees.employee_id добавили так как могут быть одинаковые имена и фамилии
ORDER BY COUNT(order_id) DESC;




-- Покажи все категории и список товаров в них. Если в категории нет товаров, вместо названия товара выведи 'Нет товаров'.
select category_name, coalesce(product_name, 'Нет товаров')
from categories
left join products using(category_id);

-- Найди пары сотрудников, работающих на одном уровне иерархии (у них один и тот же manager_id), но с разными employee_id. 
--Выведи их имена.
select q.first_name || ' ' || q.last_name, w.first_name || ' ' || w.last_name
from employees q
join employees w on w.employee_id < q.employee_id
where w.manager_id = q.manager_id;

-- Соедини employees и orders через синтаксис, требующий одинаковых имён колонок в обеих таблицах. Добавь фильтрацию: только заказы, 
--оформленные в UK или Canada. Используй LIKE для поиска сотрудников по фамилии, начинающейся на 'R' или 'S'.
select *
from employees
join orders using(employee_id)
where ship_country in ('UK', 'Canada') and (last_name like 'R%' or last_name like 'S%');

-- Выведи order_date, ship_country и количество заказов в этот день. Используй псевдонимы для таблицы и агрегатной колонки. 
--Отсортируй по количеству заказов по убыванию.
select o.order_date, o.ship_country, count(o.order_id) as count_ord
from orders as o
group by o.order_date, ship_country
order by count_ord DESC;

-- Исправь ошибку в запросе и объясни, почему PostgreSQL не даёт использовать псевдоним total в HAVING:
--SELECT category_id, SUM(unit_price * stock_quantity) AS total 
--FROM products GROUP BY category_id HAVING total > 5000;
SELECT category_id, SUM(unit_price * stock_quantity) AS total 
FROM products 
GROUP BY category_id 
HAVING SUM(unit_price * stock_quantity) > 5000;
--Всё дело в порядке выполнения sql запроса

-- Напиши запрос, который соединяет таблицы заказов и клиентов, выводит order_id, customer_name и order_date, но фильтрует строки 
--до соединения по условию order_date >= '2024-02-01'. Покажи правильное расположение WHERE.
select order_id, customer_name, order_date
from customers
join orders using(customer_id)
where order_date >= '2024-02-01';


-- Перепиши следующий запрос так, чтобы он работал в PostgreSQL без ошибки, используя подзапрос или CTE для фильтрации по вычисляемому 
--полю:
--SELECT product_name, unit_price * 0.9 AS discounted_price 
--FROM products WHERE discounted_price < 20;
SELECT product_name, unit_price * 0.9 AS discounted_price 
FROM products 
WHERE unit_price * 0.9 < 20;

-- Выведи продукты, поставщики которых находятся в USA или UK.
select product_name, supplier_name, country
from products
left join suppliers using(supplier_id)
where country = 'USA' or country = 'UK';

-- Посчитай, сколько подчинённых у каждого менеджера. Включи в результат и тех, у кого 0 подчинённых. Выведи имя менеджера и количество.
select m.first_name, count(e.manager_id)
from employees m
left join employees e on e
--Золотое правило для `SELF JOIN`
--1. Назначь роли до написания `ON`: `FROM таблица AS [Роль_Основа] JOIN таблица AS [Роль_Присоединяемая]`
--2. В `SELECT` бери данные из `[Роль_Основа]` (то, что должно остаться в результате на 100%).
--3. В `COUNT/SUM` бери колонки из `[Роль_Присоединяемая]` (то, что нужно посчитать или агрегировать).
--В твоём случае: `m` = основа (менеджеры), `e` = присоединяемые (подчинённые). Всё выбрано верно.



-- Найди общую сумму (SUM(unit_price * stock_quantity)) по каждой категории. Выведи category_name и сумму, но только для категорий, 
--где сумма превышает 10 000.
select category_name, SUM(unit_price * stock_quantity)
from categories ctg
left join products prd on ctg.category_id = prd.category_id
group by category_name
having SUM(unit_price * stock_quantity)>10000

-- Покажи продукты, чья цена выше средней цены всех продуктов в таблице.
--Нельзя решить без подзапросов
SELECT product_name, unit_price
FROM products
WHERE unit_price > (
    SELECT AVG(unit_price) FROM products
);

-- Найди среднюю зарплату сотрудников по странам доставки заказов (ship_country). 
--Выведи только те страны, где средняя зарплата сотрудников, оформлявших заказы, выше 7500.
select ship_country, avg(salary)
from orders ord
left join employees emp on ord.employee_id = emp.employee_id 
group by ship_country
having avg(salary) > 7500

-- Выведи всех подчинённых сотрудника с manager_id = 2.
select q.first_name
from employees q
left join employees w on q.manager_id = w.employee_id
where q.manager_id = 2

-- Напиши запрос, который соединяет 3 таблицы (products, categories, suppliers), вычисляет общую стоимость склада 
--(SUM(unit_price * stock_quantity)) и оставляет только категории, где сумма > 5000. Используй сокращённый синтаксис для условий соединения.
select category_name, SUM(unit_price * stock_quantity)
from products
left join categories using(category_id)
left join suppliers using(supplier_id)
group by category_id, category_name --category_id нужен для того, если будут одинаковые названия
having SUM(unit_price * stock_quantity) > 5000

-- Выведи employee_name (алиас для конкатенации), title и salary, но только для тех, чья зарплата выше средней по компании. 
--Отсортируй по salary DESC и ограничь вывод 3 строками.
select first_name || ' ' || last_name as employee_name, title, salary
from employees
where salary > (
	select avg(salary) from employees
)
order by salary DESC
limit 3

-- Выведи всех сотрудников, которые не оформляли заказы в Germany. Реши задачу, поставив правую таблицу в конец запроса.
select first_name || ' ' || last_name as employee_name
from employees emp
left join orders ord on emp.employee_id = ord.employee_id and ship_country = 'Germany' -- здесь мы получаем промежуточную таблицу 
--где не null являются только две записи (ship_country = 'Germany'). Остальные null
where order_id is null -- потом выводим все записи где нет германии


-- Покажи все заказы и имена сотрудников, которые их оформили. Если сотрудник не указан, выведи 'Не назначен'.
select order_id, coalesce(first_name || ' ' || last_name, 'Не назначен') as employee_name
from orders ord
left join employees emp on ord.employee_id = emp.employee_id
group by order_id, first_name || ' ' || last_name
order by order_id

-- Выведи заказы, где и клиент, и сотрудник находятся в одной стране. Выведи order_id, customer_name, employee_name, country.
select order_id, customer_name, first_name || ' ' || last_name as employee_name, emp.country
from orders ord
join customers cust on ord.customer_id = cust.customer_id
JOIN employees emp  ON ord.employee_id = emp.employee_id  -- 👈 Связываем с реальным сотрудником заказа
WHERE cust.country = emp.country; 

-- Выведи все продукты и их категории, но для тех продуктов, которые не относятся ни к одной категории, выведи 'Без категории'. 
--Отсортируй по названию продукта.
select product_name, coalesce(category_name, 'Без категории') as category_name
from products
left join categories using(category_id)
group by product_id, product_name, category_name

```