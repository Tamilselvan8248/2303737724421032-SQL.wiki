SELECT * FROM products
WHERE created_at BETWEEN '2024-11-01' AND '2024-11-05';

![image](https://github.com/user-attachments/assets/a8df4ee8-e222-42ca-938a-b380e3add735)

SELECT *
FROM products
WHERE YEAR(created_at) = 2024
  AND MONTH(created_at) = 11;

![image](https://github.com/user-attachments/assets/834a08e8-1425-4763-b78f-f8b8ff7388fc)

SELECT *
FROM products
WHERE DAYNAME(created_at) = 'Monday';

![image](https://github.com/user-attachments/assets/31238f65-aaab-45db-9036-277bee806510)
