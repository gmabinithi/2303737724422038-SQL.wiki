# FUNCTIONS IN SQL

***
CREATE TABLE rental_customers (
    customer_id INT PRIMARY KEY, -- Unique identifier for each customer
    customer_name VARCHAR(50) NOT NULL -- Name of the customer
);

-- Insert sample data into rental_customers
INSERT INTO rental_customers (customer_id, customer_name) VALUES 
(1, 'Abi'), 
(2, 'Nandhu'), 
(3, 'Swetha'), 
(4, 'Devadharsini'), 
(5, 'Dharsini'), 
(6, 'Sandhya'), 
(7, 'Sweetha'), 
(8, 'Varsha');

# AGGREGATE FUNCTION

***
## COUNT

***

SELECT COUNT(*) AS total_customers FROM rental_customers;
![image](https://github.com/user-attachments/assets/c9920cab-3c0d-496f-8aef-37e6f3e5c360)

## SUM

***
SELECT SUM(amount) AS total_amount FROM rental_transactions;

![image](https://github.com/user-attachments/assets/21a48533-ba93-4f1b-bb6f-d0caf0ee0a19)

## AVG

***
SELECT AVG(amount) AS average_amount FROM rental_transactions;

![image](https://github.com/user-attachments/assets/d2c3b0d3-caab-4656-bfca-925f679c70d1)

## MAX AND MIN
SELECT MAX(amount) AS max_amount, MIN(amount) AS min_amount FROM rental_transactions;

![image](https://github.com/user-attachments/assets/8d8a747a-9915-4c50-bafc-22e604f30341)

# STRING FUNCTIONS

***
## UPPER

***
SELECT UPPER(customer_name) AS uppercase_name FROM rental_customers;

![image](https://github.com/user-attachments/assets/30acc313-a37d-4268-83b9-78767be80bde)

## CONCAT

***
SELECT CONCAT(customer_name, ' has made a transaction.') AS transaction_message FROM rental_customers;

![image](https://github.com/user-attachments/assets/6aa0852c-84c6-4735-88f2-c6bcf00be899)

# EXPLANATION
* COUNT(): Returns the total number of rows that match a condition.
* SUM(): Calculates the total sum of a numeric column.
* AVG(): Computes the average value of a numeric column.
* MAX(): Finds the highest value in a column.
* MIN(): Finds the lowest value in a column.
* UPPER(): Converts a string to uppercase.
* CONCAT(): Joins two or more strings into a single string (use || for SQLite).