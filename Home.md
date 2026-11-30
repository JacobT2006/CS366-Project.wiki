# Project Plan

Project Title: Apple store resource manager and reports

## Motivation and Project Description
Our domain is in inventory and warehouse management and our application will be a lookup tool for Apple stores sales and warranty claims based on when they happened and how much money was made. This application will be web based interface streamlined for users to see their information via a custom website. Our application will need a database to hold transaction and warranty records as well as the times they happened and any other pertinent information relating to the sales and claims.

## Dataset Plan
We will be using a dataset of Apple retail sales located on Kaggle: https://www.kaggle.com/datasets/amangarg08/apple-retail-sales-dataset?select=sales.csv alongside a supplementary dataset of Apple financial data from 2009-2024 to help put sales from our main dataset into perspective: https://www.kaggle.com/datasets/jamiedcollins/hjsjdjdjdjd . We will use the store and product ID from the sales sheet of our main dataset connected to the product sheet to determine what was sold when and how much money was made from the sale. Our main dataset contains over 100,000 datapoints.

## Technical Plan
We have not yet decided on what DBMS we will be using, but I would imagine we will end up using MySQL or SQL Server so far we are leaning MySQL. Those systems should provide us the management tools and control over our data that we will need to complete our project. As for a programming language we will likely use Python as that language is used in many classes at the university and all our members probably have some sort of experience in it.

## Project Management Plan
- Week 2: create ER diagram - all members
- Week 3: develop data procedures and determine our DBMS - all members
- Week 4: Begin developing base tools of our application - all members
- Week 6: Ensure our data is clean and able to be parsed by our DBMS easily - Anderson
- Week 7: Input data into our database - all members
- Week 8: Begin developing main lookup functions - all members
- Week 10:
- Week 11: Begin developing user interface - all members
- Week 12:
- Week 13: Test regular functions of our application - all members
- Week 14: Cleanup and final touches - all members

## Project Outline PDF's
- [Checkpoint 2.pdf](https://github.com/user-attachments/files/33840540/Checkpoint.2.pdf)
- [Checkpoint 3.pdf](https://github.com/user-attachments/files/35629146/Checkpoint.3.pdf)
