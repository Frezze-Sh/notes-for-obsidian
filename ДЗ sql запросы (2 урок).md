***==--------------ДЗ (2 урок)--------------==***
1. Выбрать все заказы (orders) из стран (ship_country) France, Austria, Spain.
	
2. Выбрать все заказы (orders), отсортировать по required_date (по убыванию) и отсортировать по дате отгрузке (shipped_date, по возрастанию).

3. Выбрать минимальную цену (unit_price) среди тех продуктов (products), которых в продаже (units_in_stock) более 30 единиц.

4. Выбрать максимальное кол-во единиц товара  (units_in_stock) среди тех продуктов (products), которые стоят (unit_price) более 30.

5. Найти среднее значение дней уходящих на доставку с даты формирования (order_date) заказа (orders) в USA (ship_country).

6. Найти сумму (кол-во * цену), на которую имеется товаров причём таких, которые не были сняты с продаж (см. на поле discontinued).
```sql

--1)
SELECT *
FROM orders
WHERE ship_country IN ('France', 'Austria', 'Spain');

--2)
SELECT *
FROM orders
ORDER BY required_date DESC, shipped_date

--3)
SELECT MIN(unit_price)
FROM products
WHERE units_in_stock > 30

--4)
SELECT MAX(units_in_stock)
FROM products
WHERE unit_price > 30

--5)
SELECT AVG(shipped_date - order_date)
FROM orders
WHERE ship_country = 'USA'

--6)
SELECT SUM(unit_price * units_in_stock)
FROM products
WHERE discontinued <> 1
```

---

```sql
-- 1. Выбрать все записи заказов (orders) в которых наименование страны отгрузки (ship_country) начинается с 'U'.
select *
from orders
where ship_country like 'U%';

-- 2. Выбрать записи заказов (orders) (включить колонки идентификатора заказа - order_id, идентификатора заказчика - customer_id, 
-- веса - freight и страны отгузки - ship_country), которые должны быть отгружены в страны (ship_country) имя которых начинается с 'N', 
-- отсортировать по весу (фрахту - freight по убыванию) и вывести только первые 10 записей.
select order_id, customer_id, freight, ship_country
from orders
where ship_country like 'N%'
order by freight DESC
limit 10;

-- 3. Выбрать записи работников (включить колонки имени - first_name, фамилии - last_name, телефона - home_phone)
-- в которых регион (region) неизвестен.
select first_name, last_name, home_phone
from employees
where region is NULL;

-- 4. Подсчитать кол-во заказчиков (customers) регион (region) которых известен.
select count(*)
from customers
where region is not NULL;

-- 5. Подсчитать кол-во поставщиков (suppliers) в каждой из стран (country) и отсортировать результаты группировки по убыванию кол-ва. 
-- Вывести country и количество.
select country, count(*)
from suppliers
group by country
order by count(*) DESC;

-- 6. Подсчитать суммарный вес (фрахт - freight) заказов (orders) в которых известен регион доставки, сгруппировав по странам, 
-- затем отфильтровать по суммарному весу: вывести только те записи, где суммарный вес - фрахт (freight) больше 2750
-- и отсортировать по убыванию суммарного веса.
select ship_country, sum(freight)
from orders
where ship_region is not NULL
group by ship_country
having sum(freight) > 2750
order by sum(freight) DESC;

-- 7. Выбрать все уникальные страны (country) заказчиков (customers) и поставщиков (suppliers) и отсортировать страны по возрастанию.
select country
from customers
union
select country
from suppliers
order by country;

-- 8. Выбрать такие страны (country) в которых "зарегистированы" одновременно и заказчики (customers) и поставщики (suppliers)
-- и работники (employees).
select country
from customers
intersect
select country
from suppliers
intersect
select country
from employees;

-- 9. Выбрать такие страны (country) в которых "зарегистированы" одновременно заказчики (customers) и поставщики (suppliers), 
-- но при этом в них не "зарегистрированы" работники (employees).
select country
from customers
intersect
select country
from suppliers
except
select country
from employees;

-- (Москва, Питер, Пятигорск, Ессентуки)
-- except
-- (Питер, Омск, Казань, Ессентуки)
```


***==--------------ДЗ от ИИ (2 урок)--------------

