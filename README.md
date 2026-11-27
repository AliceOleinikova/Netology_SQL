# Netology_SQL

## ДЗ1
--Задание №1
SELECT title, special_features
FROM film
WHERE 'Behind the Scenes' = ANY(special_features);

SELECT title, special_features
FROM film
WHERE special_features @> ARRAY['Behind the Scenes']::text[];

SELECT title, special_features
FROM film
WHERE array_position(special_features, 'Behind the Scenes') IS NOT NULL;

--Задание №2
SELECT payment_id, amount, payment_date
FROM payment
WHERE payment_date >= '2005-06-17'
  AND payment_date < '2005-06-20'   
  AND amount > 1.00
ORDER BY payment_date

--Задание №3
select customer_id, count (amount) as total_amount
from payment 
group by customer_id 
order by total_amount desc 
limit 5

--Задание №4
SELECT 
    customer_id,
    COALESCE(
        jsonb_array_length(preferences -> 'profile' -> 'favorite_genres'),
        0
    ) AS genre_count
FROM customer

--Задание №5
SELECT COUNT(*)
FROM customer
WHERE preferences -> 'notifications' ->> 'email' = 'false'

--Задание №6
select customer_id,
    DATE_TRUNC('month', payment_date)::date AS month,
    SUM(amount) AS total_amount
FROM payment
GROUP BY customer_id, DATE_TRUNC('month', payment_date)::date
ORDER BY customer_id, month

--Задание №7
select staff_id, sum(amount)
from payment 
group by staff_id

--Задание №8
 select customer_id, 
 	round(avg(extract(epoch from (return_date-rental_date))/(60*60*24))::numeric, 2) as avg_rental_time
 from rental
 group by customer_id
 order by avg_rental_time desc

##ДЗ2
--Задание 1. 

 CREATE TABLE language_2 (
    id   integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name varchar(100) NOT NULL UNIQUE
)

CREATE TABLE ethnicity (
    id   integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name varchar(100) NOT NULL UNIQUE
)

CREATE TABLE country_2 (
    id   integer GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name varchar(100) NOT NULL UNIQUE
)

CREATE TABLE language_ethnicity (
    language_id  integer NOT NULL
                 REFERENCES language_2(id) ON DELETE CASCADE,
    ethnicity_id integer NOT NULL
                 REFERENCES ethnicity(id) ON DELETE CASCADE,
    PRIMARY KEY (language_id, ethnicity_id)
)

CREATE TABLE ethnicity_country (
    ethnicity_id integer NOT NULL
                 REFERENCES ethnicity(id) ON DELETE CASCADE,
    country_id   integer NOT NULL
                 REFERENCES country_2(id) ON DELETE CASCADE,
    PRIMARY KEY (ethnicity_id, country_id)
)

INSERT INTO language_2 (name) VALUES
    ('английский'),
    ('французский'),
    ('немецкий'),
    ('русский'),
    ('испанский')

INSERT INTO ethnicity (name) VALUES
    ('англосаксы'),
    ('французы'),
    ('немцы'),
    ('славяне'),
    ('испанцы')

INSERT INTO country_2 (name) VALUES
    ('Великобритания'),
    ('Франция'),
    ('Германия'),
    ('Россия'),
    ('Испания')

INSERT INTO language_ethnicity (language_id, ethnicity_id) VALUES
    ((SELECT id FROM language_2  WHERE name = 'английский'),
     (SELECT id FROM ethnicity WHERE name = 'англосаксы')),
    ((SELECT id FROM language_2  WHERE name = 'французский'),
     (SELECT id FROM ethnicity WHERE name = 'французы')),
    ((SELECT id FROM language_2  WHERE name = 'немецкий'),
     (SELECT id FROM ethnicity WHERE name = 'немцы')),
    ((SELECT id FROM language_2  WHERE name = 'русский'),
     (SELECT id FROM ethnicity WHERE name = 'славяне')),
    ((SELECT id FROM language_2  WHERE name = 'испанский'),
     (SELECT id FROM ethnicity WHERE name = 'испанцы'))

