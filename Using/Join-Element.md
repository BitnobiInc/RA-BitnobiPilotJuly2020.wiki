The Bitnobi Join element implements the behaviour of a SQL Join operation. Below are examples of the supported Join types: Inner Join, Left Join and Right Join. 

### Input Data for Examples
Here are two data sets that we will be using to describe the Join operation: Customers and Orders. The `customer_id` column is the “primary key” in the `Customers` table and “foreign key” in the `Orders` table:

Customers table:

| customer_id | first_name | last_name  | email               | address                   | city            | state | zipcode |
|-------------|------------|------------|---------------------|---------------------------|-----------------|-------|---------|
| 1           | Fred       | Flintstone | fflintstone@usa.gov | 3200 Mt Vernon Hwy        | Mount Vernon    | VA    | 22121   |
| 2           | Barney     | Rubble     | brubble@usa.gov     | 1250 Hancock St           | Quincy          | MA    | 2169    |
| 3           | Wilma      | Flintstone | wflintstone@usa.gov | 931 Thomas Jefferson Pkwy | Mount Vernon    | VA    | 22121   |
| 4           | Pebbles    | Flintstone | pflintstone@usa.gov | 11350 Constitution Hwy    | Orange          | VA    | 22960   |
| 5           | Bam Bam    | Rubble     | bbrubble@usa.gov    | 2050 James Monroe Parkway | Charlottesville | VA    | 22902   |

Orders table:

| order_id | order_date | amount  | customer_id |
|----------|------------|---------|-------------|
| 1        | 07/04/1776 | $234.56 | 1           |
| 2        | 03/14/1760 | $78.50  | 3           |
| 3        | 05/23/1784 | $124.00 | 2           |
| 4        | 09/03/1790 | $65.50  | 3           |
| 5        | 07/21/1795 | $25.50  | 10          |
| 6        | 11/27/1787 | $14.40  | 9           |


Note that:
* not every customer in our customers table has placed an order and
* there are a few orders for which no customer record exists in our customers table.

### Inner Join
Let’s say we wanted to get a list of those customers who placed an order and the details of the order they placed. An inner join is appropriate here, since an inner join returns records at the intersection of the two tables.

For the projection for `Customers`, lets choose the columns `first_name` and `last_name`. For the projection for `Orders`, lets choose the columns `amount` and  `order_date`. For the Join Configuration we choose `Inner Join` using the field `ustomer_id` for both inputs.

When we Apply this in the workflow editor, the Preview Data shows the following:


| First_name | Last_name  | Amount  | Order_date |
|------------|------------|---------|------------|
| Wilma      | Flintstone | $65.50  | 09/03/1790 |
| Wilma      | Flintstone | $78.50  | 03/14/1760 |
| Fred       | Flintstone | $234.56 | 07/04/1776 |
| Barney     | Rubble     | $124.00 | 05/23/1784 |


### Left Join
If we wanted to simply append information about orders to our customers table, regardless of whether a customer placed an order or not, we would use a left join. A left join returns all records from table A and any matching records from table B.

Lets use the same projection columns as the previous example: columns `first_name` and `last_name` from `Customers`, and columns `amount` and  `order_date` for `Orders`.  This time we choose the Join Configuration `Left Join` with `Customers` as the Primary Table. Once again we choose `customer_id` in both tables as the field to join on.

Now the result is:

| First_name | Last_name  | Order_date | Amount  |
|------------|------------|------------|---------|
| Fred       | Flintstone | 07/04/1776 | $234.56 |
| Wilma      | Flintstone | 09/03/1790 | $65.50  |
| Wilma      | Flintstone | 03/14/1760 | $78.50  |
| Barney     | Rubble     | 05/23/1784 | $124.00 |
| Pebbles    | Flintstone | null       | null    |
| Bamm-Bamm  | Rubble     | null       | null    |


Note that since there were no matching records for Pebbles and Bam Bam in our orders table, the `order_date` and `order_amount` are NULL, which simply means there is no data for these fields.

You will notice that Wilma appears in two different rows. This is because she placed two orders and so the Join just replicates Wilma’s info for each of the orders. Thus it is possible for a Join operation to generate more rows on the output that there were rows on the input. 

This is especially true when the join column is not a primary key and has duplicate values. In the worst case if all the values of the join columns are the same than (e.g. all `customer_id` = 1) this will generated #rows for Customers times #rows for Orders (5 * 6 = 30 rows).


### Right Join
Right join is a mirror version of the left join and in this example allows you to get a list of all orders, appended with customer information.

Lets use the same projection columns as the previous example: columns `first_name` and `last_name` from `Customers`, and columns `amount` and  `order_date` for `Orders`.  This time we choose the Join Configuration `Right Join` with `Customers` as the Primary Table. Once again we choose `customer_id`in both tables as the field to join on.

Now the result is:

| Order_date | Amount  | First_name | Last_name  |
|------------|---------|------------|------------|
| 07/21/1795 | $25.50  | null       | null       |
| 05/23/1784 | $124.00 | Barney     | Rubble     |
| 09/03/1790 | $65.50  | Wilma      | Flintstone |
| 11/27/1787 | $14.40  | null       | null       |
| 07/04/1776 | $234.56 | Fred       | Flintstone |
| 03/14/1760 | $78.50  | Wilma      | Flintstone |

Note that since there were no matching customer records for orders placed in 1795 and 1787, the `first_name` and `last_name` fields are `NULL` in the resulting set.

Also note that the order in which the tables are joined is important. We are right joining the orders table to the customers table. If we were to right join the customers table to the orders table, the result would be the same as left joining the orders table to the customers table.