```sql
-- Создаем таблицу сотрудников
CREATE TABLE employees (
    employee_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50) NOT NULL,
    department VARCHAR(50),
    city VARCHAR(50),
    salary INTEGER,
    hire_date DATE
);

-- Создаем таблицу продаж
CREATE TABLE sales (
    sale_id SERIAL PRIMARY KEY,
    employee_id INTEGER REFERENCES employees(employee_id),
    customer_name VARCHAR(100),
    product_name VARCHAR(100),
    sale_date DATE,
    amount DECIMAL(10, 2)
);

-- Наполняем таблицу сотрудников
INSERT INTO employees (first_name, last_name, department, city, salary, hire_date) VALUES
('Иван', 'Петров', 'Продажи', 'Москва', 60000, '2022-01-15'),
('Мария', 'Иванова', 'Продажи', 'Санкт-Петербург', 65000, '2022-03-10'),
('Петр', 'Сидоров', 'IT', 'Москва', 80000, '2021-11-20'),
('Анна', 'Кузнецова', 'Маркетинг', 'Казань', 70000, '2023-02-01'),
('Дмитрий', 'Смирнов', 'Продажи', 'Москва', 62000, '2022-08-05'),
('Елена', 'Попова', 'IT', 'Санкт-Петербург', 85000, '2021-05-12'),
('Сергей', 'Васильев', 'Продажи', 'Казань', 58000, '2023-05-20'),
('Ольга', 'Новикова', 'Маркетинг', 'Москва', 72000, '2022-10-01'),
('Алексей', 'Федоров', 'IT', 'Москва', 90000, '2021-09-15'),
('Наталья', 'Морозова', 'Продажи', 'Санкт-Петербург', 63000, '2022-06-17'),
('Михаил', 'Волков', 'Продажи', 'Москва', 60000, '2023-01-10'),
('Татьяна', 'Алексеева', 'Маркетинг', 'Казань', 68000, '2023-03-15');

-- Наполняем таблицу продаж
INSERT INTO sales (employee_id, customer_name, product_name, sale_date, amount) VALUES
(1, 'ООО "Ромашка"', 'Ноутбук', '2023-01-20', 45000.00),
(2, 'ЗАО "Тюльпан"', 'Принтер', '2023-01-22', 12000.00),
(3, 'ИП Сидоров', 'Монитор', '2023-01-25', 18000.00),
(1, 'ООО "Ромашка"', 'Мышь', '2023-02-01', 1200.00),
(5, 'АО "Весна"', 'Ноутбук', '2023-02-05', 52000.00),
(2, 'ООО "Фиалка"', 'Клавиатура', '2023-02-10', 2500.00),
(6, 'ИП Смирнов', 'Сервер', '2023-02-15', 120000.00),
(4, 'ЗАО "Тюльпан"', 'Бумага', '2023-02-20', 800.00),
(1, 'ООО "Ландыш"', 'Ноутбук', '2023-03-01', 48000.00),
(3, 'ИП Петров', 'SSD диск', '2023-03-03', 7500.00),
(5, 'ООО "Ромашка"', 'Принтер', '2023-03-05', 11500.00),
(7, 'АО "Весна"', 'Монитор', '2023-03-07', 17000.00),
(8, 'ООО "Фиалка"', 'Ноутбук', '2023-03-10', 49000.00),
(2, 'ЗАО "Тюльпан"', 'Ноутбук', '2023-03-12', 47000.00),
(9, 'ИП Смирнов', 'Монитор', '2023-03-15', 19000.00),
(10, 'ООО "Ландыш"', 'Принтер', '2023-03-18', 13000.00),
(1, 'АО "Весна"', 'Клавиатура', '2023-03-20', 2700.00),
(4, 'ЗАО "Тюльпан"', 'Ноутбук', '2023-04-01', 51000.00),
(11, 'ООО "Ромашка"', 'Монитор', '2023-04-03', 16500.00),
(12, 'ИП Сидоров', 'Бумага', '2023-04-05', 950.00),
(3, 'АО "Весна"', 'Принтер', '2023-04-07', 14000.00),
(5, 'ООО "Ландыш"', 'Сканер', '2023-04-10', 8500.00),
(7, 'ЗАО "Тюльпан"', 'Монитор', '2023-04-12', 18500.00),
(2, 'ИП Смирнов', 'Ноутбук', '2023-04-15', 50000.00);
```