INSERT INTO ethnicity_country (ethnicity_id, country_id) VALUES
    ((SELECT id FROM ethnicity WHERE name = 'англосаксы'),
     (SELECT id FROM country_2   WHERE name = 'Великобритания')),
    ((SELECT id FROM ethnicity WHERE name = 'французы'),
     (SELECT id FROM country_2   WHERE name = 'Франция')),
    ((SELECT id FROM ethnicity WHERE name = 'немцы'),
     (SELECT id FROM country_2   WHERE name = 'Германия')),
    ((SELECT id FROM ethnicity WHERE name = 'славяне'),
     (SELECT id FROM country_2   WHERE name = 'Россия')),
    ((SELECT id FROM ethnicity WHERE name = 'испанцы'),
     (SELECT id FROM country_2   WHERE name = 'Испания'));

--Дополнительная часть:
--Задание 1. 
create table film_new 
	(film_name varchar(255) not null,
	film_year integer check (film_year>0),
	film_rental_rate numeric(4,2) default (0.99),
	film_duration integer not null check (film_duration>0))

--Задание 2.
film_name — array[The Shawshank Redemption, The Green Mile, Back to the Future, Forrest Gump, Schindler’s List];
film_year — array[1994, 1999, 1985, 1994, 1993];
film_rental_rate — array[2.99, 0.99, 1.99, 2.99, 3.99];
film_duration — array[142, 189, 116, 142, 195].

insert into film_new (film_name, film_year, film_rental_rate, film_duration)
select *
from unnest 
	(array ['The Shawshank Redemption', 'The Green Mile', 'Back to the Future', 'Forrest Gump', 'Schindler’s List'],
	array[1994, 1999, 1985, 1994, 1993],
	array[2.99, 0.99, 1.99, 2.99, 3.99],
	array[142, 189, 116, 142, 195])
		as t(film_name, film_year, film_rental_rate, film_duration)

--Задание 3. 
update film_new
set film_rental_rate = film_rental_rate+1.41

--Задание 4. -
delete from film_new 
where film_name = 'Back to the Future'

--Задание 5. 
insert into film_new (film_name, film_year, film_rental_rate, film_duration)
values ('Interstellar', 2014, 8.69, 169)

--Задание 6. 
select *, round((film_duration/60.0),1)
from film_new

--Задание 7. 
drop table film_new

 ##ДЗ 3
 --Задание №1.1
select *
from (select *, row_number() over (partition by staff_id order by payment_date) as rn 
		from payment) 
where rn = 1

--Задание №1.2
select p.*
from payment p
inner join (select staff_id, Min(payment_date) as first_payment_date
			from payment 
			group by staff_id) as first_sale 
		on p.staff_id = first_sale.staff_id and p.payment_date = first_sale.first_payment_date

--Задание №1.3
select distinct on (staff_id) *
from payment 
order by staff_id, payment_date

--Задание №2
with films_bhs as (select film_id 
					from film
					where 'Behind the Scenes' = any (special_features)) 
select c.last_name || ' ' || c.first_name as customer_name,
		COUNT (r.rental_id) as rented_film_count
from customer c
join rental r on r.customer_id = c.customer_id
join inventory i on i.inventory_id = r.inventory_id
join films_bhs f on f.film_id = i.film_id
group by c.customer_id
order by rented_film_count desc, customer_name

--Задание №3
select c.last_name || ' ' || c.first_name as customer_name,
		COUNT (r.rental_id) as rented_film_count
from customer c
join rental r on r.customer_id = c.customer_id
join inventory i on i.inventory_id = r.inventory_id
join (select film_id 
	from film
	where 'Behind the Scenes' = any (special_features)) as f  on f.film_id = i.film_id
group by c.customer_id
order by rented_film_count desc, customer_name

--Задание №4
create materialized view customer_bts_rentals as
(select c.last_name || ' ' || c.first_name as customer_name,
		COUNT (r.rental_id) as rented_film_count
from customer c
join rental r on r.customer_id = c.customer_id
join inventory i on i.inventory_id = r.inventory_id
join (select film_id 
	from film
	where 'Behind the Scenes' = any (special_features)) as f  on f.film_id = i.film_id
group by c.customer_id
order by rented_film_count desc, customer_name)

