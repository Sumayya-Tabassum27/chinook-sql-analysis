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
No single track stood out: no track was bought more than twice, and 256 tracks are tied at two purchases.

4. Above-average spending customers
Query: Subquery
22 of 59 customers spent more than the average customer total of $39.47, identifying a high-value customer segment worth targeting for loyalty or retention offers.

5. Customers with no purchases
Query: LEFT JOIN
No customers were found without at least one invoice, indicating strong
conversion from signup to purchase across the full customer base.

6. Pricing spread by genre
Query: MIN/MAX/AVG, GROUP BY
Pricing has two clear tiers: the 5 video genres (TV Shows, Drama, Sci Fi & Fantasy, Science Fiction, Comedy) are all $1.99, and all 20 music genres are $0.99.

## Tools used
SQLite, DB Browser for SQLite