```sql
--1.1 Выведи список уникальных городов (city), в которых живут сотрудники.
select distinct city
from employees;

--1.2 Выведи список уникальных названий отделов (department), в которых работают сотрудники
select distinct department
from employees;

--1.3 Выведи список уникальных названий продуктов (product_name), которые продавались
select distinct product_name
from sales;

--2.1 Посчитай общее количество сотрудников
select count(first_name)
from employees;

--2.2 Посчитай количество уникальных городов, в которых живут сотрудники
select count(distinct city)
from employees; 

--2.3 Посчитай количество продаж, совершенных сотрудником с employee_id = 1
select count (employee_id)
from sales
where employee_id = 1;

--3.1 Найди всех сотрудников, которые живут в Москве (city = 'Москва'). Выведи их имена и фамилии
select first_name, last_name
from employees
where city = 'Москва';

--3.2 Найди все продажи, сумма которых (amount) больше 50 000 рублей
select *
from sales
where amount > 50000;

--3.3 Найди всех сотрудников, которые были наняты (hire_date) после 1 января 2023 года
select *
from employees
where hire_date > '2023-01-01';

--4.1 Найди сотрудников из отдела 'Продажи' (department), которые живут в 'Москва'
select *
from employees
where department = 'Продажи' and city = 'Москва';

--4.2 Найди продажи, которые были совершены либо сотрудником с employee_id = 2, либо сотрудником с employee_id = 3
select *
from sales
where employee_id  = 2 or employee_id  = 3;

--4.3 Найди сотрудников из отдела 'IT' с зарплатой (salary) больше 80 000 или сотрудников из отдела 'Маркетинг'
select *
from employees
where salary > 80000 or department = 'Маркетинг';

--5.1 Найди сотрудников с зарплатой (salary) от 60 000 до 70 000 рублей (включительно)
select *
from employees
where salary between 60000 and 70000;

--5.2 Найди продажи, совершенные в период с 1 февраля 2023 по 28 февраля 2023 года
select *
from sales
where sale_date between '2023-02-01' and '2023-02-28';

--5.3 Найди продажи, сумма которых (amount) находится в диапазоне от 10 000 до 20 000 рублей (включительно
select *
from sales
where amount between 10000 and 20000; 

--6.1 Найди сотрудников, которые живут в городах 'Москва' или 'Санкт-Петербург' (используй IN)
select *
from employees
where city in ('Москва', 'Санкт-Петербург');

--6.2 Найди сотрудников, которые НЕ работают в отделах 'Продажи' и 'IT' (используй NOT IN)
select *
from employees
where department not in ('Продажи', 'IT'); 

--6.3 Найди продажи продуктов 'Ноутбук', 'Монитор' или 'Принтер'
select *
from sales
where product_name in ('Ноутбук', 'Монитор', 'Принтер'); 

--7.1 Выведи всех сотрудников, отсортировав их по зарплате (salary) по убыванию
select *
from employees
order by salary DESC;

--7.2 Выведи всех сотрудников, отсортировав их сначала по городу (city) по возрастанию, а затем по зарплате (salary) по убыванию
select *
from employees
order by city, salary DESC;

--7.3 Выведи все продажи для сотрудника с employee_id = 1, отсортировав их по дате (sale_date) от самой новой до самой старой
select *
from sales
where employee_id = 1
order by sale_date DESC;

--8.1 Найди максимальную зарплату среди всех сотрудников
select max(salary)
from employees;

--а как сделать так, чтобы вывести не только максимальную зарплату, но и самого сотрудника или всю строку с этим сотрудником
--8.1
SELECT *
FROM employees
WHERE salary = (SELECT MAX(salary) FROM employees);
--Использовали подзапрос. Сначала выполняется внутрениий запрос, потом внешний

--8.2 Найди среднюю сумму продажи (AVG(amount)) для продукта 'Ноутбук'
select avg(amount)
from sales
where product_name = 'Ноутбук';

--8.3 Найди общую сумму (SUM) всех продаж
select sum(amount)
from sales;

```

---

