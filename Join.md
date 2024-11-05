CREATE TABLE Products (
    product_id INT PRIMARY KEY,
    product_name VARCHAR(100),
    price DECIMAL(10,2)
);

CREATE TABLE Orders (
    order_id INT PRIMARY KEY,
    order_date DATE,
    product_id INT,
    FOREIGN KEY (product_id) REFERENCES Products(product_id)
);
INSERT INTO Products (product_id, product_name, price)
VALUES
    (1, 'Laptop', 800.00),
    (2, 'Smartphone', 500.00),
    (3, 'Tablet', 300.00);
    
    INSERT INTO Orders (order_id, order_date, product_id)
VALUES
    (101, '2023-11-05', 1),
    (102, '2023-11-06', 2),
    (103, '2023-11-07', 1),
    (104, '2023-11-08', 3);
SELECT * FROM Products;
SELECT * FROM Orders;

![image](https://github.com/user-attachments/assets/6dfe51f5-c676-4338-b097-d8df1ed2c57a)

# Inner join
SELECT Orders.order_id, Orders.order_date, Products.product_name, Products.price
FROM Orders
INNER JOIN Products ON Orders.product_id = Products.product_id;

![image](https://github.com/user-attachments/assets/e78736ad-c569-4080-9899-0c1d83e44c16)

# Left join
SELECT Orders.order_id, Orders.order_date, Products.product_name, Products.price
FROM Orders
LEFT JOIN Products ON Orders.product_id = Products.product_id;

![image](https://github.com/user-attachments/assets/cb683fec-de14-4260-a18e-834e027ce161)

# Right join
SELECT Orders.order_id, Orders.order_date, Products.product_name, Products.price
FROM Orders
RIGHT JOIN Products ON Orders.product_id = Products.product_id;

![image](https://github.com/user-attachments/assets/cb683fec-de14-4260-a18e-834e027ce161)

# Cross join
SELECT Orders.order_id, Orders.order_date, Products.product_name, Products.price
FROM Orders
CROSS JOIN Products;

![image](https://github.com/user-attachments/assets/55951aaa-7f3d-41d2-a77a-dadb44817b64)
