
SELECT product_id, product_name, price
FROM Products_Old
UNION
SELECT product_id, product_name, price
FROM Products_New;

![image](https://github.com/user-attachments/assets/b11a442d-9096-4010-be5f-a674b683ef55)

CREATE VIEW ProductSales AS
SELECT 
    Products.product_name, 
    SUM(Orders.quantity * Products.price) AS total_sales
FROM 
    Products
INNER JOIN 
    Orders ON Products.product_id = Orders.product_id
GROUP BY 
    Products.product_name;

![image](https://github.com/user-attachments/assets/d39d27ba-18f5-49b1-b3b6-93ec3b60e94a)

SELECT Products.product_name, Orders.order_id, Orders.order_date
FROM Products
INNER JOIN Orders ON Products.product_id = Orders.product_id;

![image](https://github.com/user-attachments/assets/562a3cfb-c87f-46bd-b894-bea60e8dee7a)

SELECT product_name
FROM Products
WHERE product_id NOT IN (
    SELECT product_id FROM Orders
);

![image](https://github.com/user-attachments/assets/6fb09c4d-47d4-4bce-8e87-f19416214f1c)
