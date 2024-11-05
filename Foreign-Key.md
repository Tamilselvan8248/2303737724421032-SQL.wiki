CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    product_name VARCHAR(100) NOT NULL,
    category_id INT,
    price DECIMAL(10,2) NOT NULL,
    FOREIGN KEY (category_id) REFERENCES categories(category_id)
);

CREATE TABLE categories (
    category_id INT PRIMARY KEY,
    category_name VARCHAR(50)
);

INSERT INTO categories (category_name)
VALUES
    ('Electronics'),
    ('Books'),
    ('Clothing');

![image](https://github.com/user-attachments/assets/4b98c11f-0621-4853-b245-9d5dae89185c)

