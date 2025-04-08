# Schema in SQL Server

SQL Server uses the term **schema** in two related ways:

- **As a Namespace/Container:**  
  A schema is a logical container that groups database objects (e.g., tables, views, stored procedures). This allows objects with the same name to exist in different schemas (e.g., `sales.Orders` vs. `hr.Orders`) and enables granular permission management by isolating objects into distinct security domains.

- **As a Database Blueprint:**  
  The term also refers to the overall design of a database, which includes the structure (tables, columns, keys, relationships, constraints, etc.). This blueprint guides the physical implementation and evolution of the database.

## Example Usage

```sql
-- Create a new schema
CREATE SCHEMA sales;

-- Create a table within the 'sales' schema
CREATE TABLE sales.Orders
(
    OrderID INT PRIMARY KEY,
    OrderDate DATETIME,
    CustomerID INT
);

-- Grant permissions on the schema
GRANT SELECT ON SCHEMA::sales TO [SalesRole];