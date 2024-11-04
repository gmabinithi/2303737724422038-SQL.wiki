# CREATING TABLE

***
-- Create the rental_customers table
CREATE TABLE rental_customers (
    customer_id INT PRIMARY KEY,                     -- Unique identifier for each customer
    customer_name VARCHAR(50) NOT NULL            -- Name of the customer
);

-- Insert sample data into rental_customers
INSERT INTO rental_customers (customer_id, customer_name) VALUES 
(1, 'Abi'), 
(2, 'Nandhu' ), 
(3, 'Swetha'), 
(4, 'Devadharsini'), 
(5, 'Dharsini'), 
(6, 'Sandhya'), 
(7, 'Sweetha'), 
(8, 'Varsha');

-- Select all data from rental_customers to verify the insert
SELECT * FROM rental_customers;

![image](https://github.com/user-attachments/assets/2521d71d-d8ee-4bdc-acf1-30e799239490)

# EXPLANATION

***
* Table Creation: The rental_customers table is created with fields for:

* customer_id: A unique identifier for each customer (Primary Key).
* customer_name: The name of the customer.
* customer_type: The type of customer, which defaults to 'Regular'.
* Data Insertion: Sample data is inserted into the rental_customers table, including different customers with their respective details.

* Data Retrieval: A SELECT statement retrieves and displays all records from the rental_customers table.