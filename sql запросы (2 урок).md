1) ==Distinct== - Выбор определённых столбцов без повторов. Например узнать, в каких городах живут работники компании без повторов
```sql
SELECT distinct sity, country
from employees
```



2) ==Count== - подсчёт нужного параметра в таблице.
Например мы хотим узнать количество стран, где проживают работники.
```sql
select country 
from employees;

select count (country) 
from employees
```

Но там имеются повторы. В  этом случаем мы можем объединить distinct с count.
```sql
SELECT count(distinct country)
from employees
```

3) ==Where== - фильтрация данных.

Например надо узнать имена компаний, их контакты и телефон тех заказчиков, которые находятся в США:
```sql
SELECT company_name, contact_name, phone
from customers
where country = 'USA'
```

Операторы <, >, !=, <=, >= применяются в основном с числовыми значениями. Например, надо вывести все записи (строки) таблицы products, но только те записи, где unit_price больше 20:
```sql
select *
from products
where unit_price > 20
```
Или их количество:
```sql
select count(*)
from products
where unit_price > 20
```

Если мы хотим применить where к датам, то их нужно заключать в кавычки:
```sql
SELECT *
from orders
where order_date > '1998-03-01'
```
Также, перед этим нужно проверить формат даты. Они бывают разные. Например сначала могут идти дни а не годы, или могут быть другие разделители.

4) ==And / or==
```sql
select *
from products
where unit_price > 25 and units_in_stock > 40

select *
from customers
where city = 'Berlin' or city = 'London' or city = 'San Francisco'

select *
from orders
where shipped_date > '1998-04-30' and (freight < 75 or freight > 150);
-- freight - масса
```

5) ==Between== - между
Например, надо вывести товары >= 20 и <= 40:
```sql
select *
from orders
where freight >= 20 and freight <= 40
```

Но можно использовать оператор Between:
```sql
select *
from orders
where freight between 20 and 40
```
Важно отметить, что в результирующие строки between числа 20 и 40 входят включительно, то есть у оператора используется >= или <=, без < или >. Если один одна из границ >= а вторая просто <, или обе без =, то лучше использовать предыдущий вариант.

Также between можно применять к датам:
```sql
select *
from orders
where order_date between '1998-03-30' and '1998-04-03'
```

6) ==IN, NOT IN==
Например, надо выбрать всех customers из определённых стран:
```sql
select *
from customers
where country = 'Mexico' or country = 'Germany' or country = 'USA' or country = 'Canada'
```
Но если стран ещё больше, то код получится трудночитаемым и запарным. Вместо этого можно использовать IN, будет тоже самое, но более читаемо:
```sql
select *
from customers
where country in ('Mexico','Germany','USA','Canada')
```

Также можно работать с числами:
```sql
select *
from products
where category_id in (1,3,5,7)
```

Также мы можем использовать NOT IN, чтобы исключить определённые значения из результирующего списка:
```sql
select *
from customers
where country not in ('Mexico','Germany','USA','Canada')
```

7) ==ORDER BY== - сортировка
Допустим надо отсортировать страны по возрастанию:
```sql
select distinct country
from customers
order by country
```
Эта запись эквивалентна этому:
```sql
select distinct country
from customers
order by country ASC
```
То есть там по умолчанию стоит ==ASC== (ascending-возрастание), то есть по возрастанию. Если хотим по убыванию, то вместо ASC ставим ==DESC== (descending-нисходящий).

Можно делать сортировку более чем 1 столбца:
```sql
select distinct country, city
from customers
order by country desc, city asc
```
![[Pasted image 20260312072724.png]]
Здесь мы отсортировали страны по убыванию, а города по возрастанию. Страны тут могут повторяться, не смотря на distinct.

8) ==MAX, MIN, AVG, SUM==
Допустим мы хотим найти минимальное значение столбца order_date, то есть самый старый заказ из Лондона:
```sql
select ship_city, order_date
from orders
where ship_city = 'London'
order by order_date
--Можно без вывода ship_city
```
Это у нас 1996-08-26.
Но можно это упростить. Но что если у нас таблица очень большая. Этот код не очень подойдёт  так как каждый раз выводить огромную таблицу чтобы узнать одно значение. Для этого можно использовать MIN:
```sql
select min(order_date)
from orders
where ship_city = 'London'
```

