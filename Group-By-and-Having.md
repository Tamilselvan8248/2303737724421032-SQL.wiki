SELECT category, COUNT(*) AS product_count
FROM products
GROUP BY category
ORDER BY product_count DESC
LIMIT 1;

![image](https://github.com/user-attachments/assets/69ceaf68-dc92-41fd-8971-7d1da14bbeb4)

SELECT category, MAX(price) AS max_price
FROM products
GROUP BY category;

![image](https://github.com/user-attachments/assets/36cab4cc-8fbf-410f-af03-6e6fe2226028)

SELECT category, AVG(price) AS avg_price
FROM products
GROUP BY category
HAVING AVG(price) > 100;

![image](https://github.com/user-attachments/assets/0c611ea2-f9d2-441c-964c-e9281f79e253)

f745de97-58b7-47a0-a344-a6de0e4b94dc)

SELECT category, COUNT(*) AS product_count
FROM products
GROUP BY category
HAVING COUNT(*) < 10;

![image](https://github.com/user-attachments/assets/e6f20e61-be4a-41a4-adb9-c40b30a9ab90)

SELECT category, SUM(quantity) AS total_quantity
FROM products
GROUP BY category;

![image](https://github.com/user-attachments/assets/46981d8d-d68f-4fad-a929-a55cab771dc0)
