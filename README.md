### 📊 Projeto LinkeDriven – SQL

Este repositório contém as respostas do Desafio SQL – Projeto LinkeDriven. 

O objetivo é praticar consultas SQL em um banco de dados fictício de uma plataforma de empregos, conectando empresas, usuários e vagas.

## 🛠️ Estrutura do Projeto
- Banco de Dados: PostgreSQL
- Ferramenta utilizada: PGAdmin
- Arquivo principal: linkedriven.sql contendo todas as queries resolvidas
- Número de questões: 20

## Criação do Banco SQL
Para criar o banco de dados, você pode usar o seguinte comando SQL:

```sql
CREATE DATABASE linkedriven;
```

## Script para criação das tabelas do banco
```sql
-- CITIES ----------------------------------------------------------------------- 
CREATE TABLE cities (
	id SERIAL PRIMARY KEY,
	name TEXT
);

INSERT INTO cities (id, name) VALUES 
	(1, 'Belo Horizonte'),
	(2, 'Fortaleza'),
	(3, 'Rio de Janeiro'),
	(4, 'Salvador'),
	(5, 'São Paulo');
	
SELECT pg_catalog.setval('cities_id_seq', 5, true);

-- USERS ------------------------------------------------------------------------
CREATE TABLE users (
	id SERIAL PRIMARY KEY,
	name TEXT,
	email TEXT,
	password TEXT,
	birthdate DATE,
	image_url TEXT,
	city_id INTEGER
);

INSERT INTO users (id, name, email, password, birthdate, image_url, city_id) VALUES
	(1, 'Gabriela', 'gseson0@google.nl', 'L5fLjIAte', '1964-11-08', 'http://dummyimage.com/142x100.png/dddddd/000000', 5),
	(2, 'Susana', 'skeilloh1@berkeley.edu', 'K6RFi7pCkM', '1993-01-01', 'http://dummyimage.com/117x100.png/ff4444/ffffff', 1),
	(3, 'Kelly', 'kbohling2@nydailynews.com', 'ngv4qIjHJh', '1993-04-26', 'http://dummyimage.com/152x100.png/ff4444/ffffff', 2),
	(4, 'Rubens', 'rcantuaf@51.la', 'te3pcy', '1981-04-08', 'http://dummyimage.com/103x100.png/5fa2dd/ffffff', 2),
	(5, 'Eduardo', 'wdundin4@cbsnews.com', 's3C2okBDrpTw', '1960-09-13', 'http://dummyimage.com/134x100.png/cc0000/ffffff', 3),
	(6, 'Roberta', 'bsimonel5@discuz.net', 'x8dFCo8CHQB', '1973-03-07', 'http://dummyimage.com/225x100.png/5fa2dd/ffffff', 4),
	(7, 'Carlos', 'cfilde6@examiner.com', 'R2NC6II0', '1997-04-12', 'http://dummyimage.com/204x100.png/dddddd/000000', 5),
	(8, 'Leila', 'leilaz7@theguardian.com', 'qmtAW1AbBJT', '1993-11-24', 'http://dummyimage.com/155x100.png/ff4444/ffffff', 1),
	(9, 'Amanda', 'chanwright8@statcounter.com', 'AiPbTTLw3cF', '1973-10-06', 'http://dummyimage.com/144x100.png/cc0000/ffffff', 3),
    (10, 'Sérgio', 'sluparti9@spiegel.de', 'XNb30I4', '1983-01-30', 'http://dummyimage.com/200x100.png/ff4444/ffffff', 2);

SELECT pg_catalog.setval('users_id_seq', 10, true);

-- COMPANIES --------------------------------------------------------------------
CREATE TABLE companies (
	id SERIAL PRIMARY KEY, 
	name TEXT, 
	image_url TEXT
);

INSERT INTO companies (id, name, image_url) VALUES 
	(1, 'Carrefour', 'http://dummyimage.com/248x100.png/5fa2dd/ffffff'),
	(2, 'Driven', 'http://dummyimage.com/248x100.png/5fa2dd/ffffff'),
	(3, 'Gogle', 'http://dummyimage.com/118x100.png/dddddd/000000'),
	(4, 'IBM', 'http://dummyimage.com/113x100.png/cc0000/ffffff'),
	(5, 'Microsoft', 'http://dummyimage.com/134x100.png/cc0000/ffffff'),
	(6, 'Nubank', 'http://dummyimage.com/166x100.png/cc0000/ffffff'),
	(7, 'Quinto Andar', 'http://dummyimage.com/214x100.png/5fa2dd/ffffff'),
	(8, 'Responde Aí', 'http://dummyimage.com/192x100.png/dddddd/000000'),
	(9, 'Valve', 'http://dummyimage.com/111x100.png/ff4444/ffffff');
	
SELECT pg_catalog.setval('companies_id_seq', 9, true);

-- COURSES ----------------------------------------------------------------------
CREATE TABLE courses (
	id SERIAL PRIMARY KEY,
	name TEXT
);

INSERT INTO courses (id, name) VALUES 
	(1, 'Administração'),
	(2, 'Ciência da Computação'),
	(3, 'Engenharia de Software'),
	(4, 'Filosofia'),
	(5, 'Marketing');

SELECT pg_catalog.setval('courses_id_seq', 5, true);

-- ROLES ------------------------------------------------------------------------
CREATE TABLE roles (
	id SERIAL PRIMARY KEY,
	name TEXT
);

INSERT INTO roles (id, name) VALUES 
	(1, 'Engenheiro de Software Junior'),
	(2, 'Engenheiro de Software Pleno'),
	(3, 'Engenheiro de Software Sênior'),
	(4, 'Scrum Master'),
	(5, 'CTO');

SELECT pg_catalog.setval('roles_id_seq', 5, true);

-- SCHOOLS ----------------------------------------------------------------------
CREATE TABLE schools (
	id SERIAL PRIMARY KEY,
	name TEXT, 
	image_url TEXT
);

INSERT INTO schools (id, name, image_url) VALUES 
	(1, 'Driven Education', 'http://dummyimage.com/109x100.png/dddddd/000000'),
	(2, 'Universidade de São Paulo', 'http://dummyimage.com/146x100.png/ff4444/ffffff'),
	(3, 'Universidade Federal do Rio de Janeiro', 'http://dummyimage.com/117x100.png/cc0000/ffffff'),
	(4, 'Universidade Estadual de Londrina', 'http://dummyimage.com/161x100.png/ff4444/ffffff'),
	(5, 'Pontífica Universidade Católica', 'http://dummyimage.com/214x100.png/5fa2dd/ffffff');

SELECT pg_catalog.setval('schools_id_seq', 5, true);

-- TESTIMONIALS -----------------------------------------------------------------
CREATE TABLE testimonials (
	id SERIAL PRIMARY KEY,
	writer_id INTEGER, 
	recipient_id INTEGER, 
	message TEXT,
	publication_date DATE
);

INSERT INTO testimonials (id, writer_id, recipient_id, message, publication_date) VALUES 
	(1, 1, 2, 'Adorei trabalhar com a Susana', '2006-07-28'),
	(2, 2, 3, 'Amei trabalhar com a Kelly', '2007-05-20'),
	(3, 3, 4, 'Gostei de trabalhar com o Rubens', '2022-06-18'),
	(4, 4, 5, 'Odiei trabalhar com o Eduardo', '2015-07-28'),
	(5, 5, 6, 'Achei legal trabalhar com a Roberta', '2018-04-05'),
	(6, 6, 7, 'Foi incrível trabalhar com o Carlos', '2017-01-30'),
	(7, 7, 8, 'Não gostei de trabalhar com a Leila', '2016-03-18'),
	(8, 8, 9, 'Prefiro evitar trabalhar com a Amanda', '2003-09-03'),
	(9, 9, 1, 'Bacana trabalhar com a Gabriela', '2009-11-27'),
	(10, 9, 5, 'Foi maneiro trabalhar com o Eduardo', '2012-12-09');

SELECT pg_catalog.setval('testimonials_id_seq', 10, true);

-- EDUCATION --------------------------------------------------------------------
CREATE TABLE educations (
	id SERIAL PRIMARY KEY,
	user_id INTEGER,
	school_id INTEGER,
	course_id INTEGER,
	start_date DATE,
	end_date DATE,
	status TEXT
);

INSERT INTO educations (id, user_id, school_id, course_id, start_date, end_date, status) VALUES 
	(1, 1, 1, 5, '2019-01-12', '2018-08-24', 'finished'),
	(2, 1, 2, 4, '2024-03-05', '2027-07-23', 'ongoing'),
	(3, 2, 3, 3, '2008-08-18', '2010-09-30', 'finished'),
	(4, 2, 5, 1, '2017-06-19', '2020-07-22', 'finished'),
	(5, 3, 4, 2, '2020-07-07', '2022-02-08', 'finished'),
	(6, 5, 5, 1, '2006-08-19', '2010-10-15', 'finished'),
	(7, 5, 1, 2, '2017-03-13', '2018-03-12', 'finished'),
	(8, 5, 1, 3, '2018-03-13', '2019-03-12', 'finished'),
	(9, 5, 2, 4, '2023-01-06', '2029-01-22', 'ongoing'),
	(10, 6, 3, 3, '2014-05-29', '2016-05-29', 'finished'),
	(11, 6, 4, 2, '2020-08-19', '2026-09-05', 'ongoing'),
	(12, 7, 5, 1, '2024-03-14', '2028-12-21', 'ongoing'),
	(13, 7, 1, 5, '2023-10-28', '2030-11-06', 'ongoing'),
	(14, 8, 2, 4, '1998-12-08', '2001-07-07', 'finished'),
	(15, 9, 3, 3, '2024-03-01', '2027-09-05', 'ongoing'),
	(16, 10, 4, 2, '2007-04-04', '2010-08-29', 'finished'),
	(17, 10, 5, 1, '2017-06-19', '2020-07-22', 'finished'),
	(18, 10, 4, 2, '2023-11-11', '2026-12-14', 'ongoing');

SELECT pg_catalog.setval('educations_id_seq', 18, true);

-- EXPERIENCES ------------------------------------------------------------------
CREATE TABLE experiences (
	id SERIAL PRIMARY KEY,
	user_id INTEGER,
	company_id INTEGER,
	role_id INTEGER,
	start_date DATE,
	end_date DATE
);

INSERT INTO experiences (id, user_id, company_id, role_id, start_date, end_date) VALUES 
	(1, 1, 1, 1, '2001-11-18', '2015-04-28'),
	(2, 1, 2, 2, '2015-05-10', '2020-01-17'),
	(3, 1, 3, 3, '2020-06-12', NULL),
	(4, 2, 4, 4, '2015-12-17', '2016-12-17'),
	(5, 2, 5, 5, '2018-08-02', '2022-10-14'),
	(6, 3, 6, 1, '2010-03-03', '2019-12-17'),
	(7, 3, 7, 2, '2020-02-12', NULL),
	(8, 4, 8, 3, '2015-12-28', NULL),
	(9, 5, 9, 4, '2005-05-17', '2008-08-08'),
	(10, 5, 1, 5, '2009-10-12', '2020-01-17'),
	(11, 5, 2, 1, '2020-05-29', '2023-02-20'),
	(12, 5, 3, 2, '2023-03-01', NULL),
	(13, 6, 4, 3, '2010-03-04', '2019-09-18'),
	(14, 6, 5, 4, '2020-12-05', '2024-05-12'),
	(15, 7, 6, 5, '2004-02-10', NULL),
	(16, 9, 7, 1, '2016-08-12', '2019-08-17'),
	(17, 10, 8, 2, '2005-08-10', '2008-07-17'),
	(18, 10, 9, 3, '2008-06-08', '2012-06-19'),
	(19, 10, 1, 4, '2013-04-30', '2018-06-05'),
	(20, 10, 2, 5, '2019-10-09', '2021-08-01'),
	(21, 10, 3, 1, '2021-09-12', NULL);

SELECT pg_catalog.setval('experiences_id_seq', 21, true);

-- JOBS -------------------------------------------------------------------------
CREATE TABLE jobs(
	id SERIAL PRIMARY KEY,
	company_id INTEGER,
	role_id INTEGER,
	description TEXT,
	salary INTEGER,
	active BOOLEAN
);

INSERT INTO jobs (id, company_id, role_id, description, salary, active) VALUES
	(1, 1, 1, 'Lorem ipsum dolor sit amet, consectetur adipiscing elit.', 1000, true),
	(2, 1, 2, 'Vivamus in dolor volutpat, iaculis ex eget, imperdiet quam.', 3000, true),
	(3, 1, 3, 'In sodales gravida mollis.', 6000, false),
	(4, 1, 4, 'Sed ultrices odio sed enim semper, ut finibus nisi vestibulum.', 1500, true),
	(5, 2, 5, 'Mauris eu lorem rhoncus, varius odio et, fringilla diam.', 9000, true),
	(6, 2, 1, 'Vestibulum dolor mi, consequat nec eleifend sed, iaculis eget eros. ', 3200, true),
	(7, 3, 2, 'Aliquam erat volutpat. Quisque ut luctus metus.', 4500, true),
	(8, 3, 3, 'Nullam in justo non mauris elementum dapibus sed quis nisi.', 6500, true),
	(9, 3, 4, 'Phasellus bibendum eros eu ligula posuere convallis.', 1200, true),
	(10, 4, 5, 'Nunc ac pulvinar ligula. Nulla facilisi.', 7500, false),
	(11, 4, 1, 'Vivamus auctor, mauris non feugiat tristique, orci lorem aliquet ex.', 2400, false),
	(12, 5, 2, 'Cras sodales egestas metus vel fermentum.', 4300, true),
	(13, 6, 3, 'Aliquam in ante vel felis rhoncus viverra.', 7000, false),
	(14, 8, 4, 'Nunc posuere odio at mauris viverra lobortis.', 2200, true),
	(15, 8, 5, 'Praesent vulputate faucibus volutpat.', 8700, true),
	(16, 8, 1, 'Donec non consectetur turpis.', 1900, true),
	(17, 8, 2, 'Phasellus accumsan pulvinar gravida. ', 4200, true),
	(18, 9, 3, 'Ut posuere hendrerit pellentesque. Integer ut mauris sem.', 6400, false),
	(19, 9, 4, 'Vivamus efficitur ex in dolor congue, sit amet scelerisque augue malesuada.', 2300, true),
	(20, 9, 5, 'Nulla facilisi. Proin id porttitor leo, eu fermentum erat.', 8100, true);

SELECT pg_catalog.setval('jobs_id_seq', 20, true);

-- APPLICANTS -------------------------------------------------------------------
CREATE TABLE applicants (
	id SERIAL PRIMARY KEY,
	user_id INTEGER,
	job_id INTEGER
);

INSERT INTO applicants (id, user_id, job_id) VALUES 
	(1, 1, 5),
	(2, 1, 1),
	(3, 1, 6),
	(4, 3, 8),
	(5, 3, 7),
	(6, 5, 5),
	(7, 5, 8),
	(8, 6, 15),
	(9, 6, 15),
	(10, 7, 16),
	(11, 7, 20),
	(12, 7, 3),
	(13, 7, 4),
	(14, 10, 6),
	(15, 10, 13),
	(16, 3, 2),
	(17, 8, 2),
	(18, 9, 2),
	(19, 10, 2);

SELECT pg_catalog.setval('applicants_id_seq', 19, true);
```

## 📂 Conteúdo
- linkedriven.sql → Arquivo com as 20 queries resolvidas.
- README.md → Este documento de explicação do projeto.

## 🚀 Como Usar
- Abra o arquivo linkedriven.sql em seu editor SQL favorito (ex: PGAdmin, DBeaver, DataGrip).
- Execute as queries conforme necessário em seu banco de dados PostgreSQL.
- Certifique-se de que as tabelas e dados de exemplo estejam criadas antes de rodar as consultas.

## 📋 Requisitos
- PostgreSQL instalado
- Permissões para executar scripts SQL
- Ferramenta de administração de banco de dados (PGAdmin recomendado)

## 🧩 Estrutura das Queries
O script inclui exemplos de:

- Criação de tabelas
- Inserção de dados
- Consultas (SELECT, JOIN, agregações, subqueries)
- Atualizações e exclusões

## 🤝 Contribuição
Sinta-se à vontade para abrir issues ou enviar pull requests com melhorias ou correções.

## 📄 Licença
Este projeto está sob a licença MIT.
