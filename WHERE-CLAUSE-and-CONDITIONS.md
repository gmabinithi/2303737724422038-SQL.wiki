# WHERE CLAUSE and CONDITIONS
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
(6, 6, '2023-10-06', 350.00), 
(7, 7, '2023-10-07', 400.00), 
(8, 8, '2023-10-08', 450.00);

![image](https://github.com/user-attachments/assets/2dd59d03-8352-43df-bdb4-e4858fdba9c0)

# WHERE

SELECT *
FROM rental_customers
WHERE customer_id = 1;

![image](https://github.com/user-attachments/assets/64226c70-37ef-49df-9878-f03d1c16855a)

# AND

SELECT *
FROM rental_transactions
WHERE amount > 150 AND transaction_date = '2023-10-04';

![image](https://github.com/user-attachments/assets/92760237-22de-4d09-89f5-30bf7997fe2e)


# OR

SELECT *
FROM rental_customers
WHERE customer_id = 1 OR customer_id = 3;

![image](https://github.com/user-attachments/assets/b776e82e-8c63-4e14-b77d-012c7ba44cd6)


# IN

SELECT *
FROM rental_customers
WHERE customer_id IN (1, 2, 3);

![image](https://github.com/user-attachments/assets/440c8ac4-252c-4e47-a448-f81e9fd32b95)

# NOT IN

SELECT *
FROM rental_customers
WHERE customer_id NOT IN (1, 2);

![image](https://github.com/user-attachments/assets/d1dd3fba-53e2-46b2-8752-fba1b82073eb)


# LIKE

SELECT *
FROM rental_customers
WHERE customer_name LIKE 'S%';

![image](https://github.com/user-attachments/assets/b43840cf-cb64-4da1-bf13-ff5a9df925e7)


# UPDATE

UPDATE rental_transactions
SET amount = 200.00
WHERE transaction_id = 1;

![image](https://github.com/user-attachments/assets/e0c007b9-c0eb-474b-a7fa-1f4b01ae1cdd)
