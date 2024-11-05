CREATE TABLE products_copy AS
SELECT * FROM products;

![image](https://github.com/user-attachments/assets/e2f21549-42b6-4930-9294-e1103092888b)

CREATE TABLE products_filtered AS

SELECT product_id, product_name, price
FROM products
WHERE price > 100;

![image](https://github.com/user-attachments/assets/91aa4ee9-f94f-4c7e-b7bb-44ba1c7bb543)
