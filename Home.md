Welcome to the SQL_learn wiki!
# Создание таблицы
## PostgreSQL 10
```
create table t (
  id integer primary key generated always as identity
);
```
## MySQL
```
CREATE TABLE book (
    book_id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(50),
    author VARCHAR(30),
    price DECIMAL(8, 2),
    amount INT
);
```

# Добавление данных в таблицу
```
INSERT INTO book (title, author, price, amount)
VALUES ('Мастер и Маргарита', 'Булгаков М.А.', 670.99, 3);
-- Если не указать какое-то поле, оно будет заполнено значением NULL
```
