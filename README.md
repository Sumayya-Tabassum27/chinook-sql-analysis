# Chinook Music Store — SQL Analysis

Analysis of the Chinook sample database (digital music store data) using SQLite,
covering customer spending, sales trends, and catalog pricing.

1. High-value invoices by customer and country
Query: SELECT with WHERE, ORDER BY, JOIN
Found the top 10 highest-value invoices (Customer joined to Invoice), with FirstName,
LastName, Country, and Total. The highest single invoice total was $25.86.

2. Revenue by country
Query: GROUP BY, HAVING, aggregate functions
The USA generated the highest total revenue at $523.06 across 91 invoices,
making it the top-performing market and a priority for retention efforts.

3. Best-selling tracks
Query: Multi-table JOIN (Track, Album, InvoiceLine)
The top-selling track was "Balls to the Wall" from the album "Balls to the Wall,"
priced at $0.99.

4. Above-average spending customers
Query: Subquery
22 of 59 customers spent more than the average customer total of $39.47, identifying a high-value customer segment worth targeting for loyalty or retention offers.

5. Customers with no purchases
Query: LEFT JOIN
No customers were found without at least one invoice, indicating strong
conversion from signup to purchase across the full customer base.

6. Pricing spread by genre
Query: MIN/MAX/AVG, GROUP BY
TV Shows had the highest average track price at $1.99 (93 tracks), while
Easy Listening had the lowest at $0.99 (24 tracks) — showing genre-based
pricing tiers rather than uniform pricing across the catalog.

## Tools used
SQLite, DB Browser for SQLite
