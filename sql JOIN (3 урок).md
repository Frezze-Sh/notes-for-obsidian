Соединения (JOIN) в SQL — это оператор, используемый в запросах SELECT для объединения данных из двух или более таблиц на основе связанных столбцов (обычно ключей). Они позволяют создавать единую виртуальную таблицу из данных, хранящихся в разных источниках, определяя, какие строки попадут в результат, если совпадения не найдены. 

Основные типы соединений:
- INNER JOIN (Внутреннее): Возвращает только те строки, для которых есть соответствия в обеих таблицах (пересечение).
- LEFT JOIN (Левое внешнее): Возвращает все строки из левой таблицы и соответствующие им из правой; если пары нет, возвращаются NULL.
- RIGHT JOIN (Правое внешнее): Возвращает все строки из правой таблицы и соответствующие из левой; если пары нет — NULL.
- FULL JOIN (Полное внешнее): Возвращает все строки, когда есть совпадения в одной из таблиц.
- CROSS JOIN (Перекрестное): Создает декартово произведение — все возможные комбинации строк обеих таблиц
- ---
- SELF JOIN - это обычный JOIN (внутренний или внешний), при котором таблица объединяется сама с собой. Это необходимо для сравнения строк внутри одной таблицы или анализа иерархических данных, где используются псевдонимы (алиасы) для временного разделения таблицы на две сущности

---

==1) INNER JOIN (Сокращённо просто JOIN)==

Что если мы хотим вывести имя продукта, имя компанию и кол-во продукта в продаже. Но колонка company_name находится в другой таблице. Можно использовать inner join по ключу supplier_id
```sql
-- suppliers.company_name (в обоих таблицах могут быть две колонки с одинаковыми названиями) 
select product_name, suppliers.company_name, units_in_stock
from products
inner join suppliers on products.supplier_id = suppliers.supplier_id
order by units_in_stock DESC
```

Например нам надо узнать сколько имеется единиц товаров в продаже по наименованиям категорий:
```sql
select category_name, sum(units_in_stock) as "count"
from categories
inner join products on categories.category_id = products.category_id
group by category_name
order by sum(units_in_stock) DESC
```

Например, нам надо вывести наименование категории и общую сумму на которую продаётся продуктов из этой категории. discontinued <> 1 и фильтр на общую сумму товаров где сумма больше 5000, также отсортировать по убыванию: 
```sql
select category_name, sum(unit_price * units_in_stock)
from categories
inner join products on categories.category_id = products.category_id
where discontinued <> 1
group by category_name
having sum(unit_price * units_in_stock) > 5000
order by sum(unit_price * units_in_stock) DESC
```

Мы хотим посмотреть, на каких работниках завязаны заказы, то есть это таблицы заказов и работников:
```sql
select order_id, customer_id, last_name, first_name
from employees
inner join orders on employees.employee_id = orders.employee_id
```

Мы хотим вывести название товара, дату заказа, страну доставки, цену, кол-во и скидку (product_name, order_date, ship_country, products.unit_price, quantity, discount). Здесь речь идёт уже о трёх таблицах (products, oredrs, order_details). Если взглянуть на таблицы, то можно заметить, что в таблице order_details есть две колонки order_id и product_id. По ним и свяжем эти три таблицы. Также можно заметить, что в таблицах order_details и products есть две одинаковые колонки. надо явно указать, какую именно колонку вставлять в результирующий список:
```sql
select product_name, order_date, ship_country, products.unit_price, quantity, discount
from order_details
inner join orders on orders.order_id = order_details.order_id
inner join products on products.product_id = order_details.product_id
```

---

==2) LEFT JOIN==
Inner join на самом деле не всегда отличается от left join. Если всем ключам есть соответствие, то left join даст точно такое же соответствие
```sql
select company_name, product_name
from suppliers
inner join products on suppliers.supplier_id = products.supplier_id;

select company_name, product_name
from suppliers
left join products on suppliers.supplier_id = products.supplier_id

--результат в обоих случаях 77 записей
```