refresh materialized view customer_bts_rentals

--Задание №5
--1.какой вариант вычислений затрачивает меньше ресурсов системы: из задания 1.1, 1.2 или 1.3. --- 
-- -- меньше ресурсов во 2 варианте

-- 2421.93 || 10
explain analyze 
select *
from (select *, row_number() over (partition by staff_id order by payment_date) as rn 
		from payment) 
where rn = 1

-- 899.85 || 5
explain analyze 
select p.*
from payment p
inner join (select staff_id, Min(payment_date) as first_payment_date
			from payment 
			group by staff_id) as first_sale 
		on p.staff_id = first_sale.staff_id and p.payment_date = first_sale.first_payment_date

 -- 1873.03 || 16
explain analyze		
select distinct on (staff_id) *
from payment 
order by staff_id, payment_date


 --2.какой вариант вычислений затрачивает меньше ресурсов системы:с использованием CTE из 2 задания или с использованием подзапроса из 3 задания.
-- одинаково
-- 402.45 || 2.5	
explain analyze 
with films_bhs as (select film_id 
					from film
					where 'Behind the Scenes' = any (special_features)) 
select c.last_name || ' ' || c.first_name as customer_name,
		COUNT (r.rental_id) as rented_film_count
from customer c
join rental r on r.customer_id = c.customer_id
join inventory i on i.inventory_id = r.inventory_id
join films_bhs f on f.film_id = i.film_id
group by c.customer_id, c.last_name, c.first_name
order by rented_film_count desc, customer_name	

-- 402.45 || 3.1
explain analyze 
select c.last_name || ' ' || c.first_name as customer_name,
		COUNT (r.rental_id) as rented_film_count
from customer c
join rental r on r.customer_id = c.customer_id
join inventory i on i.inventory_id = r.inventory_id
join (select film_id 
	from film
	where 'Behind the Scenes' = any (special_features)) as f  on f.film_id = i.film_id
group by c.customer_id, c.last_name, c.first_name
order by rented_film_count desc, customer_name

## ДЗ 4
 --Задание №1
Сделайте запрос к таблице payment и с помощью оконных функций добавьте вычисляемые колонки согласно условиям:
1.1 Пронумеруйте все платежи от 1 до N по дате платежа
1.2 Пронумеруйте платежи для каждого покупателя, сортировка платежей должна быть по дате платежа
1.3 Посчитайте нарастающим итогом сумму всех платежей для каждого покупателя, сортировка должна быть 
сперва по дате платежа, а затем по размеру платежа от наименьшей к большей
1.4 Пронумеруйте платежи для каждого покупателя по размеру платежа от наибольшего к меньшему так, 
чтобы платежи с одинаковым значением имели одинаковое значение номера.
В результирующей таблице должны быть следующие столбцы: Идентификатор платежа, дата платежа, 
идентификатор пользователя, размер платежа, 4 столбца с результатами оконных функций.

select payment_id, payment_date, customer_id, amount, 
		row_number () over (order by payment_date) as "1", 
		row_number () over (partition by customer_id order by payment_date) as "2",
		SUM (amount) over ( partition by customer_id order by payment_date, amount) as "3",
		rank () over (partition by customer_id order by  amount desc) as "4"
from payment 
order by customer_id, payment_date


Задание №2
С помощью оконной функции выведите для каждого покупателя стоимость платежа и стоимость платежа
из предыдущей строки со значением по умолчанию 0.0 с сортировкой по дате платежа.
В результирующей таблице должны быть следующие столбцы: Идентификатор платежа, дата платежа, 
идентификатор пользователя, текущий размер платежа, размер платежа из предыдущей строки.

SELECT payment_id, payment_date, customer_id, amount, 
	LAG(amount, 1, 0.0) OVER (PARTITION BY customer_id ORDER BY payment_date)
FROM payment
ORDER BY customer_id, payment_date

