# GROUP BY AND HAVING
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

-- Select all data from rental_customers to verify the insert
SELECT * FROM rental_customers;

![image](https://github.com/user-attachments/assets/aae70c56-27f2-4612-baed-442a9175219e)

# GROUP BY
SELECT customer_id, SUM(amount) AS total_spent
FROM rental_transactions
GROUP BY customer_id;

![image](https://github.com/user-attachments/assets/bb3492c4-d44c-4067-b78b-ee19c6b280b3)

# HAVING
SELECT customer_id, SUM(amount) AS total_spent
FROM rental_transactions
GROUP BY customer_id
HAVING SUM(amount) > 200;

![image](https://github.com/user-attachments/assets/cd925a3c-45a9-4d4a-b911-579d4b3955ff)

# EXPLANATION
GROUP BY organizes rows into groups based on a column, while HAVING filters those groups based on an aggregate condition.