```sql
-- Таблица книг
CREATE TABLE books (
    book_id SERIAL PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    author VARCHAR(100),
    genre VARCHAR(50),
    price DECIMAL(8, 2),
    publication_year INTEGER,
    stock_quantity INTEGER
);

-- Таблица покупателей (ИСПРАВЛЕНО - last_name теперь может быть NULL)
CREATE TABLE customers (
    customer_id SERIAL PRIMARY KEY,
    first_name VARCHAR(50) NOT NULL,
    last_name VARCHAR(50),  -- NULL разрешен!
    email VARCHAR(100),
    city VARCHAR(50),
    registration_date DATE
);

-- Таблица заказов
CREATE TABLE orders (
    order_id SERIAL PRIMARY KEY,
    customer_id INTEGER REFERENCES customers(customer_id),
    book_id INTEGER REFERENCES books(book_id),
    order_date DATE,
    quantity INTEGER,
    status VARCHAR(20)
);

-- Наполняем книгами
INSERT INTO books (title, author, genre, price, publication_year, stock_quantity) VALUES
('Мастер и Маргарита', 'Михаил Булгаков', 'Роман', 650.00, 1967, 15),
('Война и мир', 'Лев Толстой', 'Роман', 1200.00, 1869, 8),
('Преступление и наказание', 'Федор Достоевский', 'Роман', 550.00, 1866, 12),
('Анна Каренина', 'Лев Толстой', 'Роман', 700.00, 1877, 5),
('Собачье сердце', 'Михаил Булгаков', 'Повесть', 450.00, 1925, 20),
('Тихий Дон', 'Михаил Шолохов', 'Роман', 950.00, 1940, 3),
('Идиот', 'Федор Достоевский', 'Роман', 600.00, 1869, 7),
('Герой нашего времени', 'Михаил Лермонтов', 'Роман', 500.00, 1840, 10),
('Мертвые души', 'Николай Гоголь', 'Поэма', 550.00, 1842, 6),
('Евгений Онегин', 'Александр Пушкин', 'Роман', 480.00, 1833, 18),
('Пиковая дама', 'Александр Пушкин', 'Повесть', 320.00, 1834, 22),
('Ревизор', 'Николай Гоголь', 'Комедия', 400.00, 1836, 9),
('Отцы и дети', 'Иван Тургенев', 'Роман', 520.00, 1862, 11),
('Обломов', 'Иван Гончаров', 'Роман', 580.00, 1859, 4),
('Вишневый сад', 'Антон Чехов', 'Пьеса', 350.00, 1904, 14),
('Чайка', 'Антон Чехов', 'Пьеса', 330.00, 1896, 17),
('Три сестры', 'Антон Чехов', 'Пьеса', 360.00, 1901, 6),
('Дядя Ваня', 'Антон Чехов', 'Пьеса', 340.00, 1897, 9),
('Белая гвардия', 'Михаил Булгаков', 'Роман', 680.00, 1925, 7),
('Записки юного врача', 'Михаил Булгаков', NULL, 420.00, 1926, 12);

-- Наполняем покупателями (теперь все строки вставятся без ошибок)
INSERT INTO customers (first_name, last_name, email, city, registration_date) VALUES
('Иван', 'Петров', 'ivan.petrov@mail.ru', 'Москва', '2023-01-15'),
('Мария', 'Иванова', 'maria.iv@yandex.ru', 'Санкт-Петербург', '2023-02-20'),
('Петр', NULL, 'petr.s@bk.ru', 'Новосибирск', '2023-03-05'),      -- Здесь NULL
('Анна', 'Смирнова', NULL, 'Москва', '2023-03-10'),
('Дмитрий', 'Козлов', 'd.kozlov@gmail.com', 'Казань', '2023-04-12'),
('Елена', 'Попова', 'elena.popova@mail.ru', NULL, '2023-05-01'),
('Сергей', 'Васильев', 's.vasiliev@yandex.ru', 'Москва', '2023-05-15'),
('Ольга', NULL, 'olga.n@bk.ru', 'Екатеринбург', '2023-06-01'),    -- Здесь NULL
('Алексей', 'Морозов', 'alex.m@mail.ru', 'Санкт-Петербург', '2023-06-20'),
('Наталья', 'Волкова', 'nata.volkova@gmail.com', 'Новосибирск', '2023-07-01'),
('Михаил', 'Соколов', NULL, 'Казань', '2023-07-15'),
('Татьяна', 'Михайлова', 't.mikhailova@yandex.ru', 'Москва', '2023-08-01'),
('Андрей', 'Новиков', 'a.novikov@bk.ru', NULL, '2023-08-15'),
('Юлия', 'Кузнецова', 'j.kuznetsova@gmail.com', 'Санкт-Петербург', '2023-09-01'),
('Виктор', 'Лебедев', 'v.lebedev@mail.ru', 'Москва', '2023-09-15');

-- Наполняем заказами
INSERT INTO orders (customer_id, book_id, order_date, quantity, status) VALUES
(1, 1, '2023-09-01', 1, 'completed'),
(1, 5, '2023-09-01', 2, 'completed'),
(2, 3, '2023-09-02', 1, 'completed'),
(3, 7, '2023-09-03', 1, 'completed'),
(3, 10, '2023-09-03', 1, 'pending'),
(4, 1, '2023-09-04', 1, 'completed'),
(4, 15, '2023-09-04', 1, 'completed'),
(5, 2, '2023-09-05', 1, 'completed'),
(5, 8, '2023-09-05', 2, 'pending'),
(6, 4, '2023-09-06', 1, 'cancelled'),
(6, 19, '2023-09-06', 1, 'completed'),
(7, 6, '2023-09-07', 1, 'completed'),
(7, 12, '2023-09-07', 1, 'completed'),
(8, 14, '2023-09-08', 1, 'pending'),
(8, 20, '2023-09-08', 1, 'pending'),
(9, 9, '2023-09-09', 1, 'completed'),
(9, 13, '2023-09-09', 1, 'completed'),
(10, 11, '2023-09-10', 3, 'completed'),
(10, 16, '2023-09-10', 1, 'completed'),
(11, 17, '2023-09-11', 1, 'pending'),
(11, 18, '2023-09-11', 1, 'pending'),
(12, 1, '2023-09-12', 1, 'completed'),
(12, 2, '2023-09-12', 1, 'completed'),
(13, 5, '2023-09-13', 2, 'completed'),
(13, 7, '2023-09-13', 1, 'completed'),
(14, 3, '2023-09-14', 1, 'pending'),
(14, 8, '2023-09-14', 1, 'pending'),
(15, 10, '2023-09-15', 1, 'completed'),
(15, 12, '2023-09-15', 1, 'completed'),
(1, 19, '2023-09-16', 1, 'pending'),
(2, 20, '2023-09-17', 2, 'completed'),
(3, 4, '2023-09-18', 1, 'completed'),
(4, 6, '2023-09-19', 1, 'completed'),
(5, 9, '2023-09-20', 1, 'pending'),
(6, 11, '2023-09-21', 1, 'completed'),
(7, 13, '2023-09-22', 1, 'completed'),
(8, 14, '2023-09-23', 2, 'pending'),
(9, 15, '2023-09-24', 1, 'completed'),
(10, 16, '2023-09-25', 1, 'completed'),
(11, 17, '2023-09-26', 1, 'pending'),
(12, 18, '2023-09-27', 1, 'completed');
```

