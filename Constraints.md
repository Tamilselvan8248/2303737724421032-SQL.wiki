CREATE TABLE products ( product_id INT PRIMARY KEY, name VARCHAR(50) NOT NULL, price DECIMAL(10,2) NOT NULL, quantity INT NOT NULL );

INSERT INTO products (product_id, name, price, quantity) VALUES (1, 'Laptop', 899.99, 10), (2, 'Smartphone', 599.99, 20), (3, 'Tablet', 399.99, 15), (4, 'Headphones', 99.99, 30), (5, 'Smartwatch', 199.99, 25);



