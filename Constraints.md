-- Create the rental_properties table
CREATE TABLE rental_properties (
    property_id INT PRIMARY KEY,
    address VARCHAR(100) NOT NULL,
    property_type VARCHAR(30) NOT NULL,
    rental_price INT NOT NULL,
    availability_status VARCHAR(20) DEFAULT 'available'
);

-- Insert sample data into rental_properties
INSERT INTO rental_properties (property_id, address, property_type, rental_price, availability_status) VALUES 
(1, '123 Main St, Springfield', 'Apartment', 1200, 'available'),
(2, '456 Elm St, Springfield', 'House', 1800, 'rented'),
(3, '789 Oak St, Springfield', 'Condo', 1500, 'available');

-- Select all data from rental_properties to verify the insert
SELECT * FROM rental_properties;

![image](https://github.com/user-attachments/assets/9eed01f3-db3d-4e15-818e-21eb894df2e5)

# ERRORS

***

-- Create the rental_properties table
CREATE TABLE rental_properties (
    property_id INT PRIMARY KEY,
    address VARCHAR(100) NOT NULL,
    property_type VARCHAR(30) NOT NULL,
    rental_price INT NOT NULL,
    availability_status VARCHAR(20) DEFAULT 'available'
);

-- Insert sample data into rental_properties
INSERT INTO rental_properties (property_id, address, property_type, rental_price, availability_status) VALUES 
(1, '123 Main St, Springfield', 'Apartment', 1200, 'available'),
(2, '456 Elm St, Springfield', 'House', 1800, 'rented'),
(3, '789 Oak St, Springfield', 'Condo', 1500, 'available');

-- Select all data from rental_properties to verify the insert
SELECT * FROM rental_properties;

![image](https://github.com/user-attachments/assets/9eed01f3-db3d-4e15-818e-21eb894df2e5)

# EXPLANATION

* PRIMARY KEY: Uniquely identifies each record in a table and cannot contain null values.
* NOT NULL: Ensures that a column cannot have a null value, requiring data entry for that column.
* DEFAULT: Specifies a default value for a column when no value is provided during record insertion.
* UNIQUE: Ensures all values in a column are distinct, preventing duplicate entries.

