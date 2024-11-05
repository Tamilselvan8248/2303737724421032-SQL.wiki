SELECT name
FROM products
WHERE price = (SELECT MAX(price) FROM products);

![image](https://github.com/user-attachments/assets/09dd6571-8e01-44c2-9ef8-151f9dcfb5f8)

SELECT AVG(price)
FROM products
WHERE category = 'Electronics';

![image](https://github.com/user-attachments/assets/6232cc65-6e49-46c3-bfba-ed4c87e36209)

SELECT SUM(price * quantity_in_stock) AS total_value
FROM products;

![image](https://github.com/user-attachments/assets/32f48919-0a3a-4eb0-b522-d8273093cd13)

SELECT *
FROM products
WHERE product_name LIKE 'Laptop%';

![image](https://github.com/user-attachments/assets/47525780-aca6-4828-aaea-feecef795417)

SELECT *
FROM products
WHERE quantity < 10;

![image](https://github.com/user-attachments/assets/30603cf3-692e-46d1-91ff-d344af3c7b33)

SELECT *
FROM products
ORDER BY price DESC
LIMIT 5;

![image](https://github.com/user-attachments/assets/57d500ca-38c3-46ad-86a2-f06d15b0b58e)

SELECT category, SUM(quantity) AS total_quantity
FROM products
GROUP BY category;

![image](https://github.com/user-attachments/assets/86364539-4ac3-43c4-815d-cc533618393f)

