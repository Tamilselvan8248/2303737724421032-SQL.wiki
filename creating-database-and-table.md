CREATE DATABASE my_library;
USE my_library

CREATE TABLE books (
    book_id INT PRIMARY KEY AUTO_INCREMENT,
    title VARCHAR(100) NOT NULL,
    author VARCHAR(50) NOT NULL,
    genre VARCHAR(30),
    publication_year INT,
    price DECIMAL(10,2)
);

INSERT INTO books (title, author, genre, publication_year, price)
VALUES
('To Kill a Mockingbird', 'Harper Lee', 'Fiction', 1960, 12.99),
('Pride and Prejudice', 'Jane Austen', 'Romance', 1813, 9.99),
('The Lord of the Rings', 'J.R.R. Tolkien', 'Fantasy', 1954, 19.99),
('1984', 'George Orwell', 'Dystopian', 1949, 11.99),
('The Catcher in the Rye', 'J.D. Salinger', 'Coming-of-age', 1951, 10.99);
 
![Screenshot 2024-11-04 185500](https://github.com/user-attachments/assets/36bce12d-2168-485e-bf10-449de16993b5)
