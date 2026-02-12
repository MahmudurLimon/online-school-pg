#Database Design:

https://app.eraser.io/workspace/KeQoHITd8vuvmEaZA2wu

#Database Table Creation SQL:

create table users (
	id serial primary key,
	name varchar(100),
	email varchar(100),
	password varchar(100),
	role varchar(20),
	createdat timestamp default current_timestamp
)

create table user_profile (
	id serial primary key,
	user_id integer not null,
	bio varchar(5000),
	avatar_url varchar(5000),
	phone varchar(100),
	social varchar(5000),
	createdat timestamp default current_timestamp,
	foreign key(user_id) references users(id)
)

create table courses (
	id serial primary key,
	instructor_id integer not null,
	title varchar(100),
	description varchar(5000),
	price numeric(18,6),
	level varchar(100),
	createdat timestamp default current_timestamp,
	foreign key(instructor_id) references users(id)
)

create table course_modules(
	id serial primary key,
	course_id integer not null,
	title varchar(100),
	order_index varchar(5000),
	createdat timestamp default current_timestamp,
	foreign key(course_id) references courses(id)
)

create table lesson (
	id serial primary key,
	module_id integer not null,
	title varchar(100),
	content_type varchar(100),
	content_url varchar(5000),
	order_index varchar(5000),
	createdat timestamp default current_timestamp,
	foreign key(module_id) references course_modules(id)
)

create table quiz (
	id serial primary key,
	lesson_id integer not null,
	title varchar(100),
	total_marks numeric(18,6),
	foreign key(lesson_id) references lesson(id)
)

create table quiz_questions(
	id serial primary key,
	quiz_id integer not null,
	question varchar(5000),
	option varchar(5000),
	foreign key(quiz_id) references quiz(id)
)

create table quiz_submissin(
	id serial primary key,
	quiz_id integer not null,
	student_id integer not null,
	answers varchar(5000),
	score numeric(18,6),
	submittedat timestamp default current_timestamp,
	foreign key(quiz_id) references quiz(id),
	foreign key(student_id) references users(id)
)