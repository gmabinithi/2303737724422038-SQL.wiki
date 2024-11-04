# JOINS

***
-- Create the rental_customers table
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

-- Create the rental_transactions table
CREATE TABLE rental_transactions (
    transaction_id INT PRIMARY KEY, -- Unique identifier for each transaction
    customer_id INT, -- Foreign key referencing rental_customers
    transaction_date DATE NOT NULL, -- Date of the transaction
    amount DECIMAL(10, 2) NOT NULL, -- Amount of the transaction
    FOREIGN KEY (customer_id) REFERENCES rental_customers(customer_id) -- Foreign key constraint
);

-- Insert sample data into rental_transactions
INSERT INTO rental_transactions (transaction_id, customer_id, transaction_date, amount) VALUES 
(1, 1, '2023-10-01', 100.00), 
(2, 2, '2023-10-02', 150.00), 
(3, 3, '2023-10-03', 200.00), 
(4, 4, '2023-10-04', 250.00), 
(5, 5, '2023-10-05', 300.00), 
(6, 6, '2023-10-06', 350.00);

![image](https://github.com/user-attachments/assets/adf981bd-3cf0-48f6-8bef-ade48d712bdf)

#  INNER JOIN
SELECT rc.customer_id, rc.customer_name, rt.transaction_id, rt.amount
FROM rental_customers rc
INNER JOIN rental_transactions rt ON rc.customer_id = rt.customer_id;

![image](https://github.com/user-attachments/assets/d1b88db7-6acf-4070-9e0a-032098e13df2)

#LEFT JOIN

SELECT rc.customer_id, rc.customer_name, rt.transaction_id, rt.amount
FROM rental_customers rc
LEFT JOIN rental_transactions rt ON rc.customer_id = rt.customer_id;

![image](https://github.com/user-attachments/assets/2d7ee76a-0c09-4ff2-8d87-71777c9d8ed1)

# RIGHT JOIN

SELECT rc.customer_id, rc.customer_name, rt.transaction_id, rt.amount
FROM rental _customers rc
RIGHT JOIN rental_transactions rt ON rc.customer_id = rt.customer_id;

![image](https://github.com/user-attachments/assets/be283c05-5f59-438a-a8fc-a0a05b614a71)