```sql
--1 Найди все книги, в названии которых есть слово «война» (в любом падеже и с любой буквы).
select *
from books
WHERE title ILIKE '%война%'
   OR title ILIKE '%войну%'
   OR title ILIKE '%войне%'
   OR title ILIKE '%войны%'
   OR title ILIKE '%войной%';

--2 Найди всех покупателей, у которых фамилия (last_name) отсутствует (т.е. NULL).
select *
from customers
where last_name is NULL;

--3 Выведи уникальные жанры книг, в которых есть произведения автора «Лев Толстой».
--Не доконца понял эту задачу, правильно выполнил? (Добавлено DISTINCT)
select DISTINCT genre
from books
where author = 'Лев Толстой';

--4 Найди книги, автором которых является Михаил, но не Булгаков (подсказка: ищи по шаблону 'Михаил %' и исключи Булгакова).
select *
from books
where author ilike 'Михаил %' and author not ilike '% Булгаков';

--5 Найди все электронные адреса (email) покупателей, которые заканчиваются на '@mail.ru'.
select email
from customers
where email like '%@mail.ru';

--6 Найди книги, у которых нет жанра (т.е. genre IS NULL).
select *
from books
where genre is NULL;

--7 Посчитай количество книг, написанных каждым автором.
select author, count(*)
from books
group by author;

--8 Для каждого покупателя посчитай общее количество заказанных им книг (сумму quantity по всем его заказам). Выведи customer_id и сумму.
select customer_id, sum(quantity)
from orders
group by customer_id
order by sum(quantity) DESC;

--9 Посчитай для каждого статуса заказа (status) количество заказов в этом статусе.
select status, count(*) as number_of_orders
from orders
group by status
order by sum(quantity) DESC;

--10 Выведи авторов, у которых средняя цена книг (AVG(price)) превышает 500 рублей.
select author, avg(price)
from books
group by author
having avg(price)>500;

--11 Найди покупателей, которые сделали больше 2 заказов (учитывая, что в одном заказе может быть несколько книг, но мы считаем именно количество записей в orders на покупателя).
select customer_id, count(*)
from orders
group by customer_id
having count(*)>2;

--12 Выведи года публикации (publication_year), в которые было выпущено более 2 книг из нашей базы.
--этот код не выдал таких книг. Выдаст если поставить >= вместо >
select publication_year, count(*)
from books
group by publication_year
having count(*)>2;

--13 Найди имена и фамилии всех покупателей, которые либо живут в Москве, либо зарегистрировались после 1 августа 2023 года.
select first_name, last_name, city, registration_date
from customers
where city = 'Москва' or registration_date > '2023-08-01';

--14 Выведи все названия книг, в названии которых есть буква «е» на третьей позиции.
select title
from books
where title ilike '__е%';

--15 Найди авторов, у которых общая стоимость всех книг на складе (цена * количество на складе) превышает 10 000 рублей.
select author, sum(price * stock_quantity)
from books
group by author
having sum(price * stock_quantity) > 10000
order by sum(price * stock_quantity) DESC;

--16 Выведи все названия книг, которые заканчиваются на «а» и содержат букву «с».
select title
from books
where title ilike '%с%а';

--17 Посчитай для каждого города количество зарегистрированных покупателей, но только для тех городов, где покупателей больше 1.
select city, count(*)
from customers
group by city
having count(*) > 1 and city is not NULL
order by count(*) DESC;

--18 Найди покупателей, у которых есть email, но нет города (city IS NULL).
select *
from customers
where email is not null and city is null;

--19 Выведи список уникальных городов, в которых живут покупатели, и список уникальных городов из таблицы заказов 
--(это будет просто список городов из customers и какой-то один и тот же город для всех заказов? 
--Подсказка: города есть только в customers, а в orders их нет. Значит второй запрос должен быть "заглушкой" с константой. 
--Например, SELECT 'orders_table' as source).
--Я не совсем понял, что делает эта строка 'SELECT 'orders_table' as source'
--Исправлено после отправки ИИ. Я опять не понял зачем эта строка SELECT 'orders_table'
select city
from customers
union
SELECT 'orders_table'

--20 Найди покупателей, имя (first_name) которых состоит ровно из 5 букв.
select *
from customers
where first_name ilike '_____';
```

