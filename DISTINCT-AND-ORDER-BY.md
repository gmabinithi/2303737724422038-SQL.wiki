# DISTINCT AND ORDER BY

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

![image](https://github.com/user-attachments/assets/31008f8f-4a79-4bfa-8f3b-6c847d19c902)

# DISTINCT

***

SELECT DISTINCT customer_name FROM rental_customers;

![image](https://github.com/user-attachments/assets/9c70761b-d1e7-44d9-a4e0-a4c08c094ef2)

# ORDER BY

SELECT customer_name FROM rental_customers ORDER BY customer_name;

![image](https://github.com/user-attachments/assets/5559ed97-e953-4ae8-a52b-5ca18aad449e)

# EXPLANATION

***

DISTINCT removes duplicate rows from the result set, while ORDER BY arranges the rows in ascending or descending order based on specified columns.