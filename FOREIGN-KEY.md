# FOREIGN KEY
***

-- Create the rental_transactions table with a foreign key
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
(5, 5, '2023-10-05', 300.00);
SELECT rt.transaction_id, rc.customer_name, rt.transaction_date, rt.amount
FROM rental_transactions rt
JOIN rental_customers rc ON rt.customer_id = rc.customer_id;

![image](https://github.com/user-attachments/assets/1d252bf4-e394-46f2-b8c5-b349464ada7d)

# EXPLANATION

A foreign key is a field (or collection of fields) in one table that uniquely identifies a row of another table, establishing a link between the two tables to maintain referential integrity in the database.In your code, the foreign key is used in the EMP table to create a relationship with the project table.