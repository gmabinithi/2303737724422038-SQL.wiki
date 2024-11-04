# SUBQUIERIES, ALL, ANY AND EXISTS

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
(6, 6, '2023-10-06', 350.00), 
(7, 7, '2023-10-07', 400.00), 
(8, 8, '2023-10-08', 450.00);

![image](https://github.com/user-attachments/assets/0f251a3b-b946-4502-9cbe-feffc3821ab8)

# ALL
SELECT customer_name
FROM rental_customers
WHERE customer_id IN (
    SELECT customer_id
    FROM rental_transactions
    WHERE amount > ALL (
        SELECT amount
        FROM rental_transactions
        WHERE customer_id = 1
    )
);


![image](https://github.com/user-attachments/assets/f6210a02-f25a-442e-b9ba-0b751bf63ec8)

# ANY

SELECT customer_name
FROM rental_customers
WHERE customer_id IN (
    SELECT customer_id
    FROM rental_transactions
    WHERE amount > ANY (
        SELECT amount
        FROM rental_transactions
        WHERE customer_id = 1
    )
);

![image](https://github.com/user-attachments/assets/8dc18a84-4469-47e1-8644-4693f91cd2b7)


# EXISTS

SELECT customer_name
FROM rental_customers rc
WHERE EXISTS (
    SELECT 1
    FROM rental_transactions rt
    WHERE rt.customer_id = rc.customer_id
);

![image](https://github.com/user-attachments/assets/6a3e9603-549f-4234-a8b8-ca4bbebc8a59)


# EXPLANATION
ALL: Requires a match with all values returned by the subquery. ANY: Requires a match with at least one value returned by the subquery. EXISTS: Checks for the existence of any records in the subquery that satisfy the condition.