А если нам надо найти самую новую дату заказа:
```sql
select order_date
from orders
where ship_city = 'London'
order by order_date desc
```
Или использовать MAX:
```sql
select max(order_date)
from orders
where ship_city = 'London'
```

Например нам надо найти среднее значение цен тех продуктов, которые находятся в продаже:
```sql
select avg(unit_price)
from products
where discontinued <> 1
```

Нам надо найти полное количество продуктов, которое мы продаём:
```sql
select sum(units_in_stock)
from products
where discontinued <> 1
```

9) Оператор ==like== - инструмент для фильтрации данных, используемый в предложении WHERE для поиска строк, соответствующих определенному шаблону, а не точному значению.

Ключевые особенности и шаблоны.
% (Процент): Заменяет ноль, один или несколько символов.
- Пример: LIKE 'A%' — все, начинающиеся на 'A'.
- Пример: LIKE '%son' — все, заканчивающиеся на 'son'.
- Пример: LIKE '%app%' — все, содержащие 'app' в любом месте.
- Пример: LIKE 'J%n' — строки, начинающиеся на J и заканчивающиеся на n

_ (Подчеркивание): Заменяет ровно один любой символ.
- Пример: LIKE 'h_t' — найдет 'hot', 'hat', но не 'heat'.
- Пример: LIKE '-oh-' — строки, где 2 и 3 символы o и h, а первый и последний любые
- Пример: LIKE '%oh_' — строки, где 2 и 3 символы o и h, строка начинается на 0, 1 и более символов и последний любой символ.

NOT LIKE: Оператор для исключения записей, соответствующих шаблону.

```sql
select first_name, last_name
from employees
where first_name like '%n'
```
Выдало Sneven, Buchanan.

```sql
select last_name, first_name
from employees
where last_name like '_uch%'
```
Выдаст тоже самое.

```sql
SELECT *
FROM books
WHERE title ILIKE '%война%'  -- ILIKE игнорирует регистр
   OR title ILIKE '%войну%'
   OR title ILIKE '%войне%'
   OR title ILIKE '%войны%'
   OR title ILIKE '%войной%';
```
ILIKE игнорирует регистр

10) ==Limit== - оператор, ограничивающий количество строк, возвращаемых запросом SELECT. Ставится самым последним из операторов.

```sql
select product_name, unit_price
from products
limit 10
```
Выведет 10 записей с этими столбцами, а не допустим 10000.

11) Проверка на ==NULL==

```sql
select ship_city, ship_region, ship_country
from orders
where ship_region is NULL;
```
![[Pasted image 20260313055536.png]]

```sql
select ship_city, ship_region, ship_country
from orders
where ship_region is not NULL
```
![[Pasted image 20260313055610.png]]

12) ==Group by== (оператор группировки ) - оператор, используемый для объединения строк с одинаковыми значениями в указанных столбцах в сводные (агрегированные) строки.

Задача: как написать запрос, если мы хотим посчитать кол-во заказов, вес которых превышает 50 к примеру кг сгруппировав результаты по странам, в которые мы делаем поставки. Мы хотим по каждой стране видеть, сколько штук товара поставляется в каждую страну, вес которой > 50:
```sql
--До этого применение count с другими столбцами (select ship_country, count(*)) вызывало ошибку (нужно было использовать group by)
	select ship_country, count(*)
	from orders
	where freight > 50
	group by ship_country
	order by count(*) DESC
```
![[Pasted image 20260313070300.png]]

Нам нужно посчитать сумму всех продуктов в продаже сгруппированных по категориям (categoty_id):
```sql
select category_id, sum(units_in_stock)
from products
group by category_id
order by sum(units_in_stock) DESC
```
![[Pasted image 20260313071810.png]]

13) ==Having== - это оператор фильтрации, используемый для ограничения результатов **после** группировки данных (GROUP BY). 

В отличие от `WHERE`, `HAVING` позволяет применять условия к агрегатным функциям (`SUM`, `AVG`, `COUNT`, `MAX`, `MIN`), фильтруя группы, а не отдельные строки.

