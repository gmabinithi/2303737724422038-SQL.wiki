# DATE AND DATE FUNCTION

***
-- Create the RentalTransactions table
CREATE TABLE RentalTransactions (
    rental_id INT PRIMARY KEY,                       
    customer_id INT,                               
    customer_name VARCHAR(100),                      
    property_title VARCHAR(100),                     
    rental_date DATE DEFAULT CURRENT_DATE,           
    return_date DATE                                
);

INSERT INTO RentalTransactions (rental_id, customer_id, customer_name, property_title, return_date) VALUES 
(1, 1, 'Aisha', 'Ocean View Apartment', '2023-10-15'), 
(2, 2, 'Priya', 'Mountain Cabin', '2023-10-20'), 
(3, 3, 'Sofia', 'City Center Condo', '2023-10-18'), 
(4, 4, 'Nisha', 'Lake House', '2023-10-22'), 
(5, 5, 'Ananya', 'Countryside Cottage', NULL);

-- Select all data from RentalTransactions to verify the insert
SELECT * FROM RentalTransactions;

![image](https://github.com/user-attachments/assets/4101264d-2559-42b6-bfe2-d22177870953)


# EXPLANATION
* DATE is used for date values (year, month, day).
* The function used is CURRENT_DATE.