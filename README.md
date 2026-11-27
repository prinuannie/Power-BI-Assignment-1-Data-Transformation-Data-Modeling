**Power-BI-Assignment-1-Data-Transformation-Data-Modeling**
# Import Data:#
Imported the three CSV files (List of Orders.csv, Order Details.csv, and Sales target.csv) into Power BI using the Get Data option. Opened the files in Power Query Editor using Transform Data. 
**Data Transformation:**
Performed data transformation in Power Query by keeping only the first 500 rows in the List of Orders 
Table correcting the data types of Order Date, Amount, and Target columns. 
Formatted CustomerName into Proper Case Merged City and State columns to create a new Location column. 
Created a custom Profit Margin column by dividing Profit by Amount 
Added a conditional Profit Status column to classify records as Profit, Loss, or Break-Even based on profit values.

**Merging Data (Joins)**
Merged the List of Orders and Order Details tables using the common Order ID column to create a new table named Orders Data. Used a Left Outer Join to retain all records from List of Orders and bring in the matching records from Order Details.

**Handling Missing Data & Duplicate Data:##**
Identify missing values Checked for duplicate records and removed exact duplicate rows where necessary.

**Sorting and Filtering Data**
Applied sorting and filtering to the Orders Data table. 
Sorted the Order Date column in descending order to view the most recent orders first Filtered the State column to display only Tamil Nadu records for regional analysis.

**Grouping and Aggregating Data:**
Created a copy of the Order Details(referene) table to keep the original data. 
Grouped the data by Order ID to find how many times each order have. 
Calculated the average profit for each Category. 
Created a copy(reference) of the Sales Target table. 
Grouped the sales target data by Month to find the total target amount for each month.

**Data Modeling and Relationships**
Created relationships between the tables in Power BI to connect related data and make data analysis easier.
List of Orders and Order Details: Created a relationship using the Order ID column. This connects each order with its corresponding order details.
Order Details and Sales Target: Created a relationship using the Category column. This connects product categories with their sales targets.
Manage Relationships: Ensured that the relationships were active.

