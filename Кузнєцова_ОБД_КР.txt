-- очистка старих таблиць і типів
DROP TABLE IF EXISTS project CASCADE;
DROP TABLE IF EXISTS tasks CASCADE;
DROP TABLE IF EXISTS comments_ CASCADE;
DROP TABLE IF EXISTS team_member CASCADE;
DROP TABLE IF EXISTS assignment_ CASCADE;

DROP TYPE IF EXISTS role_status CASCADE;
DROP TYPE IF EXISTS task_status CASCADE;

create table if not exists project
(
	project_id serial PRIMARY KEY,
    project_name varchar(32) NOT NULL,
	project_description text,
	start_date date NOT NULL,
	end_date date NOT NULL	
);

DO $$
BEGIN
  IF NOT EXISTS (SELECT 1 FROM pg_type WHERE typname = 'task_status') THEN
        create type task_status as enum ('дійсне','закрите','відкладене','заплановане');
    END IF;
END$$;

create table if not exists tasks
(
	task_id serial PRIMARY KEY,
    task_name varchar(32) NOT NULL,
	task_description text,
	priority int NOT NULL,
	status task_status,
	start_date date NOT NULL,
	end_date date NOT NULL,
	project_ int references project (project_id)
);

create table if not exists comments_
(
	comment_id serial PRIMARY KEY,
	task int references tasks(task_id),
	comment_ text NOT NULL,
	time_ TIMESTAMP
);

DO $$
BEGIN
  IF NOT EXISTS (SELECT 1 FROM pg_type WHERE typname = 'role_status') THEN
        create type role_status as enum ('керівник','програміст','художник','UI-UX дизайнер', 'game-дизайнер');
    END IF;
END$$;

create table if not exists team_member
(
	member_id serial PRIMARY KEY,
    member_name varchar(128) NOT NULL,
	role_ role_status,
	email varchar(128) CHECK (email LIKE '%@%') NOT NULL
);

create table if not exists assignment_
(
	worker int references team_member(member_id),
	task int references tasks(task_id),
	primary key(worker, task)
);

--INSERT запити

INSERT INTO project(project_id,project_name,project_description,start_date,end_date)
VALUES (1, 'game1', '2d platformer', '2025-12-15', '2026-10-15'),
		(2, 'university_website', 'site with all information about university', '2026-01-10', '2026-07-10');
		
INSERT INTO tasks(task_id,task_name,task_description,priority,status,start_date,end_date,project_)
VALUES (1, 'assets_create', 'create all 2d sprites, icons, backgrounds for game', 1,'закрите','2025-12-15','2026-03-15', 1),
		(2, 'game_design', 'create menus in figma and game engine', 2, 'дійсне', '2026-03-15', '2026-04-15', 1),
		(3, 'game_design', 'create levels in game engine', 3, 'заплановане', '2026-04-15', '2026-07-15', 1),
		(4, 'coding', 'writting scripts for game', 4, 'заплановане', '2026-07-15', '2026-10-15', 1),
		(5, 'design', 'ui-ux design in figma', 1, 'дійсне', '2026-01-10','2026-07-10', 2),
		(6, 'coding', 'writting web site om html, css, javascript', 2, 'заплановане', '2026-04-10', '2026-07-10', 2);

INSERT INTO comments_(comment_id,task,comment_,time_)
VALUES  (1, 2, 'change buttton allocation', '2026-02-10 14:30:00'),
		(2, 4,  'change color palette', '2026-07-30 12:45:00');

INSERT INTO team_member(member_id,member_name,role_,email)
VALUES (1, 'Іван Сіренко', 'програміст', 'ivan.sirenko@email.com'),
		(2, 'Марія Черненко', 'керівник', 'maria.chernenko@email.com'),
		(3, 'Олександр Волков', 'художник', 'oleksandr.volkov@email.com'),
		(4, 'Наталія Яковенко', 'UI-UX дизайнер', 'natalia.yakovenko@email.com'),
		(5, 'Віктор Журенко', 'game-дизайнер', 'viktor.zhurenko@email.com');

INSERT INTO assignment_(worker,task)
VALUES  (1, 4),
		(1, 6),
		(3, 1),
		(3, 2),
		(3, 5),
		(4, 2),
		(4, 5),
		(5, 3);

--2 UPDATE запити до будь-яких таблиць

--зміна назви проєкту
--UPDATE project
--SET project_name='game_platformer'
--WHERE project_id =1;

--зміна опису задачі
--UPDATE tasks
--SET task_description = 'create responsive pages and improve website layout'
--WHERE task_id =6;

--2 DELETE запити з будь-яких таблиць

--видалити коментарі до задач 2 і 5
--DELETE FROM comments_
--WHERE task =2 OR task=5;

--видалити всі призначені задачі для працівника з id = 3
--DELETE FROM assignment_
--WHERE worker=3;

--2 прості SELECT:

-- знайти всі задачі, призначені конкретному користувачу (користувач з id = 4)
SELECT *
FROM assignment_
WHERE worker = 4;

-- знайти список усіх задач проєкту з певним статусом (задачі проєкту 1 зі статусом 'заплановане')
SELECT *
FROM tasks
WHERE project_=1 AND status='заплановане'

--OLAP запити
--Обчислити середній час виконання задачі за пріоритетом
SELECT priority, ROUND(AVG(end_date - start_date), 2) as duration
FROM tasks
GROUP BY priority
ORDER BY priority;

--Знайти користувачів з найбільшою кількістю завершених задач цього місяця
SELECT tm.member_name, COUNT(a.task)
FROM assignment_ a
	left join team_member tm ON a.worker=tm.member_id
	left join tasks t ON a.task=t.task_id 
WHERE t.status='закрите' 
	AND t.end_date >= date_trunc('month', CURRENT_DATE)
	AND t.end_date < date_trunc('month', CURRENT_DATE) + INTERVAL '1 month'
GROUP BY tm.member_name
ORDER BY COUNT(a.task) DESC
LIMIT 1;

-- Ранжувати проекти за відсотком завершення (віконні функції)
SELECT p.project_name,
		COUNT(*) FILTER (WHERE status = 'закрите') AS closed_tasks,
		COUNT(*) AS all_tasks,
		COUNT(*) FILTER (WHERE status = 'закрите') *100 /COUNT(*)  as gdhdfgh,
		DENSE_RANK() OVER (ORDER BY COUNT(*) FILTER (WHERE status = 'закрите') *100 /COUNT(*) DESC) AS rank_
FROM tasks t
	left join project p ON t.project_=p.project_id
GROUP BY p.project_name;

-- Визначити задачі з простроченим терміном, які досі не завершені (без CTE)
SELECT task_name
FROM tasks
WHERE end_date<CURRENT_DATE AND NOT (status ='закрите');

-- Визначити задачі з простроченим терміном, які досі не завершені (CTE)
WITH overdue_task AS (
	SELECT *
	FROM tasks
	WHERE end_date<CURRENT_DATE
)
SELECT task_name
FROM overdue_task
WHERE NOT (status ='закрите');