Задание №3
С помощью оконной функции определите, на сколько каждый следующий платеж покупателя больше или меньше текущего.
В результирующей таблице должны быть следующие столбцы: Идентификатор платежа, дата платежа,
идентификатор пользователя, текущий размер платежа, следующий размер платежа, разница между текущим
и следующим платежами.

select payment_id, payment_date, customer_id, amount, 
	lead (amount, 1) over (partition by customer_id order by payment_date) as NP, 
	(lead (amount, 1) over (partition by customer_id order by payment_date) - amount) as diff
from payment 
order by customer_id, payment_date


Задание №4
С помощью оконной функции для каждого покупателя выведите данные о его последней оплате аренды.
В результирующей таблице должны быть следующие столбцы: Все столбцы из таблицы с платежами.

select *
from (select *, row_number () over (partition by customer_id order by payment_date desc) as rn
		from payment)
where rn = 1

Задание №5
Одним запросом ответить на два вопроса: в какой из месяцев было получено платежей на наибольшую сумму?
На какую сумму по отношению к предыдущему месяцу было сдано в аренду больше/меньше фильмов.
Обязательное условие для выполнения задания: Таблица payment должна быть использована строго один раз. 
Если в топ 1 попадает несколько месяцев, в результате должны быть все месяцы, попавшие в топ 1. 
Топ 1 месяц получать через оконную функцию.
В результирующей таблице должны быть следующие столбцы: Значение месяца, 
сумма за месяц, сумма за предыдущий месяц, разница между суммами.

 select month,MONTH_SUM, prev_month_sum, diff
from 	
 (select date_trunc('month', payment_date)::date as month, 
 		SUM(AMOUNT) as MONTH_SUM,
 		lag (sum(amount)) over (order by date_trunc('month', payment_date)::date) as prev_month_sum,
 		SUM(AMOUNT)-lag (sum(amount)) over (order by date_trunc('month', payment_date)::date) as diff,
 		rank() over (order by SUM(AMOUNT) desc ) as rnk
 	from payment
	group by date_trunc('month', payment_date)) as t
where rnk = 1
order by month


## итоговое 

--1. Получите количество проектов, подписанных в 2023 году. В результат вывести одно значение количества.
select count (project_id)
from project
where date_part('year', sign_date) = 2023

--2. Получите общий возраст сотрудников в первый день их работы, которые были наняты в 2022 году. 
--Результат вывести одним значением в виде “… years … month … days”. 
--Использование более 2-х функций для работы с типом данных дата и время будет являться ошибкой.

SELECT TO_CHAR(SUM(AGE(e.hire_date, p.birthdate)), 'YY "years" MM "month" DD "days"') AS total_age
FROM employee e
JOIN person p
    ON e.person_id = p.person_id
WHERE EXTRACT(YEAR FROM e.hire_date) = 2022

--3.Получите сотрудников, у которого фамилия начинается на М, всего в фамилии 8 букв и который работает дольше других.
--Если таких сотрудников несколько, выведите одного случайного.
--В результат выведите два столбца, в первом должны быть имя и фамилия через пробел, во втором дата найма.
--Использование агрегатных или оконных функций будет являться ошибкой.

select p.first_name || ' ' || p.last_name, e.hire_date 
from employee e 
join person p on p.person_id = e.person_id
where p.last_name like 'М%'
	and CHAR_LENGTH(p.last_name)= 8 
	and e.dismissal_date is null
order by e.hire_date , random()
limit 1

--4.Получите среднее значение полных лет сотрудников в их последний день работы среди сотрудников,
--которые были уволены и не задействованы в проектах. В результат вывести одно среднее значение. 
--Если подходящих сотрудников нет, вывести 0.

select coalesce(avg(extract(year from age (e.dismissal_date, p.birthdate))), 0)
from employee e 
join person p on p.person_id = e.person_id
where dismissal_date is not null 
		and not exists
			(select 1
      		from project pr
      		where e.employee_id = ANY(pr.employees_id) or e.employee_id = pr.project_manager_id)