---


==ДЗ по GROUP BY==
```sql
DROP TABLE IF EXISTS goals CASCADE;
DROP TABLE IF EXISTS players CASCADE;
DROP TABLE IF EXISTS teams CASCADE;

CREATE TABLE teams (
    team_id SERIAL PRIMARY KEY,
    team_name VARCHAR(50) NOT NULL,
    city VARCHAR(50)
);

CREATE TABLE players (
    player_id SERIAL PRIMARY KEY,
    player_name VARCHAR(50) NOT NULL,
    team_id INT REFERENCES teams(team_id),
    position VARCHAR(20),
    join_date DATE
);

CREATE TABLE goals (
    goal_id SERIAL PRIMARY KEY,
    player_id INT REFERENCES players(player_id),
    match_date DATE NOT NULL,
    minute_scored INT,
    goal_type VARCHAR(20) -- 'open_play', 'penalty', 'free_kick'
);

-- Команды
INSERT INTO teams (team_id, team_name, city) VALUES
(1, 'FC Dynamo', 'Moscow'),
(2, 'Spartak United', 'Moscow'),
(3, 'Zenith Stars', 'St. Petersburg'),
(4, 'Rubin Rockets', 'Kazan'),     -- Есть игроки, но 0 голов
(5, 'New Club', 'Sochi');          -- Нет игроков вообще

-- Игроки
INSERT INTO players (player_id, player_name, team_id, position, join_date) VALUES
(1, 'Ivan Petrov', 1, 'Forward', '2022-01-15'),
(2, 'Alex Smirnov', 1, 'Midfielder', '2021-06-10'),
(3, 'Dmitry Kozlov', 2, 'Forward', '2023-03-01'),
(4, 'Sergei Ivanov', 2, 'Defender', '2020-08-20'),
(5, 'Maxim Orlov', 3, 'Forward', '2022-11-05'),
(6, 'Pavel Sokolov', 3, 'Midfielder', '2023-01-10'),
(7, 'Andrei Volkov', 4, 'Forward', '2023-05-15');

-- Голы
INSERT INTO goals (goal_id, player_id, match_date, minute_scored, goal_type) VALUES
(1, 1, '2024-03-10', 15, 'open_play'),
(2, 1, '2024-03-10', 67, 'penalty'),
(3, 2, '2024-03-10', 45, 'free_kick'),
(4, 1, '2024-04-05', 22, 'open_play'),
(5, 3, '2024-04-12', 88, 'open_play'),
(6, 5, '2024-05-01', 10, 'penalty'),
(7, 5, '2024-05-01', 75, 'open_play'),
(8, 6, '2024-05-15', 30, 'free_kick'),
(9, 3, '2024-06-01', 55, 'open_play');
```

