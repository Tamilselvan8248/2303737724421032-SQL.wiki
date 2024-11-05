SELECT *
FROM products
WHERE price BETWEEN 100 AND 200;

![image](https://github.com/user-attachments/assets/bfd23c25-a9b8-4d54-a52a-91b6e58e6d2b)

SELECT *
FROM products
WHERE quantity <=15;

![image](https://github.com/user-attachments/assets/68a0b8e9-055d-4ec1-b1c5-b68ca692abbf)

SELECT *
FROM products
WHERE (category = 'Electronics' OR category = 'Books') AND price > 50;

![image](https://github.com/user-attachments/assets/92a3c2ee-224e-4a5f-a054-454bda80690e)

SELECT * FROM products
WHERE category IN ('Electronics', 'Books');

![image](https://github.com/user-attachments/assets/c3eda272-28f3-4312-8215-7c2e3d6d5340)

SELECT * FROM products
WHERE category NOT IN ('Electronics', 'Books');

![image](https://github.com/user-attachments/assets/97a8a41d-80dc-40b7-8be4-826d7bc38f7c)

SELECT * FROM products
WHERE (category IN ('Electronics', 'Books')) AND price BETWEEN 100 AND 200;

![image](https://github.com/user-attachments/assets/36bfa0d9-c997-44cb-a0a0-b60f021cf8a9)

ELECT * FROM products
WHERE name LIKE '%Phone%';

![image](https://github.com/user-attachments/assets/5b3b870e-a56a-4810-86ed-dbfb224e7bd0)
