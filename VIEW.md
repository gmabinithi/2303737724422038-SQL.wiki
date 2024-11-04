# VIEW
-- Create the rental_customers table CREATE TABLE rental_customers ( customer_id INT PRIMARY KEY, -- Unique identifier for each customer customer_name VARCHAR(50) NOT NULL -- Name of the customer );

-- Insert sample data into rental_customers INSERT INTO rental_customers (customer_id, customer_name) VALUES (1, 'Abi'), (2, 'Nandhu'), (3, 'Swetha'), (4, 'Devadharsini'), (5, 'Dharsini'), (6, 'Sandhya'), (7, 'Sweetha'), (8, 'Varsha');

-- Create the rental_transactions table CREATE TABLE rental_transactions ( transaction_id INT PRIMARY KEY, -- Unique identifier for each transaction customer_id INT, -- Foreign key referencing rental_customers transaction_date DATE NOT NULL, -- Date of the transaction amount DECIMAL(10, 2) NOT NULL, -- Amount of the transaction FOREIGN KEY (customer_id) REFERENCES rental_customers(customer_id) -- Foreign key constraint );

-- Insert sample data into rental_transactions INSERT INTO rental_transactions (transaction_id, customer_id, transaction_date, amount) VALUES (1, 1, '2023-10-01', 100.00), (2, 2, '2023-10-02', 150.00), (3, 3, '2023-10-03', 200.00), (4, 4, '2023-10-04', 250.00), (5, 5, '2023-10-05', 300.00), (6, 6, '2023-10-06', 350.00), (7, 7, '2023-10-07', 400.00), (8, 8, '2023-10-08', 450.00);

![image](https://github.com/user-attachments/assets/3372fa64-af3c-4081-9d05-2e5c518b5de2)

## VIEW
CREATE VIEW customer_spending AS
SELECT rc.customer_id, rc.customer_name, SUM(rt.amount) AS total_spent
FROM rental_customers rc
JOIN rental_transactions rt ON rc.customer_id = rt.customer_id
GROUP BY rc.customer_id, rc.customer_name;

![image](https://github.com/user-attachments/assets/d0389248-20e4-4b83-8fb9-07c6b39ae7ae)

# EXPLANATION

A view is a saved SQL query that presents data from one or more tables as a virtual table, allowing simplified access to specific data without storing it physically.use DROP to delete the view of the table.