```sql
-- Выведи название команды, город и количество игроков в ней. Отсортируй результат по количеству игроков по убыванию.
select team_name, city, count(player_id)
from teams
join players using(team_id)
group by team_name, city
order by count(player_id);

-- Группировка с JOIN + несколько агрегатов
-- Для каждой команды выведи общее количество забитых голов, среднюю минуту, на которой забивали, и максимальную минуту. 
--Включи только команды, у которых есть хотя бы один гол.
select team_name, count(goal_id), avg(minute_scored), max(minute_scored)
from players
join teams using(team_id)
join goals using(player_id)
group by team_name;

-- Сохранение "нулевых" групп (LEFT JOIN + GROUP BY)
-- Выведи все команды и общее количество голов, которые они забили. Если команда не забила ни одного гола, должно отобразиться 0. 
--Отсортируй по убыванию голов.
select team_name, count(goal_id)
from teams
left join players using(team_id)
left join goals using(player_id)
group by team_name
order by count(goal_id) DESC;

-- HAVING vs WHERE
-- Найди амплуа (position), представители которых забили в сумме более 1 гола. Выведи амплуа и общую сумму голов. 
--Отсортируй по сумме голов по убыванию.
select position, count(goal_id)
from players
join goals using(player_id)
group by position
having count(goal_id) > 1
order by count(goal_id) DESC;

-- COUNT(*) против COUNT(колонка)
-- Для каждой команды посчитай: общее количество игроков и количество игроков, которые хотя бы раз забили гол. 
--(Подсказка: потребуется цепочка LEFT JOIN от teams к players, а затем к goals).
select team_name, count(DISTINCT players.player_id) as pl_in_team, count(DISTINCT goals.player_id) as pl_with_goals
from teams
left join players using(team_id)
left join goals using(player_id)
group by team_name
order by pl_in_team DESC;

-- Группировка по вычисляемому полю/дате
-- Сгруппируй голы по месяцам сезона 2024 года. Выведи номер месяца и общее количество голов в этом месяце. 
--Используй EXTRACT(MONTH FROM match_date) AS month_num. Отсортируй по номеру месяца.
-- Я не знаю такой функции как EXTRACT
--В SQL даты хранятся как специальные объекты. Чтобы достать из них год, месяц или день, используют EXTRACT
--EXTRACT(MONTH FROM match_date) -- вернёт число от 1 до 12
--EXTRACT(YEAR FROM match_date)  -- вернёт год
SELECT EXTRACT(MONTH FROM match_date) AS month_num, COUNT(goal_id) AS goals_count
FROM goals
WHERE match_date >= '2024-01-01' AND match_date <= '2024-12-31'
GROUP BY month_num
ORDER BY month_num;

-- Комбинация условий в HAVING
-- Найди команды, у которых средняя минута забитого гола меньше 45, и при этом они забили минимум 2 гола. Выведи название команды, 
--среднюю минуту (округли до целого) и общее количество голов.
select team_name, round(avg(minute_scored)), count(goal_id)
from teams
join players using(team_id)
join goals using(player_id)
group by team_name
having avg(minute_scored) < 45 and count(goal_id) > 1
--Я не знаю как округлять (round)
```