**Ключевые особенности и применение:**
- **Место в запросе:** Всегда используется после `GROUP BY`, обычно перед `ORDER BY`.
- **Фильтрация агрегатов:** Основное назначение — отбор групп, удовлетворяющих условию, например, `HAVING COUNT(id) > 1`.
- **Отличие от WHERE:** `WHERE` фильтрует строки до группировки, `HAVING` — после

Например, нам надо посчитать сумму (unit_price * units_in_stock), на которую продаётся товаров в какой-то категории (нужно сгруппировать по categoty_id). Надо вывести сумму тех товаров, которые имеются в продаже (discontinued <> 1) и сумму тех товаров, которая превышает 5000:
```sql
select category_id, sum(unit_price * units_in_stock)
from products
where discontinued <> 1
group by category_id
having sum(unit_price * units_in_stock) > 5000
order by sum(unit_price * units_in_stock) DESC
```
![[Pasted image 20260314052048.png]]

Мы здесь применили where к столбцу discontinued, то есть отфильтровали отдельные строки (записи). Фильтр having же мы применили к группе SUM, что не позволяет делать where.

14) ==UNION, INTERSECT, EXCEPT== - объединение, пересечение, разница.

UNION - используется для объединения результирующих наборов двух или более запросов SELECT в одну таблицу результатов. Он объединяет строки, требуя одинакового количества столбцов в ЗАПРОСЕ SELECT с совместимыми типами данных в одном и том же порядке. Имена столбцов в результирующей таблице обычно берутся из первого запроса SELECT. По умолчанию выполняется удаление дубликатов.

Нам надо вывести все страны, из которых наши заказчики и работники. Это две разных таблицы:
```sql
select country
from customers
union
select country
from employees
```
![[Pasted image 20260315045802.png]]
Вывело 21 страну без дубликатов, так как union объединяя результаты двух select он удаляет дубликаты.

Но что если нам надо вывести страны без дубликатов с учётом сотрудников и покупателей, то тогда мы можем использовать union all:
```sql
select country
from customers
union all
select country
from employees
```
![[Pasted image 20260315050332.png]]
Тут уже 100 стран, но в большинстве случаев, мы бы не воспользовались конструкцией all.

Если мы хотим выбрать страны customers (заказчиков), из которых же происходят страны suppliers (поставщиков), то можно применить intersect (пересечение) 



INTERSECT — это оператор для поиска пересечений, который возвращает только уникальные строки, присутствующие в результатах обоих запросов SELECT. Он действует как пересечение множеств, отфильтровывая дубликаты (по умолчанию) и требуя одинакового количества и типов данных в столбцах. По умолчанию удаляет дубликаты (DISTINCT), но использование INTERSECT ALL сохраняет их.

Надо вывести страны которые одновременно находятся в таблицах customers и suppliers:
```sql
select country
from customers
intersect
select country
from suppliers
```
![[Pasted image 20260315053300.png]]


EXCEPT — это оператор множества, который возвращает уникальные строки из первого (левого) запроса, которых нет во втором (правом) запросе. По умолчанию возвращает только уникальные строки (аналогично DISTINCT).
Оба SELECT-запроса должны содержать одинаковое количество столбцов, а типы данных должны быть совместимыми. Он находит разность двух выборок. По сути, он вычитает набор данных B из набора данных A (A - B), возвращая только уникальные записи, уникальные для первого запроса.

```sql
select country
from customers
except
select country
from suppplires
```

Если использовать EXCEPT ALL, то мы уже  встретим в результатах первого запроса  строки, которых нет во второй, но будут видны именно те строки, которые встречаются наименьшее кол-во раз. Она вычисляет разницу между кол-вом нужных строк первого запроса и кол-вом нужных строк второго запроса.
```sql
select country
from customers
except
select country
from suppplires
--Тут кол-во стран 'USA' = 6 (10-4)

select counrty
from customers
where country = 'USA'
--Тут кол-во стран 10

select counrty
from suooliers
where country = 'USA'
--Тут кол-во стран 4
```


