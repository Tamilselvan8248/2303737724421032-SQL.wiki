CREATE TABLE products (
    product_id INT PRIMARY KEY,
    name VARCHAR(50) NOT NULL,
    price DECIMAL(10,2) NOT NULL,
    quantity INT NOT NULL
);

INSERT INTO products (product_id, name, price, quantity)
VALUES
  (1, 'Laptop', 899.99, 10),
  (2, 'Smartphone', 599.99, 20),
  (3, 'Tablet', 399.99, 15),
  (4, 'Headphones', 99.99, 30),
  (5, 'Smartwatch', 199.99, 25);

![image](https://github.com/user-attachments/assets/d6c55473-e890-4981-a8a5-13c455a3f74e)

DROP TABLE products;

![Screenshot 2024-11-05 130359](https://github.com/user-attachments/assets/18fc2f54-b1aa-481d-9bfb-0208f4986fb4)


ALTER TABLE products
ADD COLUMN category VARCHAR(30);

![Screenshot 2024-11-05 130532](https://github.com/user-attachments/assets/9493857c-abe7-4c8f-abb0-028274469b9a)


UPDATE products
SET category = 'Electronics'
WHERE product_id IN (1, 2, 3, 4, 5);

![image](https://github.com/user-attachments/assets/cec91700-218e-448d-bd69-40857a3e4754)

SELECT * FROM products;

![image](https://github.com/user-attachments/assets/d96bab67-bb04-4f2b-a940-ed6ac92a0251)

SELECT product_id, name, price
FROM products;

![image](https://github.com/user-attachments/assets/6f2005a1-bbd2-40b4-8758-5244c2030d4f)
