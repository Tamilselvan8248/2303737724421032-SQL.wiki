SELECT Products.product_name, Orders.order_id, Orders.order_date
FROM Products
INNER JOIN Orders ON Products.product_id = Orders.product_id;

![image](https://github.com/user-attachments/assets/f12e5a84-480a-4c53-bac2-4000ff12a9fa)


SELECT product_name
FROM Products
WHERE product_id NOT IN (
    SELECT product_id FROM Orders
);

![image](https://github.com/user-attachments/assets/7ae10c1b-c717-4859-99e3-fcaa6a0ec9d7)

SELECT Products.product_name, SUM(Orders.quantity * Products.price) AS total_sales
FROM Products
INNER JOIN Orders ON Products.product_id = Orders.product_id
GROUP BY Products.product_name;

![image](https://github.com/user-attachments/assets/68f3269c-36d6-4df2-a87e-0049dae08df2)

