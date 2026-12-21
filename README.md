# SQL DQL Practice: Table Creation, Constraints, and Data Retrieval

**Student Name:** Prabhu Palle  
**Subject:** Data Science  
**Batch:** D30  
**Email:** prabhumudhiraj8@gmail.com

## Objective
Create and query related `Products` and `Categories` tables using SQL. This assignment demonstrates DDL table creation, integrity constraints, sample data insertion, projection, selection, and INNER JOIN.

## Requirement 1: Create the Products table
The `Products` table has four columns: `product_id`, `name`, `price`, and `category_id`.
- `product_id` is `NOT NULL` and is the primary key.
- `name` is `NOT NULL`.
- `price` is `NOT NULL`.
- `category_id` is nullable, as required, and references `Categories(category_id)`.

```sql
CREATE TABLE Products (
    product_id INT NOT NULL,
    name VARCHAR(100) NOT NULL,
    price DECIMAL(10, 2) NOT NULL,
    category_id INT NULL,
    CONSTRAINT pk_products PRIMARY KEY (product_id),
    CONSTRAINT fk_products_categories
        FOREIGN KEY (category_id)
        REFERENCES Categories(category_id)
);
```

## Requirement 2: Create the Categories table
The table has two columns. `category_name` is protected by a `UNIQUE` constraint.

```sql
CREATE TABLE Categories (
    category_id INT NOT NULL,
    category_name VARCHAR(60) NOT NULL,
    CONSTRAINT pk_categories PRIMARY KEY (category_id),
    CONSTRAINT uq_categories_category_name UNIQUE (category_name)
);
```

## Requirement 3: Insert at least three rows into each table
Four category rows and six product rows are inserted in `SQL_DQL_Practice.sql`. The Categories inserts are executed before Products because of the foreign key relationship.

## Requirement 4: Projection — only name and price
```sql
SELECT name, price
FROM Products;
```

## Requirement 5: Selection — price greater than a threshold
The chosen threshold is 1000.
```sql
SELECT *
FROM Products
WHERE price > 1000;
```

## Requirement 6: Join, projection, and category selection
The selected category is `Electronics`.
```sql
SELECT p.name, c.category_name
FROM Products AS p
INNER JOIN Categories AS c
    ON p.category_id = c.category_id
WHERE c.category_name = 'Electronics';
```

## Expected results
- The projection query returns the `name` and `price` columns for all six products.
- The price query returns Bluetooth Speaker (1499.00) and Electric Kettle (1299.00).
- The Electronics join returns Wireless Mouse and Bluetooth Speaker, each paired with Electronics.

## How to run
1. Open MySQL Workbench, PostgreSQL pgAdmin, or another compatible SQL client.
2. Run `SQL_DQL_Practice.sql` from top to bottom.
3. Execute the three required DQL queries and inspect their results.

## Included files
- `SQL_DQL_Practice.sql` — complete executable SQL script.
- `README.md` — requirement-by-requirement explanation.
- `SQL_DQL_Practice_Assignment.pdf` — formatted assignment document.
