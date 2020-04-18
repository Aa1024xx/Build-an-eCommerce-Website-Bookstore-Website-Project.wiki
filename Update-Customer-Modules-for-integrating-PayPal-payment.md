## Update Customer Modules for integrating PayPal payment ##
#### PayPal Payment Integration ####
+ The company decides to update the bookstore website to allow customers to pay using PayPal or credit card.
+ Allow the customer to print receipt after payment successful.
+ The development team is responsible for the upgrade.

#### PayPal Payment Workflow ####
+ Checkout Page - PayPal/Credit Card -> PayPal Page Login - Continue -> Review Payment Page - Pay -> Receipt Page
+ Checkout Page - PayPal/Credit Card -> PayPal Page Login - Cancel -> Shopping Cart Page

#### Update Customer Management Module ####
+ Update table *customer* in database
+ Update *Customer* model class
+ Update CustomerDAOTest class - Re-run unit tests 
+ Update modules in backend:
    - Admin dashboard
    - List customers
    - Create new customer
    - Edit customer
+ Update modules in frontend:
    - Customer registration
    - Customer's profile page
    - Update customer's profile