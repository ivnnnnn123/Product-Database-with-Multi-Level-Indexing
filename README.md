# Product-Database-with-Multi-Level-Indexing
### Overview
This project implements a product database system in Python that uses multi-level indexing structures to efficiently manage and query products.
<br>
The system stores products with attributes such as: ID, Name, Category, Price, Stock.
<br>
To improve search performance, the database uses:
<br>
-B-Tree for the primary index (Product ID)
<br>
-B+Tree for secondary indexes (Category and Price)
<br>

The project demonstrates how advanced data structures can be used to simulate real database indexing mechanisms.

### Features
<i>Product Management:</i>
<br>
The system allows storing and managing product information including:
<br>
-Product ID
<br>
-Product name
<br>
-Category
<br>
-Price
<br>
-Stock quantity
Each product is represented by a Product class.

<i>Primary Index (B-Tree):</i>
<br>
A B-Tree is used as the primary index for product IDs. This allows efficient operations such as:
<br>
-Searching products by ID
<br>
-Inserting new products
<br>
-Maintaining sorted order of keys
The B-Tree implementation follows the structure studied in laboratory exercises.
<br>

Advantages:
<br>
-Balanced tree
<br>
-Logarithmic search time
<br>
-Efficient insertions

<i>Secondary Index (B+Tree):</i>
<br>
A B+Tree is used to create secondary indexes based on:
<br>
-Product category
<br>
-Product price
<br>

This allows efficient queries such as:
<br>
-Find products in a specific category
<br>
-Find products within a price range

Advantages of B+Tree:
<br>
-Efficient range queries
<br>
-All records stored in leaf nodes
<br>
-Sequential access through linked leaves

<i>Data Structures Used</i>
<br>
The project includes the following main classes:
<br>
Product: represents a product stored in the database.
<br>
Attributes: id, name, category, price, stock
<br>
BTreeNode / BTree: used to implement the primary index on product IDs.
<br>
Responsibilities:
<br>
-Node structure
<br>
-Insert operation
<br>
-Search operation
<br>
-Tree balancing
<br>
BPlusTreeNode / BPlusTree: used for secondary indexes.
<br>
Responsibilities:
<br>
-Efficient range queries
<br>
-Ordered leaf nodes
<br>
-Category and price indexing
<br>

ProductDatabase is the main class that coordinates:
<br>
-Product storage
<br>
-Primary indexing (B-Tree)
<br>
-Secondary indexing (B+Tree)
<br>
The database ensures that all indexes remain synchronized when products are added.