--5.Чему равна сумма полученных платежей от контрагентов из Жуковский, Россия.
--В результат вывести одно значение суммы.

select sum(p_p.amount)
from project_payment p_p
join project p on p.project_id = p_p.project_id
join customer cu on cu.customer_id = p.customer_id 
join address a on a.address_id = cu.address_id 
join city on city.city_id = a.city_id
join country co on co.country_id = city.country_id
where co.country_name = 'Россия' and city.city_name = 'Жуковский' and p_p.fact_transaction_timestamp is not null

--6. Пусть руководитель проекта получает премию в 1% от стоимости завершенных проектов.
--Если взять завершенные проекты, какой руководитель проекта получит самый большой бонус?
--Если таких руководителей несколько, предусмотреть вывод всех.
--В результат нужно вывести идентификатор руководителя проекта, его ФИО и размер бонуса.
--Каждая таблица должна быть использована не более 1 раза.

select project_manager_id,full_fio, bonus
from 
	(select pr.project_manager_id, p.full_fio, 0.01*sum(pr.project_cost) as bonus,
		MAX(SUM(pr.project_cost) * 0.01) OVER () AS max_bonus
	from  project pr
	join employee e on e.employee_id = pr.project_manager_id
	join person p on p.person_id = e.person_id 
	where pr.status = 'Завершен'
	group by pr.project_manager_id,  p.full_fio
	order by bonus desc) as t
where bonus = max_bonus

--7.Получите накопительный итог планируемых авансовых платежей на каждый месяц в отдельности.
--Выведите в результат те даты планируемых платежей, которые идут после преодаления накопительной
--СУммой значения в 30 000 000

with t as 
	(select plan_payment_date, amount, 
		sum(amount) over (partition by date_trunc('month', plan_payment_date) order by plan_payment_date
		range between unbounded preceding and current row) as running_total
	from project_payment
	where payment_type = 'Авансовый')
select min(plan_payment_date), running_total
FROM t
WHERE running_total > 30000000
group by date_trunc('month', plan_payment_date) , t.plan_payment_date, t.running_total
ORDER BY plan_payment_date

--8.Используя рекурсию посчитайте сумму фактических окладов сотрудников из структурного подразделения
-- id равным 17 и всех дочерних подразделений.
--В результат вывести одно значение суммы.

with recursive units as (
    select unit_id
    from company_structure
    where unit_id = 17

    union all

    select cs.unit_id
    from company_structure cs
    join units u
        on cs.parent_id = u.unit_id
)
select sum(ep.salary) as total_salary
from units u
join position p
    on p.unit_id = u.unit_id
join employee_position ep
    on ep.position_id = p.position_id

/*9.Создайте материализованное представление, которое будет хранить отчет следующей структуры:
идентификатор проекта
название проекта
дата последней фактической оплаты по проекту
размер последней фактической оплаты
ФИО руководителей проектов
Названия контрагентов
В виде строки названия типов работ по каждому контрагенту*/

create materialized view project_report as
select  p.project_id,
    	p.project_name,
    	last_pay.fact_transaction_timestamp as last_payment_date,
    	last_pay.amount as last_payment_amount,
    	per.full_fio as project_manager_fio,
    	c.customer_name,
    	string_agg(distinct tow.type_of_work_name, ', ' order by tow.type_of_work_name) as work_types
from project p
join customer c on p.customer_id = c.customer_id
join employee e on p.project_manager_id = e.employee_id
join person per on e.person_id = per.person_id
left join customer_type_of_work ctow on c.customer_id = ctow.customer_id
left join type_of_work tow on ctow.type_of_work_id = tow.type_of_work_id
left join lateral (select pp.amount, pp.fact_transaction_timestamp
    				from project_payment pp
    				where pp.project_id = p.project_id and pp.fact_transaction_timestamp is not null
    				order by pp.fact_transaction_timestamp desc
    				limit 1) last_pay on true
group by p.project_id,
    	p.project_name,
    	last_pay.fact_transaction_timestamp,
    	last_pay.amount,
    	per.full_fio,
    	c.customer_name
    
    
 select *
 from project_report