Что если мы хотим определить компании, на которых не висят заказы. Тут уже можно использовать left join.
Для наглядности сначала используем просто inner join. Здесь ничего не выведет т.к inner join отсекает те записи, где нет сопоставлений по customer_id.
```sql
select company_name, order_id
from customers
join orders on customers.customer_id = orders.customer_id
where order_id is NULL
--выведет 830 записи
```

Left join же выводит все записи (айдишники, id) из таблицы customers. Inner join вывел все записи где айдишники из таблицы customers присутствуют в таблице orders, а left join вывел и те записи, где айдишники из таблицы customers отсутствуют в таблице orders. А раз соответствия по id нет, то в результирующем списке (все колонки обоих таблиц) у записей с айдишниками (таблица customers) которые отсутствуют в таблице orders (нет соответствия по id), колонки таблицы orders будут NULL.
```sql
select company_name, order_id
from customers
left join orders on customers.customer_id = orders.customer_id
where order_id is NULL
--выведет 832 записи (+2, эти 2 айдишника отсутствовали в таблице orders и соответственно записи колонок orders будут NULL)
```

Например, мы хотим узнать, сколько работников не имеют заказов
```sql
select count(*)
from employees
left join orders on employees.employee_id = orders.employee_id
where order_id is NULL
```

==3) RIGHT JOIN==
Та же самая задача из раздела LEFT JOIN. Что если мы хотим определить компании, на которых не висят заказы.
Можно к примеру просто поменять местами левую и правую таблицы:
```sql
select company_name, order_id
from orders
right join customers on customers.customer_id = orders.customer_id
where order_id is NULL
```

  ---
  
  ==4) SELF JOIN==
  
Создадим новую бд. Здесь колонка manager_id является внешним ключом таблицы и она ссылается на первичный ключ своей же таблицы. Например, у какого-то работника есть менеджер, и этот же менеджер тоже является работником, и он также входит в таблицу работников (employee)
```sql
create table employee(
	employee_id int primary key,
	first_name varchar(255) not null,
	last_name varchar(255) not null,
	manager_id int,
	foreign key (manager_id) references employee (employee_id)
);

insert into employee(employee_id, first_name, last_name, manager_id)
values 
(1, 'fname_1', 'lname1', NULL),
(2, 'fname_2', 'lname2', 1),
(3, 'fname_3', 'lname3', 1),
(4, 'fname_4', 'lname4', 2),
(5, 'fname_5', 'lname5', 2),
(6, 'fname_6', 'lname6', 3),
(7, 'fname_7', 'lname7', 3),
(8, 'fname_8', 'lname8', 3);
```

Что если мы хотим вывести две колонки - работников и их менеджеров.
```sql
-- e и m это псевдонимы (алиасы, Они позволяют обращаться к одной и той же таблице несколько раз в одном запросе), нужны для того чтобы "разделить" таблицу
-- Оператор || (конкатенация). Это склеивает три части (строки): 1) e.first_name; 2)' ' — пробел; 3) e.last_name
select e.first_name || ' ' || e.last_name as employee,
	   m.first_name || ' ' || m.last_name as manager
from employee e
left join employee m on m.employee_id = e.manager_id

```
e и m это псевдонимы (алиасы, Они позволяют обращаться к одной и той же таблице несколько раз в одном запросе), нужны для того чтобы "разделить" таблицу.

Оператор || (конкатенация). Это склеивает три части (строки): 1) e.first_name;     2)' ' — пробел; 3) e.last_name

---

==5) ФИЧА USING/NATURAL JOIN==

например, у нас имеется такой громоздкий код с использованием inner join. 
```sql
select contact_name, company_name, phone, first_name,
last_name, title, order_date, product_name, ship_country,
products.unit_price, quantity, discount
from orders
join order_details on orders.order_id = order_details.order_id
join products on order_details.product_id = products.product_id
join customers on customers.customer_id = orders.customer_id
join employees on employees.employee_id = orders.employee_id
where ship_country = 'USA'
```

Вместо него можно использовать такой лаконичный вариант кода с использованием USING:
```sql
select contact_name, company_name, phone, first_name,
last_name, title, order_date, product_name, ship_country,
products.unit_price, quantity, discount
from orders
join order_details using (order_id)
join products using (product_id)
join customers using (customer_id)
join employees using (employee_id)
where ship_country = 'USA'
```

USING (column_name) требует, чтобы **в обеих соединяемых таблицах** был столбец с точно таким же именем. Компилятор **не выбирает**, из какой таблицы взять столбец — он требует, чтобы этот столбец существовал в **обеих** таблицах, которые соединяются на данном шаге.

(ПОСЛЕ ПЕРВОГО USING) Промежуточный результат: виртуальная таблица, которая содержит все столбцы из `orders` и `order_details`, но столбец `order_id`представлен **один раз** (то есть два столбца (`order_id`) из двух таблиц 'слились' в один столбец).

(CОЕДИНЕНИЕ С PRODUCTS) К примеру сами мы знаем, в какой таблице находится ключ (колонка product_id, в таблице `order_details` а не в `orders`), но откуда компилятор это знает. Здесь важно: соединяются **одна виртуальная промежуточная таблица** (результат первого using) и таблица `products`. Поэтому тут не надо явно указывать, с какой таблицей надо соединяться по ключу `product_id` (orders или order_details).

После нескольких JOIN в промежуточной таблице может появиться **два столбца с одинаковым именем** из разных исходных таблиц:
```sql
-- Пример черновик (не наша настоящая база)
SELECT *
FROM orders
JOIN order_details USING (order_id)
JOIN products USING (order_id)
```
В этом случае может показаться, что выведет ошибку так как мы во втором using явно не указали, из какой таблицы соединиться по ключу к таблице products (order_id есть и в `orders` и в `order_details)`. Но тут не будет ошибки, так как после первого using у нас имеется **одна** виртуальная таблица с одним подходящим ключом (объединёнными колонками)

---

Есть похожая функция NATURAL JOIN. Там мы даже можем не писать, по какому ключу соединять таблицы, он сам находит одинаковые имена ключей. 
```sql
select order_id, customer_id, first_name, last_name, title
from orders
NATURAL join employees
```
Но лучше его не использовать, так как он подвержен забагованности и его трудно фиксить. Лучше использовать using с явным соединением по ключу.

---

==6) AS==
Алиасы или псевдонимы

```sql
select categoty_id, sum(unit_price * units_in_stock) as total_price
from products
where discontinued <> 1
group by categoty_id
having total_price > 5000 -- надо использовать просто sum(unit_price * units_in_stock)
order by total_price
```
Здесь выведет ошибку так как having не смог найти объект с названием total_price, потому что имеется порядок выполнения sql кода.

==Порядок выполнения SQL запроса==:
- FROM / JOIN — определяются таблицы
- WHERE — фильтрация строк (используются исходные колонки)
- GROUP BY — группировка
- HAVING — фильтрация групп (можно использовать агрегатные функции)
- SELECT — вычисляются выражения и алиасы
- ORDER BY — сортировка (можно использовать алиасы)

А в этом коде уже использование алиасов не вызовет ошибку:
```sql
select c.company_name, e.first_name || ' ' || e.last_name as name
from orders as o
join employees as e using (employee_id)
join customers as c using (customer_id)
join shippers as s on o.ship_via = s.shipper_id
where c.city = 'London' and e.city = 'London' and s.company_name = 'Speedy Express';
```

Проблема в том, что...
В разных СУБД по-разному:
- MySQL — можно использовать алиасы в HAVING ✅
- PostgreSQL — можно, но с ограничениями (алиас
- должен быть простым)
- SQL Server — нельзя использовать алиасы в HAVING